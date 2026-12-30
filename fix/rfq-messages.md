---
url: https://docs.kalshi.com/fix/rfq-messages
lastmod: 2026-12-29T20:11:27.803Z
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

# RFQ

> Request for Quote functionality for RFQ creators and market makers

## Overview

RFQ functionality involves two types of participants connecting via different FIX sessions:

**RFQ Creators** - Users who want to trade via RFQ (connect via **RT mode**):

1. Create RFQ via QuoteRequest (35=R)
2. Receive quotes from market makers via Quote (35=S)
3. Accept a quote via AcceptQuote (35=UA)
4. Receive trade execution via ExecutionReport (35=8)

**Market Makers** - Users who provide quotes (connect via **RfqMode**):

1. Receive QuoteRequest from exchange
2. Respond with Quote (35=S)
3. Receive acceptance notification
4. Confirm execution via QuoteConfirm (35=U7)

> [!NOTE]
>
> RFQ Creators use the KalshiRT endpoint (same as order entry), which provides message persistence and retransmission support. Market Makers use the KalshiRFQ endpoint to receive RFQ broadcasts and submit quotes.

Predictions makers can also use the [binary FIX maker profile](https://docs.kalshi.com/fix/binary-data.md#rfq-market-makers) on an enabled route. It carries individual and batch RFQ broadcasts, quotes, withdrawals, confirmations, and their status reports.

## Message Flow

### Full RFQ Flow (Creator via FIX)

```mermaid theme={null}
sequenceDiagram
    participant Creator as RFQ Creator
    participant Exchange
    participant MarketMaker as Market Maker

    Creator->>Exchange: QuoteRequest (35=R)
    Exchange->>Creator: QuoteRequestAck (35=b)
    Exchange->>MarketMaker: QuoteRequest (35=R)
    MarketMaker->>Exchange: Quote (35=S)
    Exchange->>MarketMaker: QuoteStatusReport (35=AI)<br/>Status=PENDING
    Exchange->>Creator: Quote (35=S)
    Creator->>Exchange: AcceptQuote (35=UA)
    Exchange->>Creator: AcceptQuoteStatus (35=UC)
    Exchange->>MarketMaker: QuoteStatusReport (35=AI)<br/>Status=ACCEPTED
    MarketMaker->>Exchange: QuoteConfirm (35=U7)
    Exchange->>MarketMaker: QuoteConfirmStatus (35=U8)
    Exchange->>Creator: ExecutionReport (35=8)
```

## QuoteRequest (35=R)

This message is used bidirectionally:

* **Creator → Exchange**: Create a new RFQ
* **Exchange → Market Makers**: Notify of new RFQ

### Creator → Exchange (Create RFQ)

**Message body**

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 131 | QuoteReqId | UUID | Y | Client-assigned RFQ identifier |
| 146 | NoRelatedSym | Integer | Y | Number of entries in the repeating group below. Must be 1 |
| 79 | AllocAccount | Integer | N | Subaccount number (0-63) for direct members. Alternative to NoPartyIDs. Omit or set to 0 for the primary account |
| 20180 | MultivariateCollectionTicker | String | C | Collection ticker for parlay/MVE markets. Use instead of Symbol |
| 20181 | NoMultivariateSelectedLegs | Integer | C | Number of MVE legs (repeating group). Required with 20180 |
| 20182 | MultivariateSelectedEventTicker | String | Y | Event ticker for the leg |
| 20183 | MultivariateSelectedMarketTicker | String | Y | Market ticker for the leg |
| 20184 | MultivariateSelectedSide | String | Y | Side for the leg ("yes" or "no") |

**Inside the `146=NoRelatedSym` group**

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 55 | Symbol | String | C | Market ticker. Group delimiter — send it immediately after `146`. Required unless MVE legs are specified |
| 38 | OrderQty | Decimal | C | Number of contracts as a fixed-point decimal. Supports `0.01`-contract increments (for example `5`, `5.00`, or `5.25`). Required unless CashOrderQty is specified. Acts as the delimiter on MVE requests, which omit `55` |
| 152 | CashOrderQty | Decimal | C | Target cost in dollars. Required unless OrderQty is specified. Acts as the delimiter on MVE requests that size by cost |
| 21033 | TargetCostExcludesFees | Char | N | Y/N - Size quotes against CashOrderQty as principal only (contracts = cash / price), with your taker fees charged on top of the cash amount. Default (N) reserves fees inside the cash amount. Only `Y` enables the mode. `21033=Y` without CashOrderQty is rejected |
| 21034 | ObscureCreatorId | Char | N | Y/N - Replace the requester public communications ID with the shared placeholder for other users. Default N. See [Creator identity and privacy](https://docs.kalshi.com/getting_started/rfqs.md#creator-identity-and-privacy). |
| 21015 | RestRemainder | Char | N | Y/N - Rest the quote remainder after execution (default: N) |
| 21016 | ReplaceExisting | Char | N | Y/N - Close older RFQs while retaining the submitting subtrader's newest existing RFQ, keeping at most two open RFQs including this one (default: N) |
| 453 | NoPartyIDs | Integer | N | Nested repeating group. Number of parties (only 1 supported) |
| 448 | PartyId | String | N | FCM SubtraderId for the customer on whose behalf the RFQ is submitted |
| 452 | PartyRole | Integer | N | 24 (CustomerAccount) - required when using PartyId |

> [!NOTE]
>
> The delimiter is the first tag of a group entry: send `146`, then `55` for a symbol RFQ
> or `38`/`152` for an MVE RFQ (which omits `55`). Note that `21015`, `21016`, and `21033`
> are dropped without a reject if they land outside the group — a misplaced `21016` surfaces
> later as `RFQ already exists` on the next request rather than as an error on this one, and
> a misplaced `21033` silently produces default fee-inclusive sizing.
>
> The published [FIX dictionary](https://assets.kalshi.com/fix/kalshi-fix-dictionary.xml)
> lists `55` first, since a dictionary can only declare one delimiter per group. MVE
> requests legitimately omit `55`, so a strict dictionary-driven validator may flag them —
> relax the delimiter for the MVE case rather than adding an empty `55`.

> [!NOTE]
>
> **MVE/Parlay Support**: Instead of specifying a Symbol, you can submit MVE legs directly. The server will automatically resolve or create the parlay market and return the resolved market ticker in the QuoteRequestAck.

> [!NOTE]
>
> **CashOrderQty sizing**: By default the cash amount caps principal *plus* Kalshi
> fees — quote sizes (BidSize/OfferSize) are the maximum contracts whose total
> cost including your taker fee fits inside the cash amount, so your debit can
> never exceed it. With `21033=Y` the cash amount is principal only: sizes are
> `cash / price` and your taker fee is charged on top of the cash amount.
> OrderQty-sized RFQs are never reduced for fees under either mode.

### Exchange → Market Maker (RFQ Notification)

The exchange builds this message with the same structure market makers must parse:
`55`, `38`, `152`, `60`, and the nested `453=NoPartyIDs` group are members of the
`146=NoRelatedSym` group, and the MVE tags sit in the message body.

**Message body**

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 131 | QuoteReqId | UUID | Y | Server-assigned RFQ identifier |
| 146 | NoRelatedSym | Integer | Y | Number of entries in the repeating group below (always 1) |
| 20180 | MultivariateCollectionTicker | String | N | Collection ticker for multivariate markets |
| 20181 | NoMultivariateSelectedLegs | Integer | N | Number of MVE legs (repeating group) |
| 20182 | MultivariateSelectedEventTicker | String | N | Event ticker for the leg |
| 20183 | MultivariateSelectedMarketTicker | String | N | Market ticker for the leg |
| 20184 | MultivariateSelectedSide | String | N | Side for the leg ("yes" or "no") |
| 21040 | RFQBatchId | UUID | N | ID of the RFQ batch this RFQ is a child of, the same value as WebSocket `rfq_batch_id`. Omitted for an RFQ outside a batch |
| 21048 | AllowedLegMisses | Integer | C | On a combo RFQ, the number of selected legs that may lose while the combo still pays: `0` for a standard combo. Your Quote must state the same value when it is above `0`. Absent on a single-market RFQ, and on a combo whose rule could not be read: do not treat such a combo as standard |

**Inside the `146=NoRelatedSym` group**

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 55 | Symbol | String | Y | Market ticker. Group delimiter |
| 38 | OrderQty | Decimal | Y | Number of contracts as a fixed-point decimal |
| 152 | CashOrderQty | Decimal | N | Target cost in dollars (if specified by creator) |
| 60 | TransactTime | UTCTimestamp | Y | Original RFQ creation time in UTC, matching WebSocket `rfq_created.msg.created_ts` at millisecond precision |
| 453 | NoPartyIDs | Integer | N | Nested repeating group. Number of parties (always 1) |
| 448 | PartyId | String | N | Requester public communications ID. This value is pseudonymous and is not the requester's SubtraderId. `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` for other users when ObscureCreatorId is enabled |

The obscured `PartyID` is the SHA-256 hash of empty input (`SHA256("")`).
It is the same placeholder for every obscured requester across REST, WebSocket,
and FIX. The requester still sees their normal public communications
ID in their own notifications. The `NoPartyIDs` group remains present.
See [Creator identity and privacy](https://docs.kalshi.com/getting_started/rfqs.md#creator-identity-and-privacy)
for the visibility rules before and after execution.

A child RFQ of an RFQ batch arrives as an ordinary QuoteRequest that names its
batch in `RFQBatchId<21040>`, and can be quoted like any RFQ. The
QuoteRequestReject (35=AG) sent when the child closes carries the same tag. If
your FIX engine validates custom tags, load the updated
[FIX dictionary](https://assets.kalshi.com/fix/kalshi-fix-dictionary.xml). See
[RFQ batch children](https://docs.kalshi.com/getting_started/rfqs.md#rfq-batch-children) for how such a
quote differs.

### Sharding

A market maker can split RFQ notifications across KalshiRFQ sessions. Log each
session on with the same `ShardFactor<21037>`, from 1 to 100, and its own
`ShardKey<21038>`, from 0 to `ShardFactor` minus 1. Each session then receives
only the RFQs on its shard, split by market ticker exactly as the WebSocket
`communications` channel splits them with `shard_factor` and `shard_key`, so one
split can span FIX and WebSocket connections. The QuoteRequestReject (35=AG)
sent when an RFQ closes follows the RFQ. Quote acknowledgments and acceptances
still go to the submitting FIX session. The optional [binary v2 maker outcome
subscription](https://docs.kalshi.com/fix/binary-data.md#private-maker-outcomes) delivers account or
subaccount outcomes to each subscribed session, independent of sharding.

## QuoteRequestAck (35=b)

Exchange response to an inbound QuoteRequest from an RFQ creator.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 131 | QuoteReqId | UUID | Y | Client-assigned RFQ ID (echoed back) |
| 303 | QuoteRequestType | Integer | Y | 1 (MANUAL) |
| 21023 | RfqId | UUID | C | Server-assigned RFQ ID. Present when an RFQ ID is returned by the server |
| 55 | Symbol | String | C | Resolved market ticker. Present when MVE legs were submitted |
| 100 | ExDestination | Integer | Y | Exchange index for the RFQ market |

> [!NOTE]
>
> The server-assigned RFQ ID is returned in tag 21023. Store it if you want to reconcile later Quote or QuoteStatusReport messages to the created RFQ. RFQCancel accepts either your original client-assigned QuoteReqId (tag 131) or the server-assigned RfqId (tag 21023).

> [!NOTE]
>
> When creating an RFQ with MVE legs instead of a Symbol, the resolved market ticker is returned in tag 55. This is the market that was created or looked up based on your leg selection.

## Quote (35=S)

This message is used bidirectionally:

* **Market Maker → Exchange**: Submit a quote for an RFQ
* **Exchange → Creator**: Notify creator of a new quote

If a new Quote is created when an existing quote for the same market already exists for the user, the exchange will cancel the existing quote.

### Market Maker → Exchange (Submit Quote)

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 117 | QuoteId | UUID | Y | Client-assigned quote identifier |
| 131 | QuoteReqId | UUID | Y | Server-assigned RFQ ID (from QuoteRequest) |
| 55 | Symbol | String | Y | Market ticker |
| 132 | BidPx | Decimal | C | Yes price. Whole cents (1-99) by default, or dollars with up to four decimal places when `UseDollars=Y`. Send `0` or omit the tag to quote no Yes side. See [Subpenny Pricing](https://docs.kalshi.com/fix/subpenny-pricing.md) |
| 133 | OfferPx | Decimal | C | No price, in the same format as BidPx. Send `0` or omit the tag to quote no No side |
| 18 | ExecInst | Char | N | `6`=Post Only |
| 79 | AllocAccount | Integer | N | Subaccount number (0-63). If provided, the quote will be created for the specified subaccount. |
| 21015 | RestRemainder | Char | N | Y/N - Allow partial fills (default: N) |
| 21048 | AllowedLegMisses | Integer | C | The number of selected legs that may lose while the RFQ's combo still pays, as you priced it. Required when the combo allows leg misses; see below |

A combo's collection sets how many of its selected legs may lose while it still pays Yes: `0` for a standard
combo, in which every leg must win. The RFQ notification carries the value in `AllowedLegMisses<21048>`, and REST
returns it as `allowed_leg_misses` on the RFQ and its market.
A Quote on a combo whose value is above `0` must carry the same value in `AllowedLegMisses<21048>`. Without
it the Quote is rejected with a QuoteStatusReport whose `Text<58>` is `ALLOWED_LEG_MISSES_REQUIRED`; with
another value, `ALLOWED_LEG_MISSES_MISMATCH`. Quotes on standard combos and on single markets need no tag.
The same tag and rule apply to BatchQuote.

> [!NOTE]
>
> How `BidPx<132>` and `OfferPx<133>` are read depends on the session's price format:
>
> * **Cents (default):** a fractional value is truncated to whole cents, not rejected. `132=45.5` quotes 45 cents. A value above -1 and below 1, such as `132=-0.5`, becomes 0, which quotes no price on that side. A value of -1 or lower is rejected with a QuoteStatusReport with status REJECTED. To decline a side, send `0` or omit the tag.
> * **Dollars (`UseDollars=Y`):** a price with more than four decimal places is rejected with a session-level Reject (35=3) whose `RefTagID<371>` is `44` (Price), for both BidPx and OfferPx.
>
> In either format, a value that is not a decimal number is treated as if the tag were absent.

### Exchange → Creator (Quote Notification)

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 117 | QuoteId | UUID | Y | Quote identifier (use this to accept) |
| 131 | QuoteReqId | UUID | Y | Server-assigned RFQ ID |
| 55 | Symbol | String | Y | Market ticker |
| 132 | BidPx | Decimal | C | Yes price in dollars (e.g. 0.4500). Not present when zero |
| 133 | OfferPx | Decimal | C | No price in dollars (e.g. 0.5500). Not present when zero |
| 38 | OrderQty | Decimal | N | Number of contracts as a fixed-point decimal |
| 134 | BidSize | Decimal | N | Quantity offered on the Yes side |
| 135 | OfferSize | Decimal | N | Quantity offered on the No side |
| 60 | TransactTime | UTCTimestamp | Y | Quote creation time in UTC, matching WebSocket `quote_created.msg.created_ts` at millisecond precision |
| 453 | NoPartyIDs | Integer | N | Number of parties (always 1) |
| 448 | PartyId | String | N | Quoter public communications ID. This value is pseudonymous and is not the quoter's SubtraderId |
| 452 | PartyRole | Integer | N | 35 (Liquidity Provider) |

> [!WARNING]
>
> Either BidPx or OfferPx can be zero, but not both. Zero indicates no quote for that side.

### Best Quote Only

A session that logs on with `BestQuoteOnly<21036>=Y` receives only the best quotes of each RFQ it creates while the flag is set: the best Yes bid and the best No bid. The RFQ keeps this mode until it closes. Each best arrives as the same Quote (35=S) described above, with no new fields.

* **Ranking:** each side is ranked on its own price. The highest price is best, then the earliest quote at that price: the quote an AcceptQuote on that side fills.
* **What a Quote carries:** only the sides its quote is best on: `BidPx<132>` and `BidSize<134>` for Yes, `OfferPx<133>` and `OfferSize<135>` for No. A quote that is best on both sides carries both. A side it does not carry is left out, not sent as 0, even when the quote has a price there.
* **When a Quote is sent:** each time a different quote becomes best on a side: a better quote arrives, the best is cancelled or stops quoting that side (the next best is sent, even at a worse price), or the best maker replaces its quote (a new `QuoteId<117>`, even at the same price). Changes below the best send nothing.
* **Keeping track:** for each `QuoteReqId<131>`, keep one best per side: its `QuoteId<117>`, price, and size. A Quote replaces the best on each side it carries and leaves the other side alone. Apply Quotes in MsgSeqNum order: `TransactTime<60>` is the quote's creation time and can go backwards.
* **Which quote to accept:** the Yes best with `Side<54>=2`, the No best with `Side<54>=1`. They can be different quotes.
* **Nothing left:** once no open quote has a price on a side, its last best is sent again with size 0: nothing is left to accept there. A quote that was the last best on both sides is sent once, with both sizes 0.
* **Accept and close:** nothing extra is sent; AcceptQuoteStatus (35=UC) and the usual close messages end the RFQ. A Quote can arrive just after the close; ignore it.
* **Missed updates:** Quotes sent while the session is disconnected are kept for ResendRequest, like other KalshiRT messages. The current bests are not re-sent at Logon: if an update is lost another way, for example during a Kalshi restart or when sequence numbers are reset, that side is corrected only by its next best change.

For example, two makers quote one RFQ:

| What happens | Quote you receive | Your best Yes | Your best No |
| - | - | - | - |
| A quotes Yes 0.40, No 0.55 | A: Yes 0.40, No 0.55 | A, 0.40 | A, 0.55 |
| B quotes Yes 0.42, No 0.50 | B: Yes 0.42 | B, 0.42 | A, 0.55 |
| B cancels | A: Yes 0.40, No 0.55 | A, 0.40 | A, 0.55 |
| A cancels | A: Yes 0.40, No 0.55, both with size 0 | none | none |

B's No price is never sent, because A's 0.55 is better. After B's Quote, accept B with `Side<54>=2` to sell Yes, or A with `Side<54>=1` to buy Yes. When B cancels, A leads both sides again, so it is sent with both.

## QuoteStatusReport (35=AI)

A QuoteStatusReport is sent by the exchange:

1. In response to a Quote. Status will be PENDING if processed, or REJECTED if rejected
2. When an accept fills your quote. Status will be ACCEPTED. Your quote can fill when the requester named another maker's quote: one at the same price, if yours was there first, or, with PreferBetterQuote, one at a worse price than yours

A QuoteCancel is answered with a QuoteCancelStatus (35=U9), not a QuoteStatusReport.

Not every failed Quote is answered with a QuoteStatusReport:

* **BusinessMessageReject (35=j):** `QuoteId<117>`, `QuoteReqId<131>` or `Symbol<55>` is missing, the rate limit is exceeded, or the session cannot be served.
* **Reject (35=3):** a field is in the wrong format, such as a price with too many decimal places or an invalid `AllocAccount<79>`.
* **QuoteStatusReport with REJECTED:** the `QuoteId<117>` is not a UUID, both prices are zero or absent, a price is 100 cents (\$1.00) or more, or the exchange rejects the quote. A missing conditionally required field is answered this way, not with a BusinessMessageReject: a Quote with neither `BidPx<132>` nor `OfferPx<133>`, and a Quote without `AllowedLegMisses<21048>` on a combo that requires it, as described under Quote (35=S) above.

Handle all three responses for every Quote.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 117 | QuoteId | String | Y | Quote identifier, echoed from the Quote |
| 131 | QuoteReqId | String | Y | Request reference |
| 79 | AllocAccount | Integer | C | Subaccount number (0-63). Present if the quote was created for a subaccount |
| 297 | QuoteStatus | Integer | Y | Current status |
| 38 | OrderQty | Decimal | C | Original RFQ contract size if specified. |
| 55 | Symbol | String | C | Market ticker. Not present if REJECTED |
| 132 | BidPx | Decimal | C | Yes price, in the session's price format: whole cents by default, or dollars with four decimal places when `UseDollars=Y`. Not present if REJECTED |
| 133 | OfferPx | Decimal | C | No price, in the same format as BidPx. Not present if REJECTED |
| 134 | BidSize | Decimal | C | Yes contract size offered by the quote. |
| 135 | OfferSize | Decimal | C | No contract size offered by the quote. |
| 54 | AcceptedSide | Char | C | Side accepted (1=Yes, 2=No). Only present if ACCEPTED |
| 60 | TransactTime | UTCTimestamp | C | Quote creation time in UTC, matching WebSocket `quote_created.msg.created_ts` at millisecond precision. Only present if PENDING |
| 58 | Text | String | C | Rejection reason. Only present if REJECTED |
| 21047 | RetryAfter | Integer | C | Seconds until you may quote again. Only present if REJECTED for a quote timeout (`Text<58>` = `QUOTE_TIMED_OUT`) |

### Quote Status Values (297)

* **ACCEPTED\<0>**: Requester accepted the quote
* **REJECTED\<5>**: Exchange rejected the quote
* **PENDING\<10>**: Quote processed, awaiting action
* **CANCELLED\<17>**: Batch quote cancelled. Sent only on BatchQuoteStatusReport (35=UQS)

## QuoteCancel (35=Z)

Market maker cancels an active quote. Each cancel costs 1 Write token when the message includes RfqId (tag 21023) and 2 Write tokens when it omits the tag.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 117 | QuoteId | String | Y | Quote to cancel |
| 21023 | RfqId | UUID | N | Server-assigned RFQ ID. If provided, the quote must belong to this RFQ. If omitted, the RFQ is resolved from QuoteId. |

> [!NOTE]
>
> Exchange responds with QuoteCancelStatus (35=U9). A QuoteCancel that is missing `QuoteId<117>`, exceeds the rate limit, or arrives on a session that cannot be served is answered with a BusinessMessageReject (35=j) instead.

## QuoteCancelStatus (35=U9)

Response to QuoteCancel from exchange.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 117 | QuoteId | String | Y | Quote identifier |
| 298 | QuoteCancelStatus | Integer | Y | CANCELED(0) or REJECTED(1) |
| 58 | RejectReason | String | C | Present if QuoteCancelStatus is REJECTED |

## QuoteConfirm (35=U7)

Market maker confirms willingness to execute after quote acceptance.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 117 | QuoteId | String | Y | Accepted quote ID |
| 21023 | RfqId | UUID | N | Server-assigned RFQ ID. If provided, the quote must belong to this RFQ. If omitted, the RFQ is resolved from QuoteId. |

> [!WARNING]
>
> Quote must be confirmed within the confirmation window or it will be voided: 30 seconds, or 3 seconds on High Volatility Markets. See [Timing](https://docs.kalshi.com/getting_started/rfqs.md#timing).

## QuoteConfirmStatus (35=U8)

Exchange response to quote confirmation.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 117 | QuoteId | String | Y | Quote identifier |
| 21010 | QuoteConfirmStatus | Integer | Y | ACCEPTED(0) or REJECTED(1) |
| 58 | RejectReason | String | C | Present if QuoteConfirmStatus is REJECTED |

## AcceptQuote (35=UA)

RFQ creator accepts a quote from a market maker.

The exchange fills the earliest open quote at the named quote's price on the accepted side, which can be another maker's quote. AcceptedQuoteId (21024) on the AcceptQuoteStatus identifies it. See [RFQs](https://docs.kalshi.com/getting_started/rfqs.md#flow) for how that quote is chosen.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 117 | QuoteId | UUID | Y | Quote to accept |
| 21023 | RfqId | UUID | N | Server-assigned RFQ ID. If provided, the quote must belong to this RFQ. If omitted, the RFQ is resolved from QuoteId. |
| 54 | Side | Char | Y | FIX side (1=BUY, 2=SELL). For AcceptQuote, BUY accepts the maker's NO quote and SELL accepts the maker's YES quote. |
| 38 | OrderQty | Decimal | N | Contracts to accept as a fixed-point decimal. Supports `0.01`-contract increments |
| 11 | ClOrdID | String | N | Client order ID. Send it with RfqId (21023) to make a resend safe: a resend with the same ClOrdID and RfqId returns the original AcceptedQuoteId. Without RfqId, a resend whose named quote did not execute is rejected as expired |
| 453 | NoPartyIDs | Integer | N | Number of parties (only 1 supported) |
| 448 | PartyId | String | N | FCM SubtraderId for the customer on whose behalf the accept is submitted |
| 452 | PartyRole | Integer | N | 24 (CustomerAccount). Required when using PartyId |
| 21022 | PreferBetterQuote | Char | N | Y/N. N: the earliest open quote at the named quote's price fills, so you get the price and size you accepted. Y: the best-priced open quote fills instead, at its own price and size. Default: N |

## AcceptQuoteStatus (35=UC)

Exchange response to AcceptQuote.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 117 | QuoteId | String | Y | Quote identifier |
| 21025 | AcceptQuoteStatus | Integer | Y | ACCEPTED(0) or REJECTED(1) |
| 21024 | AcceptedQuoteId | UUID | C | Present when the accept succeeds. The quote that executes, which can differ from the requested QuoteId whether or not PreferBetterQuote is set, so reconcile fills to this id |
| 11 | ClOrdID | String | C | Echoed back when provided on the AcceptQuote request |
| 58 | Text | String | C | Rejection reason if REJECTED |

If an accepted quote does not execute, you receive an ExecutionReport (35=8) on the accept's ClOrdID (11) with OrdStatus Rejected (39=8), Text (58) `RFQ_EXECUTION_FAILED`, and OrderID (37) set to that ClOrdID. If your taker order had already been placed, its own reports carried the exchange's order ID in 37, so the two differ.

## RFQCancel (35=UE)

RFQ creator cancels/deletes an active RFQ.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 131 | QuoteReqId | UUID | C | Client-assigned RFQ ID from the original QuoteRequest. Required unless RfqId is provided |
| 21023 | RfqId | UUID | C | Server-assigned RFQ ID from QuoteRequestAck. Required unless QuoteReqId is provided |
| 453 | NoPartyIDs | Integer | N | Number of parties (only 1 supported) |
| 448 | PartyId | String | N | FCM SubtraderId for the customer on whose behalf the RFQ is canceled |
| 452 | PartyRole | Integer | N | 24 (CustomerAccount). Required when using PartyId |

## RFQCancelStatus (35=UB)

Exchange response to RFQCancel, or unsolicited with EXPIRED(2) when the exchange closes the RFQ itself.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 131 | QuoteReqId | String | Y | RFQ identifier (echoes back the ID from RFQCancel request) |
| 21013 | RFQCancelStatus | Integer | Y | CANCELED(0), REJECTED(1) or EXPIRED(2) |
| 21023 | RfqId | UUID | C | Server-assigned RFQ ID. Always present on EXPIRED(2) |
| 58 | Text | String | C | Rejection reason if REJECTED |

## QuoteRequestReject (35=AG)

Exchange notifies that an RFQ creation request was rejected or that a quote request was cancelled.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 58 | Text | String | Y | Reason the RFQ creation was rejected or the quote request was cancelled |
| 131 | QuoteReqId | String | Y | Request identifier |
| 658 | QuoteRequestRejectReason | Integer | Y | UNKNOWN\_SYMBOL(1), QUOTE\_REQUEST\_EXCEEDS\_LIMIT(3), INSUFFICIENT\_CREDIT(11), or OTHER(99). Invalid-combination rejects use OTHER(99) |
| 20187 | MVEValidationReasonCode | String | C | Stable combo-validation reason code on invalid-combination rejects: `conflicting_leg_outcomes`, `duplicated_legs`, or `invalid_market_combination` (mirrors the REST error `code`) |
| 20185 | NoMVEOffendingLegs | Integer | C | Number of offending MVE legs (repeating group). Present on invalid-combination rejects when the tickers are known |
| 20186 | MVEOffendingMarketTicker | String | C | Market ticker of an offending leg. One entry per `NoMVEOffendingLegs` |
| 21040 | RFQBatchId | UUID | C | ID of the RFQ batch, when the closed RFQ is a child of one |

> [!NOTE]
>
> Market makers do not send QuoteRequestReject when ignoring a request.

## RFQ Batches

An RFQ batch is several combo RFQs that a requester creates, and that market makers quote and confirm, as one
unit. Batches are created and accepted over REST; FIX serves the market maker side.

A KalshiRFQ session that logs on with `ReceiveRFQBatches<21045>=Y` receives each batch whole, as one
RFQBatchRequest (35=URB), in place of a QuoteRequest (35=R) for each child. A session without the flag
receives each child as an ordinary QuoteRequest only when the exchange announces the batch's children; see
[RFQ batch children](https://docs.kalshi.com/getting_started/rfqs.md#rfq-batch-children). Otherwise it receives nothing for the batch.
A sharded session receives the RFQBatchRequest and RFQBatchCancelStatus of the batches whose ID falls on its
shard, while an announced child's QuoteRequest is routed by its market ticker, like any RFQ. The flag gates only the messages the exchange
sends unsolicited: RFQBatchRequest, RFQBatchCancelStatus, and BatchQuoteStatusReports for batch quotes placed
outside FIX. It exists because a FIX engine without their dictionary entries rejects them. A session that sends
a BatchQuote, BatchQuoteCancel, or BatchQuoteConfirm receives its BatchQuoteStatusReport or
BatchQuoteConfirmStatus response with or without the flag.

| MsgType | Name | Direction | Purpose |
| - | - | - | - |
| URB | RFQBatchRequest | Exchange → Market Maker | A new batch to quote |
| URS | RFQBatchCancelStatus | Exchange → Market Maker | A batch closed |
| UQB | BatchQuote | Market Maker → Exchange | Price every child of a batch |
| UQS | BatchQuoteStatusReport | Exchange → Market Maker | The state of a batch quote |
| UQX | BatchQuoteCancel | Market Maker → Exchange | Withdraw a batch quote |
| UQC | BatchQuoteConfirm | Market Maker → Exchange | Confirm the children a batch quote won |
| UQD | BatchQuoteConfirmStatus | Exchange → Market Maker | The result of a BatchQuoteConfirm |

### RFQBatchRequest (35=URB)

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 21040 | RFQBatchId | UUID | Y | Server-assigned batch identifier |
| 60 | TransactTime | UTCTimestamp | Y | Batch creation time in UTC, at millisecond precision |
| 453 | NoPartyIDs | Integer | Y | Number of parties (always 1) |
| 448 | PartyId | String | Y | Requester public communications ID, obscured as on QuoteRequest |
| 79 | AllocAccount | Integer | N | The requester's subaccount. Sent only to the requester's own sessions |
| 21048 | AllowedLegMisses | Integer | C | The number of selected legs that may lose while each child's combo still pays: `0` for standard combos. Your BatchQuote must state the same value when it is above `0`. Absent when the rule could not be read: do not treat such a batch as standard |
| 21044 | NoRFQBatchRFQs | Integer | Y | Number of child RFQs (repeating group, delimited by `RfqId<21023>`) |

**Inside the `21044=NoRFQBatchRFQs` group**

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 21023 | RfqId | UUID | Y | The child RFQ's identifier. Group delimiter |
| 55 | Symbol | String | Y | The child's combo market ticker |
| 38 | OrderQty | Decimal | Y | Number of contracts as a fixed-point decimal; `0.00` for a child sized by target cost |
| 152 | CashOrderQty | Decimal | N | Target cost in dollars, for a child sized by target cost |
| 20180 | MultivariateCollectionTicker | String | N | The child's collection ticker |
| 20181 | NoMultivariateSelectedLegs | Integer | N | Number of legs (nested repeating group) |
| 20182 | MultivariateSelectedEventTicker | String | N | Event ticker for the leg |
| 20183 | MultivariateSelectedMarketTicker | String | N | Market ticker for the leg |
| 20184 | MultivariateSelectedSide | String | N | Side for the leg ("yes" or "no") |

### RFQBatchCancelStatus (35=URS)

Sent unsolicited when a batch closes. When a batch executes, the requester and every maker whose batch quote
won get no RFQBatchCancelStatus. Winning makers learn their fills from the execution reports of the children
they won. These reports reach a KalshiRFQ connection only in
[listener mode](https://docs.kalshi.com/fix/listener-sessions.md#required-logon-fields); otherwise, receive them on a KalshiNR or KalshiRT
listener session for the account or subaccount. Binary FIX v2 makers can also
[subscribe to template 320](https://docs.kalshi.com/fix/binary-data.md#private-maker-outcomes) for the
executed and failed children of their own batch quote, even when none filled.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 21040 | RFQBatchId | UUID | Y | Batch identifier |
| 21013 | RFQCancelStatus | Integer | Y | `2`=Expired |

### BatchQuote (35=UQB)

A batch quote prices every child of the batch. To replace your open batch quote on a batch, send another
BatchQuote with a new `BatchQuoteId<21042>` from the same `AllocAccount<79>`. Reusing an ID that is already
open is rejected, and the earlier quote stays live. A BatchQuote from a different subaccount is a separate
quote and does not replace the first.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 21040 | RFQBatchId | UUID | Y | Batch identifier (from RFQBatchRequest) |
| 21042 | BatchQuoteId | UUID | Y | Client-assigned identifier: a lowercase, hyphenated UUID. Any other spelling is rejected |
| 21043 | NoBatchQuoteEntries | Integer | Y | Number of child quotes (repeating group, delimited by `RfqId<21023>`), one per child of the batch. A batch currently has at most 120 children; the limit can change |
| 18 | ExecInst | Char | N | `6`=Post Only |
| 79 | AllocAccount | Integer | N | Subaccount number (0-63) to quote from |
| 21015 | RestRemainder | Char | N | `Y` keeps a child's unfilled maker order resting on the public book, where it can still trade, when the requester's order does not fill for lack of volume. If the requester's order is rejected (for example, for insufficient balance) or its outcome is unknown, the maker order is cancelled even with `Y`. `N` (default) always cancels it |
| 21048 | AllowedLegMisses | Integer | C | The number of selected legs that may lose while the batch's combos still pay, as you priced them. Required when the batch's `AllowedLegMisses<21048>` is above `0`, under the same rule as on Quote (35=S) |

**Inside the `21043=NoBatchQuoteEntries` group**

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 21023 | RfqId | UUID | Y | The child RFQ being priced. Group delimiter |
| 132 | BidPx | Decimal | C | Yes bid, in the session's price format |
| 133 | OfferPx | Decimal | C | No bid, in the session's price format |

Each entry needs at least one of `BidPx<132>` and `OfferPx<133>`.

### BatchQuoteStatusReport (35=UQS)

Answers a BatchQuote or a BatchQuoteCancel, and is sent unsolicited when the requester accepts.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 21042 | BatchQuoteId | UUID | Y | Your batch quote identifier, exactly as sent |
| 21040 | RFQBatchId | UUID | Y | Batch identifier |
| 297 | QuoteStatus | Integer | Y | `10`=Pending (stored), `5`=Rejected, `17`=Cancelled, `0`=Accepted |
| 79 | AllocAccount | Integer | N | Subaccount the batch quote belongs to |
| 58 | Text | String | N | Reason, when rejected |
| 21047 | RetryAfter | Integer | N | Seconds until you may quote again, when rejected for a quote timeout |
| 54 | Side | Char | N | When accepted: `1`=the requester took your Yes bids, `2`=your No bids |
| 21043 | NoBatchQuoteEntries | Integer | N | When accepted: the children your batch quote won. Other makers may have won the rest |

**Inside the `21043=NoBatchQuoteEntries` group (accepted only)**

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 21023 | RfqId | UUID | Y | The child RFQ you won. Group delimiter |
| 117 | QuoteId | UUID | N | The child quote that was accepted |
| 55 | Symbol | String | N | The child's combo market ticker |
| 38 | OrderQty | Decimal | N | Number of contracts, for a child sized by contracts |
| 132 | BidPx | Decimal | C | Your accepted Yes bid, when `Side<54>=1` |
| 133 | OfferPx | Decimal | C | Your accepted No bid, when `Side<54>=2` |
| 134 | BidSize | Decimal | N | Contracts your Yes bid buys |
| 135 | OfferSize | Decimal | N | Contracts your No bid buys |

After an Accepted report, confirm with BatchQuoteConfirm.

### BatchQuoteCancel (35=UQX) and BatchQuoteConfirm (35=UQC)

Both carry the same two fields. A BatchQuoteCancel is answered with a BatchQuoteStatusReport (Cancelled, or
Rejected with a reason); a BatchQuoteConfirm with a BatchQuoteConfirmStatus.

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 21040 | RFQBatchId | UUID | Y | Batch identifier |
| 21042 | BatchQuoteId | UUID | Y | Your batch quote identifier |

### BatchQuoteConfirmStatus (35=UQD)

| Tag | Name | Type | Required | Description |
| - | - | - | - | - |
| 21042 | BatchQuoteId | UUID | Y | Your batch quote identifier |
| 21010 | QuoteConfirmStatus | Integer | Y | Accepted or Rejected, as on QuoteConfirmStatus (35=U8) |
| 58 | Text | String | N | Reason, when rejected |

## Example Workflow

### RFQ Creator Flow

```fix Create RFQ (Creator → Exchange) theme={null}
8=FIXT.1.1|35=R|131=client-req-123|146=1|55=HIGHNY-23DEC31|38=100|
```

```fix Create RFQ with MVE Legs (Creator → Exchange) theme={null}
8=FIXT.1.1|35=R|131=client-req-456|146=1|38=100|20180=PARLAY-COLLECTION|20181=2|20182=EVENT1|20183=MKT1|20184=yes|20182=EVENT2|20183=MKT2|20184=no|
```

```fix Replace an Existing RFQ (Creator → Exchange) theme={null}
8=FIXT.1.1|35=R|131=client-req-124|146=1|55=HIGHNY-23DEC31|38=100|21016=Y|
```

```fix Replace on Behalf of an FCM Subtrader (Creator → Exchange) theme={null}
8=FIXT.1.1|35=R|131=client-req-457|146=1|38=100|21016=Y|453=1|448=subtrader-uuid|452=24|20180=PARLAY-COLLECTION|20181=2|20182=EVENT1|20183=MKT1|20184=yes|20182=EVENT2|20183=MKT2|20184=no|
```

```fix QuoteRequestAck (Exchange → Creator) theme={null}
8=FIXT.1.1|35=b|131=client-req-123|303=1|21023=server-rfq-456|100=0|
```

```fix QuoteRequestAck with Resolved Ticker (Exchange → Creator) theme={null}
8=FIXT.1.1|35=b|131=client-req-456|303=1|21023=server-rfq-789|55=PARLAY-MKT-ABC|100=1|
```

```fix Quote Notification (Exchange → Creator) theme={null}
8=FIXT.1.1|35=S|117=quote-789|131=server-rfq-456|55=HIGHNY-23DEC31|132=0.7500|133=0.2500|38=100|60=20260924-14:30:05.123|453=1|448=quoter-public-id|452=35|
```

```fix Accept Quote (Creator → Exchange) theme={null}
8=FIXT.1.1|35=UA|117=quote-789|21023=server-rfq-456|54=1|38=100|11=client-accept-123|
```

```fix AcceptQuoteStatus (Exchange → Creator) theme={null}
8=FIXT.1.1|35=UC|117=quote-789|21025=0|21024=quote-789|11=client-accept-123|
```

```fix Cancel RFQ (Creator → Exchange) theme={null}
8=FIXT.1.1|35=UE|131=client-req-123|
```

```fix RFQCancelStatus (Exchange → Creator) theme={null}
8=FIXT.1.1|35=UB|131=client-req-123|21013=0|
```

### Market Maker Flow

```fix QuoteRequest (Exchange → MM) theme={null}
8=FIXT.1.1|35=R|131=server-rfq-456|146=1|55=HIGHNY-23DEC31|38=100|453=1|448=anon-456|
```

```fix Quote Response (MM → Exchange) theme={null}
8=FIXT.1.1|35=S|117=quote-789|131=server-rfq-456|55=HIGHNY-23DEC31|132=75|133=25|
```

```fix Quote Status Pending (Exchange → MM) theme={null}
8=FIXT.1.1|35=AI|117=quote-789|131=server-rfq-456|297=10|38=100|132=75|133=25|60=20260924-14:30:05.123|
```

```fix Quote Accepted (Exchange → MM) theme={null}
8=FIXT.1.1|35=AI|117=quote-789|131=server-rfq-456|297=0|54=1|38=100|
```

```fix Quote Confirmation (MM → Exchange) theme={null}
8=FIXT.1.1|35=U7|117=quote-789|21023=server-rfq-456|
```

```fix QuoteConfirmStatus (Exchange → MM) theme={null}
8=FIXT.1.1|35=U8|117=quote-789|21010=0|
```


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.