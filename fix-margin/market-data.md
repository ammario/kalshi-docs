---
url: https://docs.kalshi.com/fix-margin/market-data
lastmod: 2026-12-08T23:12:37.727Z
---
---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.kalshi.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.kalshi.com/llms.txt
> Use this file to discover all available pages before exploring further.

# Market Data

> Request margin order book snapshots and incremental updates through FIX

Market data is available on the dedicated **KalshiMD** session. It supports order book snapshots and incremental updates for margin markets. Subscriptions are identified by `Symbol<55>`.

`KalshiMD` does not support message retransmission. Use `ResetSeqNumFlag<141>=Y` on Logon.

## Message Flow

```mermaid theme={null}
sequenceDiagram
    participant Client as FIX Client
    participant KalshiMD

    Client->>KalshiMD: Logon (35=A, 141=Y)
    KalshiMD->>Client: Logon (35=A)
    Client->>KalshiMD: Snapshot + updates request (35=V, 263=1)
    KalshiMD->>Client: Snapshot (35=W) or Reject (35=Y)
    KalshiMD->>Client: Incremental updates (35=X)
    Client->>KalshiMD: Cancel by Symbol (35=V, 263=2)
```

## Market Data Request (35=V)

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 263 | SubscriptionRequestType | Char | Y | `0`=Snapshot, `1`=Snapshot plus updates, `2`=Disable previous snapshot plus update request |
| 267 | NoMDEntryTypes | NumInGroup | N | Number of `269=MDEntryType` entries in the repeating group that follows. Omit the group for both book sides and trades. Ignored for `263=2`. |
| 269 | MDEntryType | Char | C | Repeating group field. `0`=Bid, `1`=Offer, `2`=Trade. |
| 146 | NoRelatedSym | Integer | C | Number of `55=Symbol` entries in the repeating group that follows. Required for `263=0` and `263=1`. For `263=2`, the listed symbols are unsubscribed; omit to cancel all of the session's subscriptions. |
| 55 | Symbol | String | C | Repeating group field. The margin market tickers to subscribe to or cancel. |

Snapshot and snapshot-plus-updates requests can contain up to 1,000 unique symbols. A session can hold up to 100,000 active market data subscriptions.

Trades-only subscriptions send no book snapshots. Trades-only snapshot requests (`263=0` with only `269=2`) are rejected.

```fix Example snapshot request theme={null}
8=FIXT.1.1|35=V|49=your-api-key|56=KalshiMD|263=0|146=1|55=KXBTCPERP|
```

```fix Example snapshot-plus-updates subscription theme={null}
8=FIXT.1.1|35=V|49=your-api-key|56=KalshiMD|263=1|146=1|55=KXBTCPERP|
```

```fix Example cancel a symbol theme={null}
8=FIXT.1.1|35=V|49=your-api-key|56=KalshiMD|263=2|146=1|55=KXBTCPERP|
```

```fix Example cancel all subscriptions theme={null}
8=FIXT.1.1|35=V|49=your-api-key|56=KalshiMD|263=2|
```

## Market Data Snapshot Full Refresh (35=W)

Sent in response to a snapshot request and immediately after a snapshot-plus-updates subscription that includes either book side is accepted. Only requested book sides are included. Correlate by `Symbol<55>`.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 55 | Symbol | String | Y | Margin market ticker. |
| 268 | NoMDEntries | Integer | Y | Number of book levels. |
| 269 | MDEntryType | Char | Y | Repeating group field. `0`=Bid, `1`=Offer |
| 270 | MDEntryPx | Price | Y | Book level price in dollars. |
| 271 | MDEntrySize | Quantity | Y | Book level size in contracts. |
| 272 | MDEntryDate | UTC Date | Y | Repeating group field. UTC snapshot capture date in `YYYYMMDD` format. |
| 273 | MDEntryTime | UTC Time | Y | Repeating group field. UTC snapshot capture time in `HH:MM:SS.sss` format. |

```fix Example snapshot response theme={null}
8=FIXT.1.1|35=W|49=KalshiMD|56=your-api-key|55=KXBTCPERP|268=2|269=0|270=63000.0000|271=10.00|272=20260817|273=16:00:00.123|269=1|270=63001.0000|271=5.00|272=20260817|273=16:00:00.123|
```

## Market Data Incremental Refresh (35=X)

Sent after a subscribed market's aggregated book levels change or a trade occurs, filtered by the requested `MDEntryType<269>` values. Correlate by `Symbol<55>` on each entry.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 268 | NoMDEntries | Integer | Y | Number of market data entries. |
| 279 | MDUpdateAction | Char | Y | Repeating group field. `0`=New, `1`=Change, `2`=Delete. |
| 55 | Symbol | String | Y | Repeating group field. Margin market ticker. |
| 269 | MDEntryType | Char | Y | Repeating group field. `0`=Bid, `1`=Offer, `2`=Trade |
| 270 | MDEntryPx | Price | Y | Price in dollars. |
| 271 | MDEntrySize | Quantity | Y | Size in contracts. |
| 272 | MDEntryDate | UTC Date | Y | Repeating group field. UTC source-event date in `YYYYMMDD` format. |
| 273 | MDEntryTime | UTC Time | Y | Repeating group field. UTC source-event time in `HH:MM:SS.sss` format. |
| 2446 | AggressorSide | Char | C | Trade entries only. `1`=Buy, `2`=Sell. |
| 828 | TrdType | Int | C | Trade entries only. `1`=Block trade. Absent on regular order book trades. |
| 1003 | TradeID | String | C | Trade entries only. The trade UUID. |
| 11 | ClOrdID | String | C | Book entries only. Present when your order caused the level change and the order has a client-specified ID. |
| 79 | AllocAccount | Integer | C | Book entries only. Subaccount number of your order. `0` identifies a primary or non-numeric account. |

```fix Example incremental update theme={null}
8=FIXT.1.1|35=X|49=KalshiMD|56=your-api-key|268=1|279=1|55=KXBTCPERP|269=0|270=63000.0000|271=15.00|272=20260817|273=16:00:00.456|11=my-order-123|79=3|
```

```fix Example trade update theme={null}
8=FIXT.1.1|35=X|49=KalshiMD|56=your-api-key|268=1|279=0|55=KXBTCPERP|269=2|270=63000.0000|271=3.00|272=20260817|273=16:00:00.789|2446=1|1003=02cfae92-12f4-4bc6-b613-4806e3604514|
```

## Market Data Request Reject (35=Y)

Sent when a market data request cannot be accepted. A snapshot or snapshot-plus-updates request that names an unknown margin market ticker is rejected as a whole with `281=0` and `Text<58>` = `unknown margin market symbol`: no snapshot is sent and no symbol in that request is subscribed.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 281 | MDReqRejReason | Char | N | Reject reason. |
| 58 | Text | String | N | Human-readable rejection detail. |

### Common Reject Reasons (281)

* `0`=Unknown symbol
* `2`=Insufficient bandwidth, including request or session symbol limits
* `4`=Unsupported `SubscriptionRequestType`


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.