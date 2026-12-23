---
url: https://docs.kalshi.com/fix-margin/drop-copy
lastmod: 2026-12-22T21:39:38.416Z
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

# Drop Copy Session

> Recover missed margin execution reports and query historical order events

> [!WARNING]
>
> **This is not a traditional drop copy session.** Kalshi's Drop Copy uses a request-response pattern for querying historical execution reports. For a real-time streaming feed, use a [Listener Session](https://docs.kalshi.com/fix-margin/listener-sessions.md) on KalshiRT instead.

> [!NOTE]
>
> Historical execution-report replay through EventResendRequest (35=U1) requires allowlisting for your user account on both `KalshiNR` and `KalshiDC` sessions. Contact [institutional@kalshi.com](mailto:institutional@kalshi.com) to request access. Requests from accounts that are not allowlisted are rejected with EventResendReject (35=U3), reason `5` (NOT\_ENABLED). Allowlisting does not backfill earlier events.

Execution reports are retained for 24 hours. Requests for execution reports 24 hours old or older are best effort and may be rejected. Only ExecutionReport (35=8) messages are returned. Rejects and pending orders (ExecID `"-1;-1"`) are excluded. Fills on a spread market are excluded too: they send no execution report live, so there is none to resend.

The 24-hour period includes maintenance periods. Requests for unavailable history are rejected with `EventResendReject` (35=U3), reason `3`.

> [!NOTE]
>
> Resent messages have new FIX sequence numbers, different from their original numbers on the trading session. Use ExecID to reconcile.

For perpetual orders with `21007=Y`, replay omits the separate cancel report. Suppose two of three contracts fill in separate trades. Both fills show `OrderQty=3`. `LeavesQty` goes from 1 to 0 if the third contract is canceled immediately, or from 2 to 1 if it rests.

## EventResendRequest (35=U1)

Request execution reports within a specified ExecID range.

Pass ExecIDs exactly as received. Each request replays one ExecID sequence, identified by `LastMkt` (tag 30), so `BeginExecID` and `EndExecID` must come from the same sequence. After a disconnect, send one request per sequence.

| Tag | Name | Description | Required |
| - | - | - | - |
| 21001 | BeginExecID | Starting ExecID (inclusive) | Yes |
| 21002 | EndExecID | Ending ExecID (inclusive). Defaults to the latest ExecID on the same sequence if omitted. | No |

**Example:**

```fix theme={null}
8=FIXT.1.1|35=U1|21001=12345;67890|21002=12350;67895|
```

## EventResendComplete (35=U2)

Sent after all requested events have been resent.

A valid range with no matching execution reports for your account completes with `ResendEventCount=0`.

| Tag | Name | Description | Required |
| - | - | - | - |
| 45 | RefSeqNum | MsgSeqNum of the EventResendRequest | Yes |
| 21003 | ResendEventCount | Total number of events resent | Yes |

## EventResendReject (35=U3)

Sent when a resend request cannot be fulfilled.

| Tag | Name | Description | Required |
| - | - | - | - |
| 45 | RefSeqNum | MsgSeqNum of the EventResendRequest | Yes |
| 21004 | EventResendRejectReason | Rejection code: `1`=Too many resend requests, `2`=Server error, `3`=BeginExecID too small (requested history unavailable), `4`=EndExecID too large, `5`=User not allowlisted for historical replay | Yes |


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.