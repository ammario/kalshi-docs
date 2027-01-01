---
url: https://docs.kalshi.com/changelog
lastmod: 2026-12-31T15:17:44.076Z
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

# API Changelog

> Stay updated with API changes and version history

You can subscribe to the RSS changelog at `/changelog/rss.xml` if you'd like to stay ahead of breaking changes.

This changelog is a work in progress. As always, we welcome any feedback in our Discord #dev channel!

This changelog covers Kalshi's REST, WebSocket, and FIX APIs across both the
Predictions and Margin exchanges. Use the entry tags to filter by API
surface (`REST`, `WebSocket`, `FIX`) or exchange (`Predictions`, `Margin`).
FIX API changes, previously tracked on a separate page, now live here under
the `FIX` tag.

**January 7, 2027**

`orderbook_delta.ts`, `ticker.time`, and the `user_order` fields `created_time`,
`last_update_time`, and `expiration_time` now carry up to six fractional digits.
These fields are new on Margin and no longer deprecated on Predictions.

**January 1, 2027**

A `liquidity` program that starts at or after **January 1, 2027, 12:00 AM ET**
is scored and paid for each 24 hours from its `start_date`, not once for the
whole period. `period_reward` on `GET /incentive_programs` is still the total
pool for the period, split into equal daily pools. What a day pays out depends
on scores and on excluded snapshots. The minimum payment is \$0.01 per user for
each day.

`paid_out` becomes `true` after the program ends, every day has been scored
and all payments due have been submitted. Programs that start earlier are
still scored and paid once for the whole period. No fields change.

**January 7, 2027**

Eligible self-clearing members can use `POST /portfolio/intra_exchange_instance_transfer`
to move funds between Predictions shard 0 and their USD futures settlement balance.
Use the primary account on both sides. Set `amount` in centicents, in multiples of 100.

**December 31, 2026**

Removed an enum value from `MarginCorporateAction.status` that production
never used and can no longer assign.

**December 31, 2026**

`GET /margin/corporate_actions` returns notices updated in the last 30 days,
up from seven days. Scheduled notices are still returned regardless of age.

**January 14, 2027**

**Breaking change.** The public production trading host `external-api.kalshi.com`
will stop accepting REST `GET` requests when [scheduled maintenance](https://docs.kalshi.com/getting_started/maintenance_and_pauses.md#scheduled-maintenance)
starts on **Thursday, January 14, 2027 at 3:00 AM ET**. This applies to
Predictions and Margin. [Demo](#demo-rest-reads) changes first, on **December 28, 2026**.

**If you send `GET` requests to the trading host**, move them to
`https://external-api-read.kalshi.com/trade-api/v2` before maintenance.
This includes market data, balances, orders, and positions. Keep `POST`,
`PUT`, and `DELETE` on `external-api.kalshi.com`. Paths, query parameters,
and signing stay the same. If you use [PrivateLink](https://docs.kalshi.com/getting_started/api_environments.md#private-connectivity),
set up a separate read endpoint first.

**No code change is needed** for requests to the shared host
`api.elections.kalshi.com` or for WebSockets. Python and TypeScript SDKs
3.42.0 and later route reads automatically for standard Kalshi URLs.
Make sure the SDK can reach the read host over HTTPS.
See [REST endpoints and SDK examples](https://docs.kalshi.com/getting_started/api_environments.md#rest-api).

**December 28, 2026**

**Breaking change in Demo.** On **December 28, 2026**, the Demo trading host
`external-api.demo.kalshi.co` will stop accepting REST `GET` requests for
Predictions and Margin.

**If you send `GET` requests to the Demo trading host**, move them to
`https://external-api-read.demo.kalshi.co/trade-api/v2`. Keep `POST`, `PUT`,
and `DELETE` on `external-api.demo.kalshi.co`. Paths, query parameters,
and signing stay the same.

**No code change is needed** for requests to the shared host
`demo-api.kalshi.co` or for WebSockets. Python and TypeScript SDKs 3.42.0
and later route reads automatically for standard Kalshi URLs. Make sure
the SDK can reach the Demo read host over HTTPS.
See [REST endpoints and SDK examples](https://docs.kalshi.com/getting_started/api_environments.md#rest-api)
to test your changes before the January 14 production cutoff.

**December 31, 2026**

`GET /margin/corporate_actions` adds `halts_trading` to the `cash` and `split` terms.
For actions that halt trading, `halt_time` and `reopen_time` give the scheduled
times when available. `cash.adjust_mark_price` tells you whether the approved cash
action calls for a settlement mark price adjustment, even if trading stays open.
See [Corporate Actions](https://docs.kalshi.com/margin/corporate-actions.md).

**December 31, 2026**

`funding_amount` on `GET /margin/funding_history` returns six decimal places
instead of four. A funding payment that is not a whole multiple of `$0.0001`
was truncated toward zero at four decimals; it is now returned exactly to
`$0.000001`, for example `-0.000569` instead of `-0.0005`.

**January 7, 2027**

After the January 7 release, `balance_available_fp` on
[Get Settlement Balance](https://docs.kalshi.com/api-reference/get-settlement-balance.md) and
`settlement_balance_fp` in settlement estimates will include the cash backing
maintenance margin, so from then on stop adding maintenance margin back to
them. Withdrawals must still leave enough for maintenance margin and any
estimated settlement payment. Obligation `amount_fp` and estimate
`total_amount_fp` will exclude maintenance margin changes, which are still
reported separately. The matching `_centicents` fields change the same way.

**December 24, 2026**

Dedicated read endpoints are now available in production and Demo. Send
**all REST GET requests** to the read host for your environment. This includes
market data and private reads such as balances, orders, fills, and positions.

* **Production** `https://external-api-read.kalshi.com/trade-api/v2`
* **Demo** `https://external-api-read.demo.kalshi.co/trade-api/v2`

Keep `POST`, `PUT`, and `DELETE` requests on your trading host. For example,
look up an order on the read host and cancel it on the trading host.
Request paths, query parameters, and API key signing stay the same.

Trading hosts stop accepting REST GETs on December 28, 2026 in Demo and
January 14, 2027 at 3:00 AM ET in production. Python and TypeScript SDKs
starting with 3.42.0 route GETs automatically. In earlier versions, use
separate clients for reads and writes.
See [REST endpoints and migration examples](https://docs.kalshi.com/getting_started/api_environments.md#rest-api).

**December 31, 2026**

`CreateQuote` rejects a [post-only quote](https://docs.kalshi.com/getting_started/rfqs.md#post-only-quotes)
that would cross the book. Confirmed post-only quotes continue to reject
at execution time if there is crossing liquidity.

**December 31, 2026**

GET endpoints omit new post-only orders that crossed on entry and were cancelled immediately.

| Exchange | Affected endpoint | Result |
| - | - | - |
| Predictions | `GET /portfolio/orders/{order_id}` | `404` |
| Margin | `GET /margin/orders/{order_id}` | `404` |
| Predictions | `GET /portfolio/orders/{order_id}/queue_position` | `404` |
| Predictions | `GET /portfolio/orders` | Order omitted |
| Margin | `GET /margin/orders` | Order omitted |

Cancellation notifications remain available.

* **WS** reports `last_update_reason: PostOnlyCrossCancel` on `user_orders`.
* **FIX** execution reports include `POST_ONLY_CROSS` in Text (58).
* **Create Order** returns `400 invalid_order` with `details` set to `post only cross`.

**December 31, 2026**

An RFQ batch can now carry every combination of two or more legs from seven
picks, and each child up to seven legs. The limits in force when you create a
batch can be lower than 120 children and 7 distinct legs.

Makers should handle up to 120 entries in a batch quote, including the FIX
`NoBatchQuoteEntries<21043>` group. A REST acceptance can include up to 120 minimum bids.

**December 31, 2026**

The most children and distinct legs you can create an RFQ batch with can now
change at any time, without a release. They can be lower than the 120 children
and 7 distinct legs makers should be ready to quote.

Creating a batch above a limit in force returns `400 invalid_parameters`. A batch that
already exists is not affected.

The OpenAPI schemas no longer set `maxItems` on `children`,
`selected_markets`, `quotes` or `min_bids`, so SDKs generated from them do not
enforce the limits. Makers should size a batch quote, including the FIX
`NoBatchQuoteEntries<21043>` group, from the children the batch has.

**December 31, 2026**

On spread markets, `orderbook_snapshot` could omit bids and asks at zero
or negative prices even after `orderbook_delta` reported them. Both the
initial snapshot and `get_snapshot` now include those levels until the
last order at that price leaves the book.

**December 24, 2026**

Use Cancel All as an emergency ripcord. For routine cancellations, cancel orders by ID.

The Cancel All endpoint enforces an internal limit of **50,000 cancels per second
per account**, separately for Predictions and Margin. Concurrent calls do not
increase throughput.

**December 24, 2026**

SBE v2 adds microsecond timestamps on WebSocket and FIX.

* **WebSocket SBE v2** for [Predictions](https://docs.kalshi.com/websockets/binary-data.md#connect) and [Margin](https://docs.kalshi.com/margin-ws/websockets/binary-data.md#connect) — `updatedTsMicros` on order book deltas, `eventTsMicros` on tickers, and `createdTsMicros`, `lastUpdatedTsMicros` and `expirationTsMicros` on user orders.
* **[FIX SBE v2](https://docs.kalshi.com/fix/binary-data.md#market-data)** — `entryTimeMicros` on market data, plus higher precision for `transactTimeMicros`, `expireTimeMicros` and `estimatedResumeMicros`.

**[Predictions FIX RFQ makers](https://docs.kalshi.com/fix/binary-data.md#maker-rfq-fields-in-v2)** can read `yesSettlementValue` on each leg of an individual or batch RFQ and `eventTicker` on the RFQ market. Zero is a known payout. Null means the value was unavailable at RFQ creation. Close reports add deletion times. Quote status reports include target costs when available. The displayed requester ID appears on individual quote acknowledgments and on individual and batch acceptances. Pending batch acknowledgments list the stored child quotes.

Set bit 11 in both v2 maker Logon option masks to [subscribe to private maker outcomes](https://docs.kalshi.com/fix/binary-data.md#private-maker-outcomes). `MakerQuoteExecuted` (319) links quotes to maker orders. `MakerBatchQuoteExecuted` (320) lists the children your batch quote won and which executed or failed, including when all failed. Each subscribed session receives the outcomes for its account or locked subaccount.

Templates 310–312 and 315–317 have changed. If you use an earlier v2 schema for maker RFQs, **regenerate your codec from the [updated v2 XML](https://docs.kalshi.com/fix/kalshi-fix-sbe-v2.xml)** before connecting to the updated gateway.

Opt in through the WebSocket subprotocol or FIX Logon. WebSocket JSON, text FIX and SBE v1 are unchanged.

**December 24, 2026**

A `409 DECREASE_POSITION_ONLY` response on Predictions and Margin order
requests will carry a message that says which orders a closing-only account
can place. Until now the message repeated the code. The `code` is unchanged;
see [Order Errors](https://docs.kalshi.com/getting_started/order_errors.md) for Predictions and
[Margin order rejections](https://docs.kalshi.com/margin.md#order-rejections) for Margin.

**December 24, 2026**

[Create Order](https://docs.kalshi.com/api-reference/orders/create-order-v2.md) can return `409 order_in_progress`
if an identical request with the same `client_order_id` is still pending.
A one-order batch can return the same code in its entry error.
Wait for the original response or [check the outcome](https://docs.kalshi.com/getting_started/order_errors.md#when-the-outcome-is-unknown)
before retrying.

**December 24, 2026**

Reading an individual RFQ or RFQ batch by ID will require the same account
access as listing it. Applicant accounts will receive `403 permission_denied`
on these detail requests.

**December 24, 2026**

Creating an RFQ can cost more tokens when
[few of your RFQs end with an accepted quote](https://docs.kalshi.com/getting_started/rfqs.md#unaccepted-rfqs). If that raises the
cost above what your Write bucket holds, the create now returns `403` with code `rfq_cost_exceeds_limit`.
It returned `429` `too_many_requests` before, although no retry could succeed. Retrying does not help until
the cost falls. Creates that fit your Write bucket are not affected.

**December 24, 2026**

Send both `count` and `price` on REST amendments. On FIX Cancel/Replace
(`35=G`), send both `OrderQty` (`38`) and `Price` (`44`). This requirement
also applies to binary FIX template 202.

To change only the quantity, repeat the current limit price. To change only
the price, repeat the total quantity, including any fills. To change only
the expiry, repeat both values.

**December 17, 2026**

The lookback for settled markets, candlesticks, trades, fills and settled
positions will gradually shorten from 60 to 35 days. The order lookback is
unchanged. Check `GET /historical/cutoff` for current timestamps.

**December 24, 2026**

`GET /portfolio/deposits` can return `points` as a deposit's `type`, for
deposits funded with a partner's loyalty points. Clients that validate
`Deposit.type` against the previous values should accept the new one.

**December 17, 2026**

ExecutionReports for immediate-or-cancel orders canceled with nothing filled
now carry Text (58) = `IMMEDIATE_OR_CANCELLED` on all sessions.

**December 17, 2026**

`PUT /margin/isolated/positions/{ticker}/exit_trigger`,
`PUT /margin/cross/positions/{ticker}/exit_trigger` and
`PUT /margin/cross/positions/{ticker}/exit_trigger/{trigger_id}` accept a cap
for each leg, in dollars (`stop_loss_slippage_amount`,
`take_profit_slippage_amount`) or basis points (`stop_loss_slippage_bps`,
`take_profit_slippage_bps`): how far that leg's exit order may fill past the
mark (stop-loss, trailing stop) or the take-profit price. An edit that omits a
leg's cap keeps it. Exit triggers return the caps.

**December 17, 2026**

`GET /margin/orders` and `GET /margin/orders/{order_id}` return `subaccount`
for orders that cancel, amend and decrease can target by subaccount number,
0 for the primary subaccount or 1-63 for a numbered subaccount. Pass it as
the `subaccount` query parameter on those calls. It is omitted otherwise, for
example for managed isolated, ISV and swaps orders.

**December 17, 2026**

* **`strike_period` on events.** `GET /events`, `GET /events/multivariate`
  and `GET /events/{event_ticker}` returned `"strike_period": ""` on events
  that do not use a period strike. The field is now omitted on those events, as
  documented. Events with a period strike are unchanged.
* **`functional_strike` removed from the Market schema.** It was never
  populated; responses are unchanged.
* **Deprecation flags.** `associated_event_tickers`,
  `is_single_market_per_event` and `is_all_yes` on multivariate event
  collections, and the top-level `markets` array on
  `GET /events/{event_ticker}`, were described as deprecated but not flagged
  in the spec. They now carry `deprecated: true`; they are still returned.

**December 17, 2026**

From this release the Predictions and Perps OpenAPI specs declare the error
response body the API has always returned. In most cases that is:

```json theme={null}
{ "error": { "code": "...", "message": "...", "details": "..." } }
```

The shared error responses in the specs currently declare `code`,
`message` and `details` at the top level of the body. **API responses do
not change.** What changes is the error model in clients generated from the
specs, including the Kalshi SDKs: for these responses the fields are read
under `error`.
Operations that declare their own error body, such as `GET /exchange/status`
on `503`, are unchanged.

A `400` can have one of three bodies, and the specs will declare all three:
the error object under `error`; the error object itself, with `code` at the
top level, for some requests whose body or query string fails to parse or
validate; and a top-level `msg` alone for some path or query parameters that
fail to parse. The kind of mistake does not tell you which body you get, so
check which fields are present.

If you parse error responses yourself, nothing changes. If you read error
fields from a generated error model, once you regenerate or upgrade read
them under `error` when it is present, and otherwise from the top level.

**December 17, 2026**

`GET /communications/rfqs`, `GET /communications/quotes` and
`GET /multivariate_event_collections` will cap `limit` at their documented
maxima (100, 500 and 200). Until then a larger `limit` is applied as given.
From this release a request with a larger `limit` is not rejected: the
value is clamped to the maximum, and the response includes a `cursor` when
more results remain. If you send a `limit` above these maxima, follow the
`cursor` to read every page.

The exception is `GET /communications/quotes` with `rfq_id`, where `limit`
is still applied as given. To read all of one RFQ's quotes, send a `limit`
large enough to return them in one page; do not page through that listing
with the cursor.

**December 17, 2026**

A subaccount can now set a multiplier for a market so that its fills count more, less, or not at all
toward order group limits. Each contract filled in the market adds `multiplier` to the rolling
15-second total of the order's group; markets without one count 1 per contract, and `0` exempts the
market. Multipliers range from 0 to 10,000, apply to fills after the update, and are cleared when the
market settles.

Set one with `PUT /portfolio/order_group_multipliers` and list them with
`GET /portfolio/order_group_multipliers`. Multipliers are available on prediction markets only.

See [Order Groups](https://docs.kalshi.com/getting_started/order_groups.md#market-multipliers).

**December 10, 2026**

`GET /margin/markets` and `GET /margin/markets/{ticker}` return
`reporting_contract_size`: the size of the contract defined in the market's
filed product specification, in the same units as `contract_size`. CFTC
large-trader reporting counts positions in these reporting contracts, so one
reporting contract is `reporting_contract_size` / `contract_size` contracts;
on `KXBTCPERP`, 1 BTC is 10,000 contracts of 0.0001 BTC.

**December 10, 2026**

The Predictions and Perps OpenAPI specs now declare responses the API
already returns. No behavior has changed.

* `429` on order cancel and decrease, order groups, block trade proposals,
  RFQs, quotes, RFQ batches and the `/historical` endpoints.
* `403` on the authenticated endpoints among them.
* `400` on order cancels and order group endpoints, for an out-of-range
  `subaccount` or a malformed `order_group_id`.
* `409` on cancelling or accepting a block trade proposal that is no longer
  pending.
* `404` on listing or cancelling Perps exit triggers for an unknown market.
* `403`, `429` and `503` on the Perps transfer between subaccounts.
* `Deposit.type` adds `bank_transfer` and `cash_voucher`; `Withdrawal.type`
  adds `bank_transfer`. Clients that validate these fields against the
  previous values should accept the new ones.

**December 10, 2026**

`NewOrderSingle` (`35=D`) takes its account from `NoPartyIDs` (`453`) when the
group is present and does not use `AllocAccount` (`79`). Previously an
`AllocAccount` that was not a subaccount number from 0 to 63 was ignored on
such a message. It is now rejected with a session-level Reject (`35=3`,
`371=79`, `373=6`), the same as on a message without `NoPartyIDs`. A valid
`AllocAccount` sent alongside `NoPartyIDs` is still accepted and unused.

**December 10, 2026**

Send `SecurityStatusRequest` (`35=e`) with `263=3` to receive the current
status of a market before its live updates. See [Security Status](https://docs.kalshi.com/fix/market-data.md#security-status).

**December 10, 2026**

`GET /margin/markets` accepts up to 100 comma-separated market tickers in the
`tickers` query parameter and returns only those markets. It combines with
`status`, and tickers that are not perps markets are ignored.

**December 10, 2026**

Subscribers to `market_lifecycle_v2` receive `event_finalized` once every market in an
event has settled, after the `settled` message for the last one. The message includes the
`event_ticker` and `finalized_ts` in Unix seconds. Multivariate (`KXMVE`) and cover
(`KXRFQ`) events are not included. See the
[market lifecycle channel](https://docs.kalshi.com/websockets/market-and-event-lifecycle.md).

**December 10, 2026**

An account can be blocked from creating RFQs. `POST /communications/rfqs` then returns `403` with code
`rfq_creation_blocked`. Retrying does not help; contact support for help. The account's open RFQs, quotes
and orders are not affected.

On FIX, the `QuoteRequestReject` (AG) `Text<58>` is `RFQ_CREATION_BLOCKED` and
`QuoteRequestRejectReason<658>` is `99` (Other).

**December 10, 2026**

**Quote burst:** if you would otherwise receive a quote timeout, your target confirmation threshold drops
for three minutes. This can happen at most once per hour.

**Quote stats:** use [Get Quote Stats](https://docs.kalshi.com/api-reference/communications/get-quote-stats.md) to see your accepted,
confirmed and penalized quote counts over your latest 10,000 accepted quotes and when your latest burst began.

**December 10, 2026**

Collections returned by `GET /multivariate_event_collections` and
`GET /multivariate_event_collections/{collection_ticker}` now include `allowed_leg_misses`: the number of
selected legs that may lose while a combo from the collection still pays Yes. `0` is a standard
collection; a positive value is a collection whose combos pay Yes when at least N minus that many legs
win. The value is set when the collection is created, never changes, and is the same value every market
and RFQ from the collection carries, so you can tell a collection's rule before any market or RFQ on it
exists.

The field is omitted only when the collection's rule cannot be read; do not treat a collection without
it as standard.

**December 10, 2026**

**Cancellation reasons expanded in FIX Tag 58**

See [Predictions](https://docs.kalshi.com/fix/order-entry.md#text-field-values-58) and [Margin](https://docs.kalshi.com/fix-margin/order-entry.md#text-field-values-58) Order Entry for reference.

**December 10, 2026**

Predictions and Margin REST amend requests no longer require `price`. Omit it
to keep the order's resting price, for example on a size-only or expiry-only
amendment. A `price` of `"0.0000"` is a request to change the price. Event
markets and native Margin markets now reject it; it used to keep the resting
price.

FIX replace (`35=G`) still keeps the resting price when `Price` (`44`) is
omitted. Event markets and native Margin markets now reject `44=0`; it used
to keep the resting price.

**December 15, 2026**

For Metals, Energy, and Indices, the [decimal order entry rollout date](https://docs.kalshi.com/margin/decimal-order-entry.md#rollout-timeline) has been amended from December 10 to December 15.
The Trailing Equities rollout has been amended from December 10 to December 11.

**December 3, 2026**

Settlements returned by `GET /portfolio/settlements` now include `value_dollars`: the payout of a single
Yes contract as a fixed-point dollar string, the same value as the market's `settlement_value_dollars`. Both
`value` and `value_dollars` are omitted when the market has no recorded settlement value; an omitted field
is not a payout of `"0.0000"`.

Settlements also include `revenue_dollars`: the total revenue of the settlement as a fixed-point dollar
string. It is on every settlement the API returns.

The existing `value` and `revenue` fields are now deprecated in favor of `value_dollars` and
`revenue_dollars`. Both are in whole cents and round down, so a scalar market that pays a fraction of a cent,
such as a combo that allows leg misses settling at `"0.0081"`, reads `value: 0`, and one contract of it reads
`revenue: 0`. They keep their current behavior and have no removal date yet.

**December 3, 2026**

Two values that can carry fractions of a cent were stated only in whole cents, rounded down. Each now has a
fixed-point dollar string beside it, in the same format as the rest of the API:

| Endpoint | New field | Replaces |
| - | - | - |
| `GET /portfolio/balance` | `portfolio_value_dollars` | `portfolio_value` (cents) |
| `GET /portfolio/summary/total_resting_order_value` | `total_resting_order_value_dollars` | `total_resting_order_value` (cents) |

The integer fields are now deprecated in favor of the new ones. They keep their current values and have no
removal date yet. The new fields are on every response but are not listed as required in the schema, so a
client generated from it still reads responses from before the rollout.

**December 3, 2026**

A market's isolated subaccount, numbered 64 through 4095, now reports
`subaccount_type` `managed_isolated` instead of `isolated` on margin balance,
position, risk, funding and corporate action rows, and on the WebSocket
order, fill and orderbook delta messages. Its `subaccount` number is
unchanged. Clients that look for `isolated` to find isolated positions
should also accept `managed_isolated`.

**December 3, 2026**

The FIX dictionary and the [RFQ messages](https://docs.kalshi.com/fix/rfq-messages.md#rfq-batches) page now describe the RFQ batch
messages for market makers: RFQBatchRequest (`35=URB`), RFQBatchCancelStatus (`URS`), BatchQuote (`UQB`),
BatchQuoteStatusReport (`UQS`), BatchQuoteCancel (`UQX`), BatchQuoteConfirm (`UQC`) and
BatchQuoteConfirmStatus (`UQD`), and the `ReceiveRFQBatches<21045>` Logon option. That option subscribes a
KalshiRFQ session to whole-batch announcements, batch closes, and the status of batch quotes placed outside
FIX; replies to the batch messages a session sends arrive without it. The messages themselves are unchanged.

**December 10, 2026**

`GET /dlp_programs` lists the Designated Liquidity Provider (DLP) programs
from the public listing behind the DLP Rewards page:

* `bidding_periods`: the programs of rounds taking bids now, each with its
  series, incentive period, how many DLPs it seeks (`target_dlps`) and when
  bidding closes (`closes_ts`).
* `incentivized_series`: the programs whose DLPs are selected and whose
  incentive period has not ended, each with how many were selected
  (`selected_dlps`).

**December 3, 2026**

Subscribers to `market_lifecycle_v2` receive `milestone_updated` when a public field
on an existing milestone changes. Timestamp-only updates are skipped. The message
includes the milestone ID, update time in Unix microseconds, and the full public
milestone returned by Get Milestone. See the
[market lifecycle channel](https://docs.kalshi.com/websockets/market-and-event-lifecycle.md).

**December 3, 2026**

A child of an RFQ batch, sent to KalshiRFQ sessions as an ordinary
QuoteRequest (35=R), now names its batch in `RFQBatchId<21040>`, the same
value as `rfq_batch_id` on the WebSocket `rfq_created` message. The
QuoteRequestReject (35=AG) sent when the child closes carries the same tag.
RFQs outside a batch are unchanged. See
[RFQ batch children](https://docs.kalshi.com/getting_started/rfqs.md#rfq-batch-children). If your FIX
engine validates custom tags, load the updated
[FIX dictionary](https://assets.kalshi.com/fix/kalshi-fix-dictionary.xml).

**December 3, 2026**

On the main Predictions WebSocket, offer `kalshi.predictions.sbe.v1` and check the negotiated
subprotocol to receive binary data for order books, trades, tickers, fills, orders, positions, order groups, RFQs, CF Benchmarks and Pyth.
The dedicated fill and order endpoint supports binary `fill` and `user_orders` updates. The external-feed endpoint supports binary CF Benchmarks and Pyth ticks.
On the Margin WebSocket, offer `kalshi.margin.sbe.v1` for books, trades, tickers, fills, orders and order groups. Download the [Margin schema and decoding guide](https://docs.kalshi.com/margin-ws/websockets/binary-data.md).
Send commands and read control responses as JSON text. JSON is the default for connections that omit
the offer. See the [Predictions schema and client example](https://docs.kalshi.com/websockets/binary-data.md).

**December 4, 2026**

Combo markets and RFQs on combos now include `allowed_leg_misses`: the number of selected legs that may
lose while the combo still pays Yes. `0` is a standard combo, in which every selected leg must win. The
value is a property of the combo's collection and never changes.

The field is present on every market and RFQ with `mve_collection_ticker` set, and omitted otherwise. It
is returned by `GET /markets`, `GET /markets/{ticker}`, `GET /events`, `GET /events/{event_ticker}`,
`GET /events/multivariate`, `GET /historical/markets`, `GET /historical/markets/{ticker}`,
`GET /communications/rfqs`, `GET /communications/rfqs/{rfq_id}` and the RFQ batch endpoints.

RFQ notifications carry it too: `allowed_leg_misses` on the WebSocket `rfq_created` and `rfq_batch_created`
messages (`allowedLegMisses` in binary templates 16 and 21), and `AllowedLegMisses<21048>` on the FIX
QuoteRequest and RFQ batch request sent to market makers.

All existing combos return `0`. Price a combo from this value, not from its collection or series ticker.
A combo whose collection no longer exists has no known rule: the field is omitted and quotes on it are
refused, so do not treat a combo without the field as standard.

A quote on a combo whose `allowed_leg_misses` is above `0` must state the same value. On REST, pass
`allowed_leg_misses` on `POST /communications/quotes` and on the RFQ batch quote request; on FIX, pass
`AllowedLegMisses<21048>` on Quote and BatchQuote. A quote that omits it is rejected with
`allowed_leg_misses_required` (FIX `Text<58>` `ALLOWED_LEG_MISSES_REQUIRED`), and one that states another
value with `allowed_leg_misses_mismatch` (`ALLOWED_LEG_MISSES_MISMATCH`). Quotes on standard combos and
single markets are unchanged and need no field.

**December 3, 2026**

The margin market list and single-market endpoints include `expiration_ts` for markets with a scheduled expiration.

**December 3, 2026**

When `POST /communications/quotes` returns `409 quote_timed_out` for a
temporary restriction, `X-Retry-After` specifies the remaining quote timeout duration in seconds.
For the same temporary restriction, FIX quote status reports specify the duration in `RetryAfter<21047>`.

**December 3, 2026**

`GET /multivariate_event_collections` and `GET /multivariate_event_collections/{collection_ticker}`
always return `false` for the deprecated `is_ordered` field. You can submit combo legs in any order.

**December 3, 2026**

* `POST /communications/quotes` returns `400` `invalid_parameters` when
  `yes_bid` or `no_bid` doesn't parse or is \$1 or more, or when both are
  zero, with the reason in `details`.
  Previously `code` was built from the reason and changed with the value
  sent (for example `invalid_yes_bid:_invalid_dollar_precision:_-1`).
* An invalid `cursor` on `GET /events`, `GET /portfolio/positions`,
  `GET /communications/rfqs`, `GET /communications/quotes`,
  `GET /communications/rfq_batches`, `GET /milestones` and
  `GET /multivariate_event_collections` still returns `400` `bad_request`,
  and now has `details: "invalid cursor"`.
* These `400` `bad_request` responses also carry the reason in `details`:
  * `GET /events`: an unknown `status`, or a `limit` outside 0 to 200.
  * `GET /events/{event_ticker}`: `exclude_markets` and
    `with_nested_markets` both set.
  * `GET /portfolio/positions`: an unknown `count_filter`,
    `settlement_status` or `sort_by`.

Other rejections on these endpoints are as before.

HTTP statuses are unchanged.

**December 3, 2026**

KalshiRFQ sessions can now split RFQ notifications between them. Log each
session on with the same `ShardFactor<21037>`, from 1 to 100, and its own
`ShardKey<21038>`, and it receives only the RFQs on its shard, split by market
ticker the way `shard_factor` and `shard_key` split the WebSocket
`communications` channel. Messages about your own quotes still go to the
session that sent the quote. See [Sharding](https://docs.kalshi.com/fix/rfq-messages.md#sharding).

**December 3, 2026**

`GET /portfolio/intra_exchange_instance_transfers` and
`GET /portfolio/intra_exchange_instance_transfers/{transfer_id}` can return
`status: failed`. A failed transfer was refused after it was requested: its
amount returns to the source balance and never reaches the destination.

**December 3, 2026**

`GET /margin/markets/{ticker}` and `GET /margin/markets` return
`taker_long_volume_24h` and `taker_short_volume_24h` when market stats are available.
These fixed-point contract counts cover trades over the last 24 hours where the taker
was the buyer or seller, respectively.

**November 27, 2026**

On **Friday, November 27, 2026 at 10:00 a.m. ET**, decimal order entry rolls out to the
original 58 equities markets. The 36 equities markets launched on November 18 will support
decimal order entry on December 10.
The rollout for metals, energy, and index perps moves from December 17 to December 10.
Crypto perps are scheduled for December 17.
See the [Perps Decimal Order Entry rollout timeline](https://docs.kalshi.com/margin/decimal-order-entry.md#rollout-timeline) for tickers and dates.

**TBD**

The `schedule` object on `GET /margin/markets` and
`GET /margin/markets/{ticker}` adds `is_pre_open`, `next_pre_open_ts` and
`pre_open`. A market that is halted, outside its trading session, or not
yet open can be in a pre-open session, in which orders can rest but nothing
executes; its `schedule` is then non-null even if it trades 24/7. `pre_open` describes the
session the market is in, otherwise the earliest session that applies to it and has not ended, which
may already be running while the market trades: `start_ts`, `end_ts`, the session's band width
around the reference price `reference_width_bps` and around the top of book `top_of_book_width_bps`. See [Trading sessions](https://docs.kalshi.com/margin.md#trading-sessions) and
[Price Banding](https://docs.kalshi.com/margin/price-banding.md). Pre-open sessions are not live
yet, so `is_pre_open` is false and `next_pre_open_ts` and `pre_open` are
null until they are.

**TBD**

`GET /margin/trades` adds `is_auction_trade`, true for a trade from a market's opening auction. On
`GET /margin/fills` every fill from an auction has `is_taker` true.

**TBD**

The margin WebSocket adds the `auction` channel. While a market is in a
pre-open session that accepts crossing orders, the channel sends an
`indicative_opening_price` message each time the price or quantity at which
the resting orders would trade changes. The message carries
`indicative_opening_price` and `count`. When the orders do not cross it
carries `count` "0.00" and no price. When an opening auction trades, the
channel sends one `auction` message with the `price` every filled order
traded at and the total `count`.
Auction trades are not sent on `trade`. There is no snapshot on subscribe.
On `fill`, an order filled in the auction gets one message for each order it
traded against, with `is_taker` true on both sides.

**TBD**

Messages on the margin `market_lifecycle_v2` channel add `is_pre_open` and
`pre_open`, which carries the session's `start_ts_ms` and `end_ts_ms` while
`is_pre_open` is true. When a market outside its trading hours enters a
pre-open session the channel sends `deactivated` with `is_pre_open` true,
and `activated` at the open or at the session's end, whichever is later,
if the market can trade then.
When a session starts at the close, the close
and the session can arrive as one `deactivated` message with `is_pre_open`
true. A halted market can also be in a pre-open session: the channel sends
`deactivated` with `is_pre_open` true. A resume or a reopening inside a
session is refused. A halt inside a session ends it. A session keeps the
market deactivated until the session ends, also when its trading hours
open before then. When a session ends
while the market stays deactivated, the channel sends `deactivated` with
`is_pre_open` false. A market waiting for its first open is deactivated:
the channel sends nothing when it is created and `activated` at its first
open or at the end of a session it is in then, whichever is later, if the
market can trade then. In a
pre-open session before then the channel sends `deactivated`
with `is_pre_open` true. After its close time a market is deactivated and
`is_pre_open` is false. At the close, the channel sends a message if
either flag changes. Moving the close later sends `activated` only if the
market can trade again.
Pre-open sessions are not live yet, so `is_pre_open` is false until they
are. See [Trading sessions](https://docs.kalshi.com/margin.md#trading-sessions).

**TBD**

When a stock is listed after you submitted your stocks application, you
confirm that your disclosures still stand before trading it. Until you do,
`POST /margin/orders` and `POST /margin/orders/{order_id}/amend` on that
stock's markets are rejected with `409` and code
`stock_perps_confirmation_required`. Confirm in the Kalshi app; the next
order goes through. Orders sent with `reduce_only` are not affected, so an
existing position can always be closed, and stocks you could already trade
stay tradable. `403 stock_perps_insider_blocked` is unchanged and takes
precedence. This is not live yet. See
[Order rejections](https://docs.kalshi.com/margin.md#order-rejections).

**November 26, 2026**

`GET /portfolio/positions` now accepts `sort_by=event_ticker` to paginate
events in ascending ticker order.

**November 26, 2026**

`GET /margin/corporate_action_payment_history` returns the cash your account received or paid
for cash dividends, special dividends and cash spin-offs over an inclusive UTC date range,
optionally filtered by `ticker` and `subaccount`. Each entry has the `corporate_action_id`
(the `id` of the notice in `GET /margin/corporate_actions`), `type`, `market_ticker`,
`payment_time`, `payment_amount` (positive when received) and `quantity`, the signed position
the payment was computed on. Stock split adjustments are not listed. Subaccount-restricted API
keys read their locked subaccount's payments, on the same terms as `GET /margin/funding_history`.
See [Corporate Actions](https://docs.kalshi.com/margin/corporate-actions.md).

**November 26, 2026**

On-request concert markets (series starting with `KXRFQCONCERT`) now resolve on what the show's
JamBase listing first shows within the market's period, from its creation to the show's
scheduled start, instead of on the listing's status at one reading after the show's date. A
cancellation or postponement first shown in that time counts even if the show is later
reinstated, and a show that is postponed and then canceled resolves all three covers to Yes;
one first shown after the scheduled start doesn't count. The `postponed` cover now pays on a
postponement or a move to a later date, not on any other date. `close_time` is now one minute
before the show's scheduled start (it was the scheduled start); a change the listing first
shows in that last minute still counts. `rules_primary` and `rules_secondary` of new markets
say so. `latest_expiration_time` is now 10:00 AM ET one week after the final day of the market's
period at the venue, the day of the last moment before the show's scheduled start (it was seven
days after `expected_expiration_time`). Endpoints, fields and
`expected_expiration_time` are unchanged. See
[On-Request Concert Markets](https://docs.kalshi.com/getting_started/concert_rfqs.md). These markets are not live yet.

**November 26, 2026**

The on-request market endpoints now limit how many new markets one account may
create in a rolling 24 hours, beside the existing limit across all users:
`POST /weather_point_markets`, `POST /concert_cancellation_markets` and
`POST /flight_disruption_markets`. Past your account's limit, a request that would
create a market returns `429` with the endpoint's existing code
(`weather_point_market_limit_exceeded`, `concert_cancellation_market_limit_exceeded`
or `flight_disruption_market_limit_exceeded`), and `details` says it is your
account's limit. A request that returns an existing market (`created: false`) never
counts toward it and is still answered at the limit, so you can keep requesting RFQs
on markets that exist. No codes are added or changed. See
[On-Request Weather Markets](https://docs.kalshi.com/getting_started/weather_rfqs.md).

**November 26, 2026**

`POST /concert_cancellation_markets` now holds a market that already exists to the same
7 days as a new one. Once the market's `close_time` or the show's start as now listed,
whichever is earlier, is 7 days away or less, the request returns `409` with code
`concert_cancellation_market_unavailable` and the reason in `details`, where it used to
return the market until it closed. The market itself is unchanged: it stays open until its
`close_time`, positions in it are unaffected, `GET /markets/{ticker}` still returns it, and
it settles as before. A new market is held to the same 7 days: its show must start more
than 7 days from now, where 24 hours used to be enough. See [On-Request Concert Markets](https://docs.kalshi.com/getting_started/concert_rfqs.md). These
markets are not live yet.

**November 26, 2026**

`GET /historical/fills` accepts up to 100 comma-separated market tickers in the
`ticker` query parameter. A single ticker still works.

**November 26, 2026**

An RFQ on a market created on request (a ticker starting `KXRFQ`, such as a weather point
market), or on a combo whose legs are all such markets, obscures its creator's public
communications ID whether or not `obscure_creator_id` is set. So does an RFQ batch whose
combos are all made of such markets. Other users receive
the shared placeholder in RFQ responses, broadcasts and quotes until a successful execution,
exactly as with `obscure_creator_id: true`; the creator always sees their own ID. RFQs on
other markets are unchanged.

**November 26, 2026**

Create Order, Amend Order and Batch Create Orders now check `side` with the other required
fields. A request that omits `side` returns `400` with code `missing_parameters`, and a `side`
other than `bid` or `ask` returns `400` with code `invalid_parameters`. On Predictions both cases
returned `invalid_order`. On Margin the order was sent as an ask.

**November 26, 2026**

Margin exit-trigger writes reject a `take_profit_price` or `stop_loss_price` the current mark
has already passed by more than 2% with `400` and error code `take_profit_already_breached` or
`stop_loss_already_breached`. These were `400` responses whose `code` was not a stable
identifier.

**November 26, 2026**

A new weather point market is now described in the time zone of its
location, which Kalshi determines from the coordinates. The `timezone` in
`POST /weather_point_markets` still decides which span of time your `date`
and hours mean, and the request body, the response and tickers are
unchanged. What changes, for markets created from now on:

* `title` and `rules_primary`, as returned by `GET /markets` and
  `GET /events`, give the window in the location's zone, whatever zone
  created the market. A request for 11pm to 3am in `America/New_York` at a
  point in Portland, Oregon used to produce a market reading in Eastern
  time, "from 11pm EST Thu, Nov 19 to 3am EST Fri, Nov 20, 2026"; it now
  reads "on Thu, Nov 19, 2026, 8pm–12am PST", and its rules "from 8pm to
  12am PST (America/Los\_Angeles) starting Thu, Nov 19, 2026". A market
  requested in its location's own zone reads as before.
* Where `GET /weather_point_markets/availability` returns
  `max_window_days: 1`, a new market is refused with 409
  `weather_point_market_unavailable` when its window crosses midnight at
  the location, and accepted when it doesn't, even if your request sets
  `end_date`. It no longer depends on the dates of the first request for
  the event, which replaces what the entry below says.
* A window that crosses midnight at the location and is longer than 24
  hours there returns 400 `invalid_parameters`, even when your request
  names it within one date of another zone.
* A location whose time zone can't be determined returns 409
  `weather_point_market_unavailable`.

Events that already exist keep their description, and a new threshold on
one of them reads like the rest of that event. See
[On-Request Weather Markets](https://docs.kalshi.com/getting_started/weather_rfqs.md#the-markets-own-time-zone).

**November 26, 2026**

KalshiRFQ sessions can now choose listener mode with
`ListenerSession<20126>=Y`. The session keeps quoting and also receives your
account's execution reports, including the fills of your accepted quotes.
See [Listener Sessions](https://docs.kalshi.com/fix/listener-sessions.md).

**November 26, 2026**

A weather point market's window can now run from one local day into the
next, for example 11pm to 3am:

* `POST /weather_point_markets` takes an optional `end_date`. Left out, or
  equal to `date`, the request means what it did before. Set to the day
  after `date`, the window runs from `start_hour` on `date` to `end_hour`
  on `end_date`. Such a window is at most 24 hours long, so `end_hour` must
  not be after `start_hour`; a longer window, or any other `end_date`,
  returns 400 `invalid_parameters`.
* `end_hour` no longer has to be after `start_hour` when `end_date` is the
  day after `date`. For a window on one day it still must be.
* `GET /weather_point_markets/availability` returns `max_window_days` (2
  where a window may cross midnight, otherwise 1) and `max_window_hours`
  (the longest such window, 24). Where `max_window_days` is 1, a new
  market whose window is stored across two local dates returns 409
  `weather_point_market_unavailable`. A market stores the dates of the
  first request for its variable, point and window, normally your own. When
  that event already exists, its dates decide: a one-date request from
  another time zone for an event stored across midnight returns the 409,
  and a request with `end_date` for an event stored on one date succeeds.
  Markets that already exist are returned either way.

Tickers keep their shape: the window is still its UTC start and its length
in hours, so 11pm November 23 to 3am November 24 in New York is
`…-26NOV2404Z-4H-…`. Existing markets and requests without `end_date` are
unchanged. See [On-Request Weather Markets](https://docs.kalshi.com/getting_started/weather_rfqs.md).

**November 19, 2026**

`POST /weather_point_markets` no longer snaps the location to the center of
the NOAA MRMS grid cell containing it. The market's location is now the
requested `latitude` and `longitude` rounded to three decimal places (about
100 m), and the response's `latitude` and `longitude` return that point.

* Requests share a market only when their coordinates agree to three
  decimal places. Two points in the same grid cell used to resolve to one
  market and now resolve to two.
* A rounded location that lies exactly on the boundary between two grid
  cells is moved 0.001° north or east, into one of them.
* Tickers keep their format. The location segment (`40785N73965W`) is the
  market's point, which is no longer always a cell center.
* Markets created before this change keep their location and stay
  reachable by requesting those coordinates.

**November 19, 2026**

`subaccount_type` on margin balance, position and risk rows gains the value
`swaps`: a cross-margined wallet for trading event contracts on the margin
exchange. Its `subaccount` is the wallet's swaps code, 1 through 63, which
is separate from the primary account and numbered subaccounts. Swaps
wallets are created by Kalshi. Clients that switch exhaustively on
`subaccount_type` should accept the new value.

**November 19, 2026**

An `orderbook_snapshot` for a market with no recorded change, such as a new
market that hasn't had an order yet, can have an empty `market_id`, and its
`clock` is 0. Markets created before the WebSocket server you're connected
to started already worked this way. Markets created after it started used
to get their UUID and creation clock instead.

Identify these markets by `market_ticker`. The first `orderbook_delta` for
the market carries its `market_id`.

**November 19, 2026**

A request whose path or query string contains a NUL byte (`%00`) or bytes
that are not valid UTF-8, for example `GET /markets?tickers=KX%00TEST` or
`GET /historical/trades?ticker=%ff%fe`, now returns 400
`invalid_parameters`. It previously returned 500 `internal_server_error`
on endpoints that looked the value up.

A `cursor` carrying such text is now handled the way each endpoint already
handles a cursor it cannot decode, instead of returning 500. Most endpoints
return 400. A few, including `GET /markets`, ignore a cursor they cannot
decode and return the first page.

No valid request is affected, and cursors returned by the API are
unchanged.

**November 19, 2026**

Four endpoints for on-request concert markets (series starting with
`KXRFQCONCERT`), which pay when a show is postponed, canceled or either:

* `POST /concert_cancellation_markets` returns the market for a show, its
  scheduled date and a cover (`postponed`, `cancelled` or `either`),
  creating it if it doesn't exist yet. `created` says whether it is new.
  Send an RFQ for the returned `market_ticker` with
  `POST /communications/rfqs` to trade it. A valid request that can't be
  offered (for example a show that has moved to another date) returns 409
  `concert_cancellation_market_unavailable`, and reaching the creation
  limit returns 429 `concert_cancellation_market_limit_exceeded`, which is
  not request-rate limiting.
* `GET /concert_cancellation_markets/availability` returns the covers that
  can be created and the metros whose concerts are listed. It needs no
  authentication.
* `GET /concert_cancellation_markets/concerts` lists a metro's upcoming
  concerts, and `GET /concert_cancellation_markets/concerts/search` finds
  them by name. Both return the show id and date the create request takes.

See [On-Request Concert Markets](https://docs.kalshi.com/getting_started/concert_rfqs.md). These
markets are not live yet.

**November 19, 2026**

REST responses now describe the rate limit bucket each request was charged
to: `X-RateLimit-Limit` (its capacity in tokens), `X-RateLimit-Remaining`,
`X-RateLimit-Reset` (seconds until it is full) and `X-RateLimit-Cost`.
429 responses carry them too, but not `Retry-After`. Publicly cacheable
responses, which include most market data, carry none of them. See
[Rate limit headers](https://docs.kalshi.com/getting_started/rate_limits.md#rate-limit-headers).

**November 19, 2026**

`expected_expiration_time` on market objects, including markets nested in
events, is now capped at the market's `latest_expiration_time`. Some
markets in events with several date strikes reported the last strike's
date, which could fall after their own latest expiration. Markets whose
expected expiration was already at or before the latest expiration are
unchanged.

**November 19, 2026**

The deprecated `expiration_time` field is removed from market objects,
including markets nested in events. Read `latest_expiration_time` instead:
it has always carried the same value. Order `expiration_time` is unrelated
and unchanged.

**November 19, 2026**

During the overnight session (8 PM to 4 AM ET), every equities perps order must be priced within 20% of the market's 4 PM ET settlement price from the day the session opened. Orders outside the band are rejected with `invalid price`. When the band takes effect or moves, resting orders outside it are canceled: margin [user\_orders](https://docs.kalshi.com/websockets/user-orders.md) and orderbook delta messages report `last_update_reason: "SettlementBoundsCancel"`, and FIX ExecutionReports (35=8) carry a Text (58) of `SETTLEMENT_BOUNDS_CANCEL`. See [Price Banding](https://docs.kalshi.com/margin/price-banding.md).

**November 19, 2026**

* `GET /incentive_schedules` lists the recurring incentive schedules that
  have not ended: what each market of a series (or of one event) earns per
  window, how long a window is, and when the schedule ends. `all_markets`
  says whether the terms are promised to every market the schedule covers,
  including markets listed later, or only anticipated. It needs no
  authentication.
* `GET /incentive_programs` takes `series_ticker` and `event_ticker` filters,
  and each program now carries its `series_ticker` and `event_ticker`.

**November 12, 2026**

The lower-latency hosts for `fill` and `user_orders` updates are now:

* Production Predictions: `wss://user-ws.kalshi.com/trade-api/ws/v2`
* Production Margin: `wss://margin-user-ws.kalshi.com/trade-api/ws/v2/margin`
* Demo Predictions: `wss://user-ws.demo.kalshi.co/trade-api/ws/v2`
* Demo Margin: `wss://margin-user-ws.demo.kalshi.co/trade-api/ws/v2/margin`

The user hosts serve `fill` and `user_orders` today, and more per-user channels will be added over time. See [API Environments and Endpoints](https://docs.kalshi.com/getting_started/api_environments.md#fill-and-order-updates).

The `warp-ws` and `margin-warp-ws` hosts are deprecated. They keep working and serve the same channels for now. Move to the user hosts above.

**November 12, 2026**

API keys restricted to a single subaccount can now call
`GET /margin/funding_history` and `GET /margin/balance`, scoped to their
locked subaccount. For these keys, balance omits the account-wide
`settled_funds` total, so `settled_funds` is now optional in the response
schema. See [Subaccounts](https://docs.kalshi.com/getting_started/subaccounts.md).

**November 12, 2026**

KalshiMD snapshots (35=W) and incremental updates (35=X) now carry
`MDExecID<21046>`, in the same format as `ExecID<17>`. See
[MDExecID](https://docs.kalshi.com/fix/market-data.md#mdexecid). If your FIX engine validates custom
tags, load the updated
[FIX dictionary](https://assets.kalshi.com/fix/kalshi-fix-dictionary.xml).

**November 12, 2026**

[Security Status](https://docs.kalshi.com/fix/market-data.md#security-status) subscribe and unsubscribe requests (`35=e`) will cost **1 token** from the shared Read bucket per request, reduced from **10 tokens**.

**November 12, 2026**

`GET /markets/{ticker}` and `GET /events/{event_ticker}` now send a `Cache-Control: public, max-age=5` header, so a response may be served from a shared cache for up to 5 seconds. `GET /markets` already sends this header. Response bodies are unchanged. For real-time prices, subscribe to the WebSocket `ticker` channel.

**November 12, 2026**

Two endpoints for on-request weather markets (series starting with `KXRFQ`,
such as `KXRFQRAINHOURS`):

* `POST /weather_point_markets` returns the market for a location, time
  window and threshold, creating it if it doesn't exist yet. `created` says
  whether it is new. Send an RFQ for the returned `market_ticker` with
  `POST /communications/rfqs` to trade it. A valid request that can't be
  offered (for example a location over open water) returns 409
  `weather_point_market_unavailable`, and reaching a creation limit returns
  429 `weather_point_market_limit_exceeded`, which is not request-rate
  limiting.
* `GET /weather_point_markets/availability` returns the variables that can
  be created and the regions each is offered in. It needs no authentication.

**November 12, 2026**

Clarified how `GET /portfolio/balance` and `GET /portfolio/subaccounts/balances` list exchange indexes and aggregate subaccount balances. Documentation only; API behavior is unchanged.

**November 12, 2026**

`POST /communications/rfqs` returns specific error codes for two refusals that previously used generic ones. HTTP statuses are unchanged.

| Refusal | Before | After |
| - | - | - |
| You already have 100 open RFQs | `429` `too_many_requests` | `429` `open_rfq_limit_exceeded` |
| The RFQ's market is not open | `400` `invalid_parameters` | `400` `rfq_market_not_open` |

`open_rfq_limit_exceeded` is not request-rate limiting: retrying does not help until some of your RFQs close or expire. If you branch on `too_many_requests` or `invalid_parameters` for these cases, handle the new codes as well.

On FIX, the `QuoteRequestReject` (AG) `Text<58>` for the same two refusals changes to `OPEN_RFQ_LIMIT_EXCEEDED` and `RFQ_MARKET_NOT_OPEN`. `QuoteRequestRejectReason<658>` stays `99` (Other).

**November 12, 2026**

When an order is rejected because the account has never been funded on the market's exchange index, the `insufficient_shard_balance` error's `details` now explain that API orders are not funded automatically. They also name the fix: fund the exchange index with [Intra Account Transfer](https://docs.kalshi.com/api-reference/portfolio/intra-account-transfer.md). To trade from a subaccount, fund the exchange index first, then use [Transfer Between Subaccounts](https://docs.kalshi.com/api-reference/portfolio/transfer-between-subaccounts.md) with `exchange_index`. The error `code` and HTTP status are unchanged. See [Exchange Sharding](https://docs.kalshi.com/getting_started/exchange_sharding.md#balance-management).

**November 12, 2026**

`GET /api_keys` now includes `key_type` (`rsa` or `ed25519`) on each supported key, including keys created before this change. The field is omitted when the algorithm is unknown.

**November 12, 2026**

The new `ebattle_scores` channel provides live eSoccer/eFootball and eBasketball scores. Subscribe to the channel, then use `subscribe_matches` with milestone IDs or `["all"]`. Public access is available to authenticated API users for a limited period. When the feed returns to restricted access, subscriptions without individual approval end. Other feeds retain their own access policies.

**November 12, 2026**

Registered MCP clients can read margin balances, positions, orders, fills and risk (`GET /margin/balance`, `/margin/positions`, `/margin/orders`, `/margin/fills`, `/margin/risk`) using explicitly granted `read::mcp_portfolio` OAuth access. `GET /margin/risk` includes leverage and estimated liquidation prices. Existing grants of this scope include this access. These grants do not allow order execution or funding changes. `GET /margin/markets`, `/margin/markets/{ticker}` and `/margin/markets/{ticker}/orderbook` accept a resource-bound MCP grant for per-user rate accounting; their anonymous payloads remain unchanged.

**November 12, 2026**

Registered MCP clients can read settlements (`GET /portfolio/settlements`) using explicitly granted `read::mcp_portfolio` OAuth access. Existing grants of this scope include this access. Archived settlements remain outside this endpoint.

**November 12, 2026**

The margin `market_lifecycle_v2` channel now also sends `deactivated` when a
market's trading hours end and `activated` when they begin. `is_deactivated`
is true while the market is halted or outside its trading hours.

**November 11, 2026**

Margin market responses now include `minimum_quantity`, the minimum order quantity in contracts.

**November 5, 2026**

Markets created on demand for a request for quote, in series starting with
`KXRFQ` (such as `KXRFQRAINHOURS` on-request weather markets), are left out
of subscriptions that don't name markets. `trade` and `ticker` still deliver
them to subscriptions that list the market in `market_tickers` (or
`market_ids` for `ticker`). `market_lifecycle_v2` takes no market list, so it
leaves them out entirely.

**November 5, 2026**

Markets that users create on demand for RFQs (series starting with `KXRFQ`,
such as `KXRFQRAINHOURS` on-request weather markets) are left out of
unscoped listings:

* `GET /markets` and `GET /historical/markets` skip them unless the request
  sets `series_ticker`, `event_ticker` or `tickers` to one of them.
  `mve_filter=exclude` also skips them.
* `GET /markets/trades` and `GET /historical/trades` skip their trades
  unless the request sets `ticker`.

Fetching one of these markets, events or series by ticker is unchanged.

**TBD**

Kalshi-cleared users need an approved stocks application to trade Equities
markets. Without one, an order or amend on an Equities market is rejected
with `stock_perps_application_required`, unless the order is reduce-only.
Reduce-only orders still go through, so existing positions can be closed.
Self-clearing accounts are not affected.

**November 5, 2026**

The Perps price band changes sides. It no longer limits how far an order
may rest from its own side of the book. Instead it limits how far an order
may cross the other side:

* A bid is rejected above the higher of twice the best ask or the best ask
  plus 1,000 ticks.
* An ask is rejected below the lower of half the best bid or the best bid
  minus 1,000 ticks.

When the other side of the book is empty, there is no limit. Rejected orders
and amends return `invalid price`, as before. Orders that sweep the book with
a far limit price, for example a bid at `1000.00` into a best ask of `10.00`,
now fail and should carry a limit within the band. See
[Price Banding](https://docs.kalshi.com/margin/price-banding.md).

**November 5, 2026**

Market positions from `GET /portfolio/positions`, `GET /historical/positions`
and `GET /fcm/positions` now include `netting_enabled`, showing whether
netting applies to the position's event. It is fixed at the subaccount's
first order in the event, so it can differ from the subaccount's current
netting setting.

**November 5, 2026**

`no_sub_title` on markets (REST) and in `market_lifecycle_v2` and
`multivariate_market_lifecycle` metadata (WebSocket) is deprecated. It has
equaled `yes_sub_title` on every market created since September 2024. Use
`yes_sub_title` instead. The field is still returned.

**November 5, 2026**

Perps Write budgets double for Basic through Expert and triple for Premier
through Prestige, as one budget across all Perps markets. See
[Perps budgets](https://docs.kalshi.com/getting_started/rate_limits.md#perps-budgets).

Perps order groups can now hold orders on any Perps market, and
`exchange_index` on Perps is deprecated.

**TBD**

Exit triggers canceled because their market was deactivated now return
`status_reason: market_deactivated`. Previously they returned no
`status_reason`.

**November 5, 2026**

Fractional quantities and sub-cent prices can produce dollar amounts with
up to 6 decimal places.

The Clearing Member API adds `_fp` dollar fields with 6 decimal places
alongside selected `_centicents` response fields. For example,
`balance_available_fp: "12.345600"` represents a balance in dollars.

Preserve all 6 decimal places in calculations and reconciliation.
Migrate to the Clearing Member `_fp` fields; their integer counterparts
will be deprecated soon.

**Affected Clearing Member endpoints:**

* `GET /klear-api/v1/margin/settlement_balance`
* `GET /klear-api/v1/margin/settlement_balance_history`
* `GET /klear-api/v1/margin/active_obligations`
* `GET /klear-api/v1/margin/obligation_history`
* `GET /klear-api/v1/margin/obligations/{obligation_id}/settlement_details`
* `GET /klear-api/v1/margin/obligations/{obligation_id}/funding_payments`
* `GET /klear-api/v1/margin/obligations/{obligation_id}/corporate_action_payments`
* `GET /klear-api/v1/margin/funding_payments`
* `GET /klear-api/v1/margin/settlement_estimate_by_asset_class`
* `GET /klear-api/v1/margin/funding_estimate_by_asset_class`

See
[Perps Decimal Order Entry](https://docs.kalshi.com/margin/decimal-order-entry.md#api-changes)
for details.

**November 5, 2026**

`orderbook_delta` subscriptions accept an optional `update_interval_ms` of `100` or `1000`. Each window produces one net held delta per changed price level; zero-net levels are skipped, and processing and transport can delay delivery. Updates to your own orders within any subaccount restriction and snapshots bypass the interval. Changes to other participants' orders, including liquidity your trades consume, remain held. Apply each snapshot as a replacement for that market's local book. Omit `update_interval_ms` or set it to `0` for real-time updates, the default. Other signed 64-bit integer literals return error code 29; values that fail integer decoding return code 1 for the whole command.

Each connection has one `orderbook_delta` subscription. A repeated `subscribe` adds markets to the same `sid` and must use the same interval (omission means `0`); a mismatch returns error code 11. It does not resynchronize existing markets. Use `update_subscription` with `add_markets` to extend the current subscription, or `unsubscribe` and then `subscribe` again to change its interval.

Apply deltas in the subscription's `seq` order. Predictions `clock` values identify each level's latest included change and can decrease; they cannot be used to combine independently conflated streams. Public levels can lag your own orders and temporarily appear locked or crossed. Recover sequence gaps with `get_snapshot` for all subscribed markets, or `unsubscribe`, wait for `unsubscribed`, then `subscribe` again. When switching connections, rebuild from the new connection's snapshot. See Orderbook Updates for [Predictions](https://docs.kalshi.com/websockets/orderbook-updates.md) and [Margin](https://docs.kalshi.com/margin-ws/websockets/orderbook-updates.md) for the full recovery contracts.

**November 5, 2026**

FIX sessions on API keys restricted to one subaccount can now send `OrderMassCancelRequest` (35=q). `530=6` cancels the orders placed over that key's FIX session, as it does for any key. `530=1` cancels only that subaccount's orders in the market. `AllocAccount<79>` is optional; if sent, it must be that subaccount, otherwise the request is rejected.

**November 5, 2026**

`market_closed` is now `market_inactive`, and orders on a halted market
return it too.

**October 29, 2026**

New WebSocket hosts deliver `fill` and `user_orders` updates with lower latency:

* Production Predictions: `wss://warp-ws.kalshi.com/trade-api/ws/v2`
* Production Margin: `wss://margin-warp-ws.kalshi.com/trade-api/ws/v2/margin`
* Demo Predictions: `wss://warp-ws.demo.kalshi.co/trade-api/ws/v2`
* Demo Margin: `wss://margin-warp-ws.demo.kalshi.co/trade-api/ws/v2/margin`

These hosts serve only the `fill` and `user_orders` channels. Subscribing to any other channel returns error code 8 (`Unknown channel name`), so keep your other subscriptions on your current host. API key authentication, the signed path, and message formats are unchanged. See [API Environments and Endpoints](https://docs.kalshi.com/getting_started/api_environments.md#fill-and-order-updates).

**October 29, 2026**

After final settlement, a margin market reports open interest of 0 and
`price` equal to the final settlement price. Settlement does not add
trading volume.

**October 29, 2026**

Added `GET /portfolio/credit_history`.

**October 29, 2026**

The Margin Web Sockets API now supports `market_lifecycle_v2` for market deactivation and activation.

**October 29, 2026**

Direct members can now use subaccount-restricted API keys to move funds within
that subaccount between exchange indices with `POST /portfolio/intra_exchange_instance_transfer`.

**TBD**

The `communications` WebSocket channel adds RFQ batch messages:
`rfq_batch_created` and `rfq_batch_deleted` for all subscribers (only your
own with `user_filter: "self"`), `rfq_batch_best_quotes` and
`rfq_batch_executed` for the batch's requester, and `batch_quote_created`,
`batch_quote_accepted` and `batch_quote_executed` for each maker.
`quote_executed` carries `rfq_batch_id` for a batch child's trade. If your
client doesn't handle these messages, ignore them; see
[Forward compatibility](https://docs.kalshi.com/websockets.md#forward-compatibility).

Each child RFQ of a batch is also announced and closed as an ordinary RFQ:
`rfq_created` and `rfq_deleted` carry `rfq_batch_id`, REST RFQs carry
`rfq_batch_id` and `GET /communications/rfqs` lists children, and FIX sends
them as QuoteRequests (`35=R`). Makers can quote a child like a single RFQ;
see [RFQ batch children](https://docs.kalshi.com/getting_started/rfqs.md#rfq-batch-children) for the
differences.

**October 29, 2026**

Margin market responses now carry `halt_sources`, listing why a market is
halted and empty when it is not. An inactive market that has never opened
carries `initial_setup`, while one halted for a corporate action carries
`corporate_action`, so a halted market can be told apart from one that never
launched.

**October 29, 2026**

[Get All Subaccount Balances](https://docs.kalshi.com/api-reference/portfolio/get-all-subaccount-balances.md)
now accepts subaccount-restricted API keys. The response includes only the
key's locked subaccount, with separate balances per exchange index.

**October 29, 2026**

Added optional `NoMDEntryTypes<267>` and `MDEntryType<269>` fields to [FIX market data requests](https://docs.kalshi.com/fix/market-data.md). Select bids (`0`), offers (`1`), or trades (`2`), in any combination. Omit these fields to receive all three.

**October 29, 2026**

`GET /portfolio/orders` now accepts up to 100 comma-separated tickers in
`event_ticker`, up from 10. A filter on events that have no markets now
returns no orders. Previously it returned every order.

**October 29, 2026**

The Predictions `orderbook_delta` WebSocket channel now includes `clock` on
`orderbook_snapshot` and `orderbook_delta` messages. Unlike `seq`, `clock` is
the same on every connection, so you can use it to match a market's updates
across redundant connections. See
[Orderbook Updates](https://docs.kalshi.com/websockets/orderbook-updates.md) for ordering details.

**October 22, 2026**

`GET /portfolio/intra_exchange_instance_transfers` and
`GET /portfolio/intra_exchange_instance_transfers/{transfer_id}` optionally return the
`client_transfer_id` sent with `POST /portfolio/intra_exchange_instance_transfer`.

**October 19, 2026**

Kalshi continues to support post-only RFQ quotes. However, if the maker's
post-only order would cross the book at execution, the resulting cancellation
now counts toward the same quoting penalties as failing to confirm an
accepted quote. Repeated failures can temporarily rate limit new quotes.

See [Post-only quotes](https://docs.kalshi.com/getting_started/rfqs.md#post-only-quotes).

**October 22, 2026**

A milestone's `details.status`, when present, is maintained by a periodic
background job. It lags the game's live state and may be stale or
inaccurate, for example remaining `live` after the game ends. For game
status, prefer live data, which is updated far more often:
`live_data.details.status` from `GET /live_data/milestone/{milestone_id}`, or
each entry's `details.status` from `GET /live_data/batch`. Scores are in the
sport-specific fields of that live data `details` object.
This is a documentation clarification of existing behavior.

**October 22, 2026**

Added support for cache-specific Redis authentication and verified TLS for WebSocket session and request limits.

**October 22, 2026**

On the `user_orders` channel, `user_order` messages now truncate
`created_time`, `last_update_time`, and `expiration_time` to milliseconds
without rounding. For example, `.123456Z` becomes `.123Z`. These fields
remain RFC3339 strings and agree with the existing `created_ts_ms`,
`last_updated_ts_ms`, and `expiration_ts_ms` fields.

**October 22, 2026**

Updated the [Predictions](https://docs.kalshi.com/openapi.yaml) and [Margin](https://docs.kalshi.com/perps_openapi.yaml) REST
OpenAPI specifications so that definitions used by both APIs match existing behavior:

* `GET /margin/exchange/status` documents `exchange_estimated_resume_time`, which it already returns. The schema also lists `intra_exchange_transfers_active` and `exchange_index_statuses`, which the Margin exchange status never includes.
* `POST /portfolio/margin/subaccounts/transfer` lists `exchange_index`, which Margin transfers ignore.
* In the Margin specification, `POST /portfolio/intra_exchange_instance_transfer` documents `source_subaccount` and `destination_subaccount` and requires the three API key headers together.
* The Predictions `subaccount` query parameters document `minimum: 0`.
  If you generate client types from these specifications, refresh your schemas.
  These schema corrections describe existing behavior.

**October 15, 2026**

`GET /trade-api/v2/portfolio/balance` is now metered in its own bucket
instead of the Read budget. Basic and Advanced tiers can call it once per
second; every higher tier can call it five times per second. The bucket
holds one second of budget, so there is no burst. Calls above the rate
return `429`. Balance calls no longer draw down the Read budget, and other
reads do not draw down the balance bucket. Balance only changes on fills,
settlements and transfers, so react to those (for example the user fills
websocket channel) rather than polling this endpoint.

**October 22, 2026**

Funding now averages the premium over clock-aligned bars of one second or
longer, depending on the market. On
`GET /trade-api/v2/margin/funding_rates/estimate`, `premium_index` is the
premium of the final bar evaluated and `premium_index_ts` is that bar's last
second. `funding_invalid_premium_handling` now applies per bar: a bar with no
orderbook sample or index price, or with a trading halt in any of its seconds,
counts as 0 under `dampen` and is left out under `exclude`.

**October 22, 2026**

`OrderMassCancelRequest` (35=q) accepts `530=1` (cancel orders for a security) with `Symbol<55>`. It cancels every resting order the account has in that market, YES and NO, however it was placed, and is billed like an order cancel (35=F). The `OrderMassCancelReport` (35=r) answers with `531=1` and echoes `55`; an unknown ticker is rejected with `532=1`. `530=6` is unchanged.

**October 15, 2026**

Registered MCP clients can read portfolio balances, positions, orders and fills using explicitly granted `read::mcp_portfolio` OAuth access. These grants do not allow order execution or funding changes. Already-public market, event and series reads accept a resource-bound MCP grant for per-user rate accounting; their anonymous payloads remain unchanged.

`GET /events/{event_ticker}` accepts `exclude_markets=true` for metadata-only reads. Retrieve bounded outcome pages with `GET /markets?event_ticker=...&limit=...&cursor=...`.

**October 22, 2026**

Every margin KalshiNR and KalshiRT session receives a `SecurityStatus (35=f)` when
the exchange applies a stock split, final settlement or ticker change, after that
market's earlier execution reports. Every event carries
`SecurityTradingEvent (1174)=9` and the notice ID from
`GET /trade-api/v2/margin/corporate_actions` in tag `20190`, with standard action
codes and final settlement prices in dollars. `Symbol (55)` is the market's
current ticker. KalshiRT retains these messages for retransmission. Cash corporate
actions are not sent, and KalshiMD sessions do not receive these messages. See
[Order Entry](https://docs.kalshi.com/fix-margin/order-entry.md).

**October 22, 2026**

The public margin `corporate_actions` channel sends a `corporate_actions_delta`
when the exchange applies a stock split, final settlement or ticker change, with no
initial snapshot. Each message carries the notice `id` from
`GET /trade-api/v2/margin/corporate_actions`, `type`, `ts_ms` and exactly one matching
terms object: `split`, `final_settlement` or `ticker_change`. Prices are dollar strings.
Cash corporate actions are not streamed. Positions are not streamed over WebSocket,
and an applied corporate action can change positions and balances without a fill:
re-fetch them from `GET /trade-api/v2/margin/positions` and
`GET /trade-api/v2/margin/balance` after each event.

**October 22, 2026**

`GET /trade-api/v2/margin/corporate_actions` returns scheduled notices and
notices updated in the last seven days, with optional `ticker` and `market_id` filters.
Notices are sorted by ex-date ascending (earliest first), with undated notices last.
Ties are ordered by `updated_ts` ascending, then `id` ascending.
Each notice carries a stable id, market identity, `type`, `updated_ts` and a
`scheduled`, `cancelled` or `applied` status. Scheduled and applied notices
include `execution_time` and exactly one matching terms object:
`cash` for dividends and spin-offs, `split`, `final_settlement` or `ticker_change`.
Amounts are dollar strings. Cancelled notices omit all terms and `execution_time`.

**October 15, 2026**

`GET /trade-api/v2/margin/markets/orderbooks` returns the current orderbooks
of several margin markets in a single request. Pass up to 100 tickers as a
comma-separated `tickers` query parameter; the response carries one entry per
requested ticker, in request order, each with the same `bids` and `asks`
levels as `GET /trade-api/v2/margin/markets/{ticker}/orderbook`. A ticker
that is not a margin market returns `404`.

**October 15, 2026**

`POST /trade-api/v2/multivariate_event_collections/{collection_ticker}` now
explains `invalid_parameters` rejections in the `message` field: too few or
too many selected markets (for example, "Select at least 2 markets to create
a combo."), a market whose event is not in the collection, a NO side on a
YES-only market, per-event selection limits, an inactive market, and a
collection that is closed or not yet open. When specific markets are at
fault, `details` lists their tickers as a comma-separated string.

The HTTP status (`400`) and `code` (`invalid_parameters`) are unchanged.

**October 15, 2026**

`GET /trade-api/v2/margin/markets` and
`GET /trade-api/v2/margin/markets/{ticker}` now include
`funding_invalid_premium_handling`, configured at creation. `dampen` counts a
second with no premium as 0 in the funding average; `exclude` leaves it out.

**October 15, 2026**

`GET /trade-api/v2/margin/markets` and
`GET /trade-api/v2/margin/markets/{ticker}` now include `funding_deadband`,
`funding_cap`, and `funding_limit_unit` configured at creation. These values
do not reflect later clearing configuration changes.

**October 15, 2026**

`POST /portfolio/intra_exchange_instance_transfer` accepts an optional UUID
`client_transfer_id` for primary accounts. Reuse it only for identical retries
to prevent duplicate transfers. Client IDs are not supported for transfers
involving numbered subaccounts.

**October 15, 2026**

`GET /trade-api/v2/margin/trades` now accepts an optional `ticker`.
Omit it to retrieve trades across all margin markets. Existing cursor
pagination, timestamp filters, and page limits still apply.

**October 15, 2026**

`GET /trade-api/v2/margin/markets` and
`GET /trade-api/v2/margin/markets/{ticker}` now include `bid_size_fp` and
`ask_size_fp`: total contracts resting at the best bid and ask prices,
respectively, as fixed-point count strings. An empty side returns `"0.00"`;
both fields are omitted when market stats are unavailable.

**October 15, 2026**

API keys restricted to a single subaccount can now place, amend, decrease,
cancel, and read perps orders, and read perps positions and fills. Omitting
`subaccount` uses the locked subaccount; naming any other subaccount returns
`403`. Perps balance and risk are not yet available to restricted keys.

**October 8, 2026**

FIX logon now accepts API keys with `read` and `write::trade`, not only
parent `write`.

**October 8, 2026**

`GET /multivariate_event_collections` and
`GET /multivariate_event_collections/{collection_ticker}` now return
`price_level_structure` and `price_ranges` on each collection.

**October 8, 2026**

All RFQ subscribers notified after an RFQ closure.

**October 8, 2026**

Since the exchange sharding rollout, orders placed through the Kalshi App
and Web automatically transfer capital between exchange shards as needed
to fund the order.

Market makers can disable this feature on the
[Exchange Indexes settings page](https://kalshi.com/account/exchange-indexes).

**October 8, 2026**

`GET /trade-api/v2/margin/markets` and `GET /trade-api/v2/margin/markets/{ticker}`
now return `market_version`. A market starts at version 1, and the version
increases when trading resumes after a corporate action, such as a stock split.
`POST /trade-api/v2/margin/orders` accepts an optional `market_version`. If
it is set and the market has moved to a different version, the order is
rejected with HTTP 409 and error code `market_version_mismatch`; when you
see this error, read the market again before resubmitting. If you omit it
or send 0, the order is placed without the check. A market read can
briefly return the previous version right after trading resumes.

**October 8, 2026**

FIX market data trade entries now include `TradeID (1003)`.

**October 8, 2026**

`GET /portfolio/fills` now accepts up to 100 comma-separated market tickers
in `ticker`, for example `?ticker=MARKET-A,MARKET-B`.

**October 1, 2026**

Margin exit-trigger writes reject a `stop_loss_price` at or past the position's liquidation
price (at or below it for a long, at or above it for a short) with `400` and error code
`stop_loss_past_liquidation`, because the position would be liquidated before the stop could
trigger. Existing triggers are unchanged.

**October 1, 2026**

`GET /portfolio/positions` now accepts `settlement_status=unsettled|settled|all`.
The default remains `unsettled`. Use `settled` for positions that have settled
but have not yet moved to `GET /historical/positions`; use `all` for both live
states. For complete position history, page through live positions first,
then `GET /historical/positions`, using the same `subaccount` and deduplicating
by ticker. See [Historical Data](https://docs.kalshi.com/getting_started/historical_data.md).

**October 1, 2026**

WebSocket messages now include `sending_ts_ms`. See the [WebSocket docs](https://docs.kalshi.com/websockets/websocket-connection.md) for more info.

**October 1, 2026**

Predictions and Margin REST amend requests accept `expiration_time`.
Omit it to preserve expiry, use `0` to clear it,
or supply a future Unix timestamp in seconds. Send the current price and total
quantity for an expiry-only amendment; queue priority is preserved.

FIX replace (`35=G`) requires GTD (`59=6`) with a future `ExpireTime` (`126`)
to set a custom expiry; Day (`59=0`) without `126` sets the end-of-day ET
deadline, and GTC (`59=1`) without `126` clears it. `126` alone and expired
deadlines, including the Unix epoch, are rejected. As a Kalshi-specific
convention, omitting both tags preserves expiry. Kalshi guarantees FIFO
preservation for expiry-only amendments. Price changes and size increases
retain their existing queue-priority rules. Replaced reports confirm the accepted
deadline with GTD and `126` (including normalized Day deadlines), or GTC without
`126` when expiry is cleared.

**October 1, 2026**

Creating or updating a bracket exit trigger now requires every supplied
`stop_loss_price` and `take_profit_price` to be strictly positive. Zero prices
return HTTP `400`. Omitted legs and cancellation behavior are unchanged;
use `DELETE` to cancel an exit trigger.

**October 1, 2026**

Markets now include `settlement_bounds_type`, which is `default` or `floor`.
Markets of type `floor` also include `settlement_floor_dollars`: the lowest
value the YES side can settle at.

**Affected endpoints:**

* `GET /markets` and `GET /markets/{ticker}`
* `GET /historical/markets` and `GET /historical/markets/{ticker}`
* `GET /events`, `GET /events/multivariate` and `GET /events/{event_ticker}` (nested markets)
* `POST /multivariate_event_collections/{collection_ticker}`

**October 1, 2026**

* ExecutionReports (35=8) for resting orders canceled because a market's settlement bounds changed now carry a Text (58) reason of `SETTLEMENT_BOUNDS_CANCEL`
* A raised settlement floor cancels every resting order priced at or below the new floor

**October 1, 2026**

[user\_orders](https://docs.kalshi.com/websockets/user-orders.md) messages report
`last_update_reason: "SettlementBoundsCancel"` when a resting order is
cancelled because a settlement bounds update put it out of bounds.

**October 1, 2026**

The web app's "Create New API Key" dialog now generates an Ed25519 key pair
by default; choose RSA for clients that support only RSA-PSS. Existing keys
are unchanged, and `POST /trade-api/v2/api_keys/generate` still defaults to
`rsa` when `key_type` is omitted. The official Python and TypeScript SDKs
sign with either key type from version 3.31.0. See
[API Keys](https://docs.kalshi.com/getting_started/api_keys.md).

**October 1, 2026**

`NewOrderSingle` (`35=D`) accepts `ExecInst` (`18`) `E` for reduce-only orders
with IOC, or IOC or FOK on Margin; it is not supported when accepting a quote.
A reduce-only order canceled because there was no position to reduce reports
`Text` (`58`) `REDUCE_ONLY`.

**October 1, 2026**

Set `obscure_creator_id: true` when creating an RFQ over REST, or
`ObscureCreatorId` (`21034`) to `Y` over FIX, to hide the requester's public
communications ID from other users.

Obscured creator fields display the shared placeholder
`e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`.

Creators still see their own normal ID. After successful quote execution, the
hashed RFQ creator identity will become visible. Subsequent REST RFQ responses
show the normal public communications ID to all viewers. See
[Creator identity and privacy](https://docs.kalshi.com/getting_started/rfqs.md#creator-identity-and-privacy)
for the field mapping and lifecycle.

Affected endpoints:

* REST: `POST /communications/rfqs`, `GET /communications/rfqs`, `GET /communications/rfqs/{rfq_id}`, `GET /communications/quotes`, and `GET /communications/quotes/{quote_id}`.
* WebSocket: `rfq_created`, `rfq_deleted`, `quote_created`, and `quote_accepted`.
* FIX: `ObscureCreatorId` (`21034`), `NoPartyIDs` (`453`), `PartyID` (`448`), and `AllocAccount` (`79`).

**October 1, 2026**

`GET /trade-api/v2/margin/funding_rates/premium_index` returns an informational
per-second premium index for a perp, for a window of up to one hour. Each
point is the signed fraction by which the impact-price book sat above or
below the underlying index at that second, before any time weighting.
A second with no measurable premium reports `0`.

The [`funding-rate estimate`](https://docs.kalshi.com/margin-rest/funding/get-funding-rate-estimate)
response also includes `premium_index` and `premium_index_ts` for the final
second evaluated by the estimate, captured from the same calculation inputs.
Both fields are omitted when that second has no available premium.

**The historical premium-index series is informational and may differ from
actual funding calculations. Current funding estimates remain provisional
until funding is finalized.**

**October 1, 2026**

Margin FIX Execution Reports with `ExecType=Trade` now include
`ClearingBusinessDate` (tag `715`) in `YYYYMMDD` form. Trades at or after
4:00 p.m. ET carry the next calendar day's date, including on weekends and
holidays. See [Order Entry](https://docs.kalshi.com/fix-margin/order-entry.md).

**October 1, 2026**

`user_orders` messages now include `last_update_reason`. Reduce-only orders with
no position to reduce report `ReduceOnlyCancel` (previously `Decrease` on Margin).

**October 1, 2026**

Subscribe to [communications](https://docs.kalshi.com/websockets/communications.md) with
`user_filter: "self"` to receive `rfq_created` and `rfq_deleted` only for
RFQs you created. Omit `user_filter` or set it to `""` to continue receiving
RFQs from all users. Quote notifications are unchanged.

**October 1, 2026**

Breaking Change: the deprecated `liquidity_dollars` field is removed from
market responses. The field was deprecated in February 2026 and has always
returned `"0.0000"` since then. For top-of-book size, use `yes_bid_size_fp`
and `yes_ask_size_fp` on the market object.

**Affected endpoints:**

* `GET /trade-api/v2/markets`
* `GET /trade-api/v2/markets/{ticker}`
* `GET /trade-api/v2/historical/markets`
* `GET /trade-api/v2/historical/markets/{ticker}`
* `GET /trade-api/v2/events`
* `GET /trade-api/v2/events/{event_ticker}`
* `GET /trade-api/v2/events/multivariate`
* `POST /trade-api/v2/multivariate_event_collections/{collection_ticker}`

**October 1, 2026**

FIX [RFQ and quote messages](https://docs.kalshi.com/fix/rfq-messages.md) now include the creation time in `TransactTime` (tag `60`), matching WebSocket `created_ts`.

**October 1, 2026**

The Margin `ticker` WebSocket channel now includes `reference_price` for
perps whose underlying index comes from Pyth, such as gold and silver.
Previously only CF Benchmarks-indexed crypto perps carried it on the
channel, while `GET /trade-api/v2/margin/markets` returned it for both. The
value is the underlying index scaled to one contract, and `ts_ms` is the
index source timestamp.

**September 24, 2026**

API keys may now be Ed25519 or RSA. Register an Ed25519 public key with
`POST /trade-api/v2/api_keys`, or pass `key_type: "ed25519"` to
`POST /trade-api/v2/api_keys/generate` to receive a PKCS#8 Ed25519 private
key; the generate response includes `key_type`. Ed25519 requests use the
same `KALSHI-ACCESS-*` headers and pre-sign text as RSA, with an Ed25519
signature in place of RSA-PSS, on REST, WebSocket and FIX (`RawData`).
`key_type` defaults to `rsa`; existing RSA keys are unchanged. In the web app,
register an Ed25519 key by pasting its public key; web-generated keys remain
RSA for now. See [API Keys](https://docs.kalshi.com/getting_started/api_keys.md).

**September 24, 2026**

Predictions read and write rate limits are increasing 20% for Premier,
Paragon, Prime, and Prestige.
See [Rate Limits and Tiers](https://docs.kalshi.com/getting_started/rate_limits.md#tiers-and-budgets)
for the latest values.

**September 24, 2026**

Public WebSocket connections support RFC 7692 `permessage-deflate`
compression when the client offers it during the opening handshake.
Clients can choose to remain uncompressed by omitting `permessage-deflate`
from the opening handshake. Message formats and the 64 MiB message limit are
unchanged.

Fragmented messages remain intact when Ping or Pong frames arrive between
fragments, whether compressed or uncompressed.

**September 24, 2026**

`POST /trade-api/v2/portfolio/target_balance_allocation` now accepts
`resting_margin_reservation: "none"` to reserve no collateral for resting orders
during automatic rebalancing.
Omitting the setting continues to default to `sum`.

**September 24, 2026**

`GET /trade-api/v2/historical/fills` and `GET /trade-api/v2/historical/orders`
now support subaccount-restricted API keys and the optional `subaccount`
query parameter. Restricted keys return only their assigned subaccount's
data and reject requests for a different subaccount. Unrestricted keys
continue to return all subaccounts when the parameter is omitted.

**September 24, 2026**

`orders_updated_ts` in `GET /trade-api/v2/historical/cutoff` now advances
independently of the other cutoffs and sits two weeks before the present.
Read it before querying orders.

**September 17, 2026**

`GET /trade-api/v2/margin/markets` and `GET /trade-api/v2/margin/markets/{ticker}`
include optional `product_metadata.important_info.markdown` for market notices.

**September 17, 2026**

Margin market GET responses now return the market's configured price increment in
`tick_size`, including after a tick-size update.

**September 17, 2026**

Updated the [Predictions](https://docs.kalshi.com/asyncapi.yaml) and [Margin](https://docs.kalshi.com/perps_asyncapi.yaml)
WebSocket AsyncAPI specifications to accurately describe existing nullable
fields, enum values, and response fields. The Predictions ticker schema also
permits signed integers for `dollar_volume` and `dollar_open_interest`.
If you generate client types or validate messages against these specifications,
refresh your schemas.
These schema corrections describe existing message formats.

**September 17, 2026**

`EventResendRequest` (`35=U1`) on `KalshiNR` and `KalshiDC` will require account
allowlisting for Predictions and Margin. Contact
[institutional@kalshi.com](mailto:institutional@kalshi.com) to request access.

**September 17, 2026**

`GET /trade-api/v2/historical/fills` and
`GET /trade-api/v2/historical/orders` now accept `min_ts`.

**September 17, 2026**

Reduced rate limit cost for QuoteConfirm when providing the RFQ ID.

**September 17, 2026**

`GET /trade-api/v2/portfolio/target_balance_allocation` now returns
`resting_margin_reservation` (`max` or `sum`), including when allocations are empty.
Clients can preserve the current resting-order collateral reservation policy when
updating target allocations or stopping automatic rebalancing.

**September 17, 2026**

Series objects now include `categories`, the list of discovery categories
for a series. The existing `category` field is the series' primary
category. The `category` filter on `GET /trade-api/v2/series` matches any
entry in `categories`, so a series returned for `category=Commodities` can
show a different primary `category`.

**Affected endpoints:**

* `GET /trade-api/v2/series`
* `GET /trade-api/v2/series/{series_ticker}`

**September 17, 2026**

As of the September 17th maintenance window, new combos will be created on the
`KXMVECROSSCATEGORY` series, and Football combos on the
`KXMVECROSSCATEGORY0` series.

**Notes**

* The exchange shard (1) is staying the same.
* No existing tickers are changed.

**September 17, 2026**

Fixed a race that could skip events arriving immediately after a `subscribed`
response, including on the `cfbenchmarks_value_5hz` channel. The acknowledgement
continues to precede subscription data.

**September 17, 2026**

RFQ and quote creation/cancellation, quote acceptance/confirmation, and
FIX New Order Single (`35=D`) carrying `QuoteID` now consume the shard 1
Write budget, shared with shard 1 order writes. Endpoint costs and Read
budgets are unchanged. No `exchange_index` or `ExDestination` is required.

**September 10, 2026**

Margin creates and amends now use per-shard Write budgets, shared across the API
and FIX and selected automatically from `ticker` or `Symbol` (tag 55).
If the ticker's shard cannot be resolved, the request uses the default margin
Write budget.

**September 10, 2026**

Breaking Change: the deprecated `available_on_brokers` field is removed
from event responses. The field stopped being populated in August 2026 and
has always returned `false` since then.

**Affected endpoints:**

* `GET /trade-api/v2/events`
* `GET /trade-api/v2/events/multivariate`
* `GET /trade-api/v2/events/{event_ticker}`

**September 10, 2026**

Target-cost RFQs can now opt out of fee-inclusive sizing. By default the
target cost caps principal *plus* Kalshi fees, so derived quote sizes
(`yes_contracts_fp` / `no_contracts_fp`, FIX `BidSize`/`OfferSize`) are
reduced to keep your total debit inside the cash amount. Setting
`target_cost_excludes_fees: true` on `CreateRFQ` (or
`TargetCostExcludesFees(21033)=Y` inside the `NoRelatedSym` group on a FIX
QuoteRequest with `CashOrderQty(152)`) sizes quotes as principal only —
contracts = target cost / price — with your taker fee charged on top of
the target cost. The flag is rejected without a target cost.

**September 10, 2026**

`GET /trade-api/v2/incentive_programs` now accepts
`type=margin_taker_volume`. These programs reward taker notional on Margin
markets and include the optional `max_reward_per_account` field.

**September 10, 2026**

`GetWeatherIndex` points now include an optional `receipt_basis` field.
It is absent on canonical points. It is `synoptic_latency` on points
written by the historical backfill that seeds a newly listed city's series
for the period before it went live: those minutes judged the receipt
deadline against `observation_time + Synoptic ingest latency` instead of
Kalshi's local receipt clock, and are not settlement-eligible.

**September 10, 2026**

`GetMarginMarkets` and `GetMarginMarket` responses now include an
`asset_class` field with the market's asset class grouping (for example
`Crypto` or `Metals`). The field is omitted for markets without an assigned
class. New asset classes may be added over time.

**September 10, 2026**

Starting at 12:00 PM ET on September 10, 2026, new commodities markets will
be created on shard 2 and new basketball markets will be created on shard 3.
See [Exchange Sharding](https://docs.kalshi.com/getting_started/exchange_sharding.md) for changes to
trading.

**September 10, 2026**

Market lifecycle messages now report the `center_deci_edge_centi_cent` price
level structure and its price ranges. That value previously serialized as an
empty string.

**September 10, 2026**

The AsyncAPI specs described some messages inaccurately. The corrections below
document behavior the service already has. No message contents change.

* `seq` is documented on the Predictions trade, market lifecycle, multivariate
  market lifecycle, event lifecycle, event fee update, and RFQ and quote
  messages, and on the Margin trade message. These channels have always been
  sequenced.
* `order_source` is documented on Margin fill and user order messages.
* `sid` and `seq` are documented on error messages scoped to a subscription.
* Error codes 6, 16, and 17 are retired. The service does not emit them and
  their numbers stay reserved. Error codes are now an explicit list on both
  exchanges; the Margin list includes codes 23, 24 and 28, which are
  reachable on channels outside the documented margin surface.
* The multivariate market lifecycle schema lists only the events and fields
  that channel sends.
* `market_id` and `market_ticker` are removed from the error schema. The
  service never sent either.

If you generate a client from the specs, regenerate it to pick up the
corrected schemas.

**September 3, 2026**

The new `cfbenchmarks_value_5hz` websocket channel streams CF Benchmarks
index values at up to 5 updates per second on indices the vendor publishes
at 200ms granularity (currently BRTI, ETHUSD\_RTI, SOLUSD\_RTI, XRPUSD\_RTI,
and DOGEUSD\_RTI). Messages carry the raw vendor frame plus parsed value
fields. The existing once-per-second
[`cfbenchmarks_value`](https://docs.kalshi.com/websockets/cfbenchmarks-value) channel and its
rolling averages are unchanged.

**September 3, 2026**

FIX market data sessions now support up to 100,000 active subscriptions. See
[Predictions FIX Market Data](https://docs.kalshi.com/fix/market-data.md) and [Margin FIX Market
Data](https://docs.kalshi.com/fix-margin/market-data.md).

**September 3, 2026**

Book entries on `MarketDataIncrementalRefresh<35=X>` now include
`ClOrdID<11>` and `AllocAccount<79>` when your order caused the level change.
These private annotations are omitted for other users' orders and sibling
accounts hidden by a restricted API key. See
[Predictions FIX Market Data](https://docs.kalshi.com/fix/market-data.md) and
[Margin FIX Market Data](https://docs.kalshi.com/fix-margin/market-data.md).

**September 3, 2026**

New authenticated endpoint `GET /trade-api/v2/margin/fee_tier_rates` returns
the fee schedule that applies to your margin-enabled account.

**September 3, 2026**

`GET /fcm/orders` now accepts the `client_order_ids` query parameter, a
comma-separated list of up to 100 client order IDs. At least one of
`subtrader_id` or `client_order_ids` is required; supplying both returns only
the orders matching both filters. A `client_order_ids` lookup searches only
orders created within the last 24 hours, and a `min_ts` earlier than that is
raised to 24 hours ago. Client order IDs are only unique within a subtrader
among live and recent orders, so a single ID can match orders across
subtraders or across time.

**September 3, 2026**

`GET /historical/positions` now accepts the `subaccount` query parameter to
retrieve archived positions for a numbered subaccount. If omitted, the
endpoint continues to return positions for the primary subaccount.

**September 3, 2026**

`POST /trade-api/v2/portfolio/events/orders/{order_id}/amend` and
`POST /trade-api/v2/margin/orders/{order_id}/amend` now return
`remaining_count` after any immediate fills caused by the amendment.
Previously, a crossing price-only amendment could report zero, while an
amendment that changed both price and quantity could report the pre-match
remainder. The amendment itself executed correctly; only the response field
was affected. `fill_count` continues to report fills caused by this amendment.

**September 3, 2026**

Cancel-all requests now consume the same number of write tokens as cancelling
one order on the corresponding exchange.

**September 3, 2026**

`POST /portfolio/target_balance_allocation` now accepts
`resting_margin_reservation`. `max` reserves the largest single market-side
commitment. `sum` is the default and reserves all resting-order margin.

**September 3, 2026**

Predictions FIX Execution Reports with `ExecType=Trade` now include
`ClearingBusinessDate` (tag `715`) in `YYYYMMDD` form, using the Eastern
calendar date of the report's `TransactTime`. See [Order Entry](https://docs.kalshi.com/fix/order-entry.md).

**August 31, 2026**

New endpoint `GET /live_data/weather/{city}/calibrations` returns the
published weather-index configuration timeline — the launch configuration
plus every weekly offset calibration and methodology update, ascending by
effective time. Each record carries the station weights, station offsets
(Celsius), the city reference, and the calibration window and per-station
disposition notes, so index values can be reproduced under the
configuration version that computed them. Weather index points already
report that version in `config_version`.

**August 29, 2026**

Trade API v2 structured target responses now include the target's public
image URL in `details.image_url`, removing the need to fetch the v1
`product_details.image_url` fallback separately.

**August 27, 2026**

Trade API v2 market responses can now return available Spanish or Portuguese
translations, including localized market rules, when requested with the
`Accept-Language` header. Regional variants such as `es-MX` and `pt-BR` are
supported. Requests without a supported language continue to receive English.

**August 27, 2026**

Trade entries on `MarketDataIncrementalRefresh<35=X>` now carry
`TrdType<828>`=`1` for block trades. The tag is absent on regular order book
trades.

**August 27, 2026**

The `user_orders` WebSocket channel now includes `exchange_index` on each
order update, identifying the exchange shard where the order resides.

**August 27, 2026**

New endpoints cancel all resting Predictions or margin orders across every
subaccount or one selected subaccount. Newly placed orders may also be
cancelled during the minute after the request.

**August 27, 2026**

The [CF Benchmarks REST Passthrough](https://docs.kalshi.com/cfbenchmarks/rest-passthrough.md) page
now documents retrieving historical index values through the existing
`GET /trade-api/v2/cfbenchmarks/*` endpoint, and the
[CF Benchmarks Value Feed](https://docs.kalshi.com/websockets/cfbenchmarks-value.md) websocket page
links to it. Some indices publish at intra-second granularity on the
history endpoint; refer to the official CF Benchmarks API documentation
for supported indices and granularities.

**August 27, 2026**

The `available_on_brokers` field on the individual and batch `GET` events
endpoints is deprecated. It is no longer populated and always returns
`false`. The field will be removed in a future release.

**August 27, 2026**

Exchange auto-routing enabled by default when providing `market_ticker` and excluding `exchange_index` parameter.

**August 20, 2026**

Members on the Prime tier or above can contact
[institutional@kalshi.com](mailto:institutional@kalshi.com) to discuss VPC
peering for production WebSocket and FIX connectivity from their AWS VPC.
Existing AWS PrivateLink connectivity remains available to members on the
Premier tier or above.

See [API Environments and Endpoints](https://docs.kalshi.com/getting_started/api_environments.md#private-connectivity),
[FIX Connectivity](https://docs.kalshi.com/fix/connectivity.md#private-connectivity), and
[Margin FIX Connectivity](https://docs.kalshi.com/fix-margin/connectivity.md#private-connectivity).

**August 27, 2026**

`GET /trade-api/v2/incentive_programs` now accepts
`type=margin_maker_volume`. These programs include the optional
`max_reward_per_account` field; event-only fields are omitted when they do
not apply.

**August 20, 2026**

New endpoint: `GET /trade-api/v2/live_data/weather/{city}` serves the
Kalshi-computed city temperature index — the canonical minute-resolution
series behind hourly temperature markets (`miami` first). Values are
Fahrenheit rounded to 0.01; minutes where the index quorum failed are
omitted, so gaps are real gaps. Window via `from`/`to` (unix ms) or
`last_sec`, defaulting to the trailing 24 hours. With `detailed=true`,
each point carries every member station's reported reading and
quality-control disposition before incorporation into the index, and
trailing minutes still inside the receipt deadline are additionally
served as `incomplete` points: no index value (`v` is absent, not `0`),
with the raw, not-yet-quality-controlled station readings recorded so
far (station code `pending`).

**September 3, 2026**

Multivariate (combo) markets are moving from `deci_cent` (a uniform \$0.001
tick) to `center_deci_edge_centi_cent`: \$0.0001 (0.01¢) ticks below \$0.01
and above \$0.99, with \$0.001 (0.1¢) ticks in between. Other markets are
unchanged.

No API fields or message formats change. Prices below \$0.01 and above
\$0.99 use all four decimal places of the existing `*_dollars` fields — read
prices from those fields (integer-cent fields cannot represent sub-cent
prices) and snap order and RFQ quote prices to the `step` of the band
containing the price in the market's `price_ranges` array rather than keying
off the structure name.

Existing combo markets migrate in place with resting orders preserved. After
this release every combo market is on `center_deci_edge_centi_cent`. See
[Fixed-Point Representation](https://docs.kalshi.com/getting_started/fixed_point_migration.md) for the
full structure reference.

**August 24, 2026**

Upcoming exchange sharding: Crypto, Tennis, and Baseball will be provisioned
on dedicated exchange instances. Please see
[Exchange Sharding](https://docs.kalshi.com/getting_started/exchange_sharding.md) for changes to trading.

**August 22, 2026**

As a result of trader feedback, the formerly announced planned change to
remove `post-only` on quotes is cancelled. This flag will be preserved.

However, to protect against "locked" markets which can occur if a quoter
with post-only repeatedly crosses the book, quoters with post-only set to
true may be temporarily rate limited if they cross several times in short
succession.

The formerly announced change adjusting maker and taker fees in the event a
quoter matches against a recently placed resting order will proceed as
scheduled at 11:59 PM ET on August 21.

**August 22, 2026**

**Rollout timing:**

* Maker fees will be enabled at 5:00 AM ET on Thursday, August 20, after the
  maintenance window.
* ~~Post-only mode will be disabled and~~ the quoter fee swap will be
  enabled at 11:59 PM on Friday, August 21.

For combo trades, if a quoter executes against an order that has rested on
the book for less than five seconds, both parties' fees will be adjusted: the
quoter will pay the maker fee, and the resting counterparty will pay the
taker fee. The maker fee uses a fee multiplier of `0.5`, rather than the
standard `0.25`. See the
[Kalshi Fee Schedule](https://kalshi.com/fee-schedule) for details.

**August 20, 2026**

Combo markets created after 11:59 PM ET on August 19, 2026 that are composed
entirely of independent NFL components will have no maker fee. The Exchange
will consider a market to be composed of independent components if every
component ties to a different milestone (NFL game) and the market consists
exclusively of NFL components. Markets that meet these conditions will be
created under the `KXMVECROSSCATEGORY0-SHARD1` series.

**August 20, 2026**

`MarketDataSnapshotFullRefresh<35=W>` and
`MarketDataIncrementalRefresh<35=X>` entries now include
`MDEntryDate<272>` and `MDEntryTime<273>`. Snapshot values identify when the
snapshot was captured. Incremental values identify the exchange event that
produced the update.

**August 20, 2026**

`POST /trade-api/v2/portfolio/intra_exchange_instance_transfer` accepts
optional `source_subaccount` and `destination_subaccount` fields for
transfers between prediction exchange indexes.

Cross-exchange-index subaccount transfers run in up to three non-atomic
steps. If a later step fails, completed steps are not undone,
so funds may remain in the primary account on the source or destination
exchange index.

**August 20, 2026**

New endpoints available for managing a target balance allocation across exchange shards.

* `POST /trade-api/v2/portfolio/target_balance_allocation`
* `GET /trade-api/v2/portfolio/target_balance_allocation`

**August 20, 2026**

`GET /trade-api/v2/portfolio/summary/total_resting_order_value` now returns
`resting_order_value_breakdown`, with a fixed-point dollar `balance` for each
exchange index.

**August 20, 2026**

Exchange index provided on REST fill, settlement, and market position responses and WebSocket fill messages.

**August 20, 2026**

`GET /portfolio/orders`, `GET /portfolio/positions`, and `GET /portfolio/fills` now accept an optional `exchange_index` filter.
Omitting it returns results from all exchange indexes.

**August 20, 2026**

Sub-account-restricted API keys can now use the
[communications endpoints](https://docs.kalshi.com/api-reference/communications) and create combo
markets, scoped to the key's locked sub-account: omitting `subaccount` acts
on the locked sub-account, any other sub-account is rejected, and a
different sub-account's RFQs and quotes cannot be read in detail or acted
on. Scoping matches rows created through the API; web-created RFQs are not
addressable per sub-account. The `write::trade` scope is now sufficient for
`POST /multivariate_event_collections/{collection_ticker}` (parent `write`
keys are unaffected). On FIX, restricted sessions still support the maker
quote lifecycle only; block-trade endpoints also remain unavailable to
restricted keys.

**August 20, 2026**

`GET /trade-api/v2/portfolio/balance` returns `balance` and `portfolio_value`
across all exchange indexes by default. Pass `exchange_index` to scope both
values to one exchange index.

**August 16, 2026**

`GET /trade-api/v2/api_keys` now returns `api_key_region_expiration_ts`, the
unix timestamp (seconds) when your location attestation for API key requests
expires. Once this date has passed, API keys are not valid for trading
Sports, Elections, and Entertainment markets. The field is absent when the
account has never attested.

**August 20, 2026**

Stop-loss, take-profit, and trailing-stop triggers on margin positions are now available
over REST:

* `PUT`, `GET`, and `DELETE` on `/trade-api/v2/margin/isolated/positions/{ticker}/exit_trigger`
* `PUT`, `GET`, and `DELETE` on `/trade-api/v2/margin/cross/positions/{ticker}/exit_trigger`
* `PUT` and `DELETE` on `/trade-api/v2/margin/cross/positions/{ticker}/exit_trigger/{trigger_id}`

A position holds at most one live `trailing` stop. Non-isolated positions may hold up to 20
live `bracket` (stop-loss / take-profit) triggers at once, so long as their counts fit the
position. Isolated positions hold one. `kind` selects the family: on `GET` and `DELETE`,
omitting it covers both, while a `PUT` without one writes a `bracket`. Orders fired by a
trigger are reduce-only.

Order-anchored triggers return to `pending_on_entry` after closing their current quantity,
because the anchor order can still add fills — so `status` is not monotonic, and only a
`filled` trigger with no `anchor_order_id` is done. A `count` or `anchor_order_id` create
appends a trigger, so it requires `client_trigger_id` and replaying one returns the trigger
the first request made; the key belongs to the position it created on, and reusing it for
another position returns `409` rather than that position's trigger.

Non-isolated positions take a `subaccount`, and additionally support partial triggers via
`count`, triggers tied to an order via `anchor_order_id`, and the `{trigger_id}` routes for
managing one of several triggers on the same position. Isolated positions hold a single
trigger per kind and always close in full. A supplied `count` must be a whole number of
contracts.

If an anchor order cannot currently be validated, its trigger request returns `409` with
error code `anchor_order_unavailable` before writing a trigger. Retrying that response is safe.

**August 13, 2026**

A new `price_level_structure`, `center_deci_edge_centi_cent`, is available:
\$0.0001 (0.01¢) ticks below \$0.01 and above \$0.99, with \$0.001 (0.1¢)
ticks in between. No API fields or message formats change. As with other
structures, snap order and RFQ quote prices to the `step` of the band
containing the price in the market's `price_ranges` array rather than
keying off the structure name. See
[Fixed-Point Representation](https://docs.kalshi.com/getting_started/fixed_point_migration.md) for the
full structure reference.

**August 13, 2026**

`GET /trade-api/v2/portfolio/balance` now scopes `portfolio_value` to the
requested `exchange_index` (defaulting to 0); it previously covered
positions across all exchange indexes. Passing `subaccount` explicitly
(including 0, previously treated as omitted) returns that subaccount's
`balance` on the requested exchange index. Omitting `subaccount` keeps
the primary account's aggregate `balance`.

**August 13, 2026**

Predictions trade WebSocket messages now include `is_block_trade`, indicating
whether the trade was matched off book.

**August 13, 2026**

Each `exchange_index_statuses` entry now includes its shard `description`.

**August 13, 2026**

Margin order groups are now bound to a single `exchange_index`.
Order groups may only reference markets belonging to their respective `exchange_index`.

Affected endpoints:

* `GET /trade-api/v2/margin/markets`
* `GET /trade-api/v2/margin/markets/{ticker}`
* `POST /trade-api/v2/margin/order_groups/create`

For now, all margin markets are `exchange_index=0`.

**August 13, 2026**

The maximum number of order groups a user can have at a time is increasing
from 25,000 to 100,000.

**Affected endpoint:** `POST /trade-api/v2/portfolio/order_groups/create`

**August 6, 2026**

The deprecated multivariate lookup surface has been removed:

* `PUT /trade-api/v2/multivariate_event_collections/{collection_ticker}/lookup` no longer exists. This endpoint predated RFQs and had been marked deprecated; use `POST /trade-api/v2/multivariate_event_collections/{collection_ticker}` to create or resolve a combo market, or the communications (RFQ) APIs for quoting workflows.
* The `multivariate` WebSocket channel (message type `multivariate_lookup`) no longer exists. Subscriptions to it now return an unknown-channel error. For multivariate market state changes, use the `multivariate_market_lifecycle` channel.

**August 13, 2026**

When an RFQ (`35=R`) selects legs that form an invalid multivariate
combination, the `QuoteRequestReject` (`35=AG`) now carries three new
pieces of information:

* `MVEValidationReasonCode` (20187): a stable reason code —
  `conflicting_leg_outcomes`, `duplicated_legs`, or
  `invalid_market_combination` — matching the `code` field of the REST
  error body. Branch on this.
* `Text` (58): a human-readable explanation of why the combination is
  invalid.
* `NoMVEOffendingLegs` (20185): a repeating group of the offending market
  tickers, each entry carrying `MVEOffendingMarketTicker` (20186).

`QuoteRequestRejectReason` (658) is unchanged (`99` = OTHER), so existing
handling keeps working. This mirrors the richer REST error bodies on
`POST /trade-api/v2/multivariate_event_collections/{collection_ticker}`.

**August 13, 2026**

Adding APIs to track intra-exchange account transfers:

* `GET /portfolio/intra_exchange_instance_transfers` (paginated history)
* `GET /portfolio/intra_exchange_instance_transfers/{transfer_id}`

**August 6, 2026**

Exchange-generated order and trade `ExecutionReport (35=8)` messages now include `LastMkt<30>` with the source exchange index.

**August 6, 2026**

`GET /trade-api/v2/margin/markets` and `GET /trade-api/v2/margin/markets/{ticker}`
now return `long_leverage_estimates` and `short_leverage_estimates`, keyed by the
same notional sizes as `leverage_estimates`.

**August 6, 2026**

`PUT /portfolio/order_groups/{order_group_id}/limit` now supports the `subaccount` parameter.

**August 6, 2026**

Multivariate event collection responses now include `exchange_index`.

**Affected endpoints:**

* `GET /multivariate_event_collections`
* `GET /multivariate_event_collections/{collection_ticker}`

**July 30, 2026**

`POST /trade-api/v2/multivariate_event_collections/{collection_ticker}` now
returns richer error bodies when the selected legs form an invalid
combination. The `message` field explains why the combination is invalid
(for example, which selections conflict), and the `details` field lists the
offending market tickers as a comma-separated string when they are known.

The `code` field is unchanged (`conflicting_leg_outcomes`,
`duplicated_legs`, `invalid_market_combination`), so existing error
handling keeps working.

**August 6, 2026**

The `service` field announced as deprecated on July 28 has been removed from
error response bodies. It is no longer returned by any REST endpoint.

Branch on `code` instead, which is present on every error response. Clients
that read `service` should treat it as absent; clients that already branch on
`code` need no change.

**July 28, 2026**

The `service` field on error response bodies is deprecated and will be removed
in a future release. It names the internal Kalshi service that produced the
error, is absent from many error responses already, and is not a stable way to
classify failures.

Use the `code` field instead, which is present on every error response and is
the intended contract for branching. No response has changed yet — `service`
is still returned wherever it was before.

**July 30, 2026**

Market created messages on the `market_lifecycle_v2` and
`multivariate_market_lifecycle` channels now include an `exchange_index`
field identifying the exchange shard the market lives on. `event_lifecycle`
messages include the same field for the event's markets.

**Affected channels:**

* `market_lifecycle_v2`
* `multivariate_market_lifecycle`

**July 30, 2026**

`GET /series` now exposes `exchange_index`, identifying the target exchange instance for new events.

**July 30, 2026**

A new endpoint, `GET /trade-api/v2/live_data/events/{event_ticker}`, returns
live data keyed by event ticker — previously only available on the internal
API. It serves event-keyed live data such as crypto price charts (e.g.
`KXBTC15M` events), commodity price timeseries, and weather observations.

The response's `live_data.type` field names the schema of the flexible
`live_data.details` object. An optional `range` query parameter (e.g.
`15min`, `1h`, `1d`) restricts the returned timeseries window where the
underlying live data type supports it.

**July 30, 2026**

API keys restricted to a single subaccount, previously rejected with a 403
on the order queue position endpoints, can now read queue positions for
orders in their locked subaccount. The queue positions listing infers the
key's locked subaccount when the `subaccount` parameter is omitted and
rejects requests that explicitly target a different subaccount. The
single-order endpoint returns a 404 for orders outside the locked
subaccount.

**Affected endpoints:**

* `GET /trade-api/v2/portfolio/orders/queue_positions`
* `GET /trade-api/v2/portfolio/orders/{order_id}/queue_position`

**July 30, 2026**

Event objects returned by the REST API now include a `cadence` value inside
`product_metadata` when the event has one set. It tells you how often the
event recurs, for example `fifteen_min`. Events without a cadence set are
returned the same as before.

**Affected endpoints:**

* `GET /trade-api/v2/events`
* `GET /trade-api/v2/events/{event_ticker}`

**July 30, 2026**

API keys restricted to a single subaccount, previously rejected with a 403
on the batch order endpoints, can now batch-create and batch-cancel orders.
The API infers the key's locked subaccount for any order in the batch that
omits it, and rejects the whole batch (no orders are placed or canceled) if
any entry explicitly targets a different subaccount.

**Affected endpoints:**

* `POST /trade-api/v2/portfolio/events/orders/batched`
* `DELETE /trade-api/v2/portfolio/events/orders/batched`

**July 30, 2026**

The `quote_created` message on the `communications` channel now includes a
`subaccount` field when your side of the quote used a subaccount, matching
`quote_accepted` and `quote_executed`. Quote creators receive the subaccount
their quote was placed under; RFQ creators receive the subaccount their RFQ
was created under. Each recipient sees only their own subaccount number,
never the counterparty's.

This lets makers quoting from multiple subaccounts attribute a
`quote_created` message immediately, without waiting for the
`POST /trade-api/v2/communications/quotes` response.

**July 30, 2026**

API keys restricted to a single subaccount can now use every REST order-group
endpoint. The API infers the key's locked subaccount when the request omits
it and rejects requests that explicitly target a different subaccount.

Unrestricted API keys are unaffected.

**Affected endpoints:**

* All `/trade-api/v2/portfolio/order_groups` endpoints
* All `/trade-api/v2/margin/order_groups` endpoints

**July 23, 2026**

Attempts to create an order group after reaching the 25,000-group limit will
be rejected.

Before the change window, users above the limit will have their oldest unused
order groups cancelled until 20,000 remain, leaving headroom below the new
limit. Order groups containing resting orders will not be selected for this
cleanup.

**Affected endpoints:**

* `POST /trade-api/v2/portfolio/order_groups/create`
* `POST /trade-api/v2/margin/order_groups/create`

**July 22, 2026**

`GET /incentive_programs` now excludes incentive programs whose market
belongs to a hidden event, matching the visibility of the events themselves.

**July 23, 2026**

Added `GET /historical/positions` — an authenticated endpoint for querying settled positions archived to the historical database. Supports `ticker` and `event_ticker` filtering with cursor pagination.

Positions are archived per whole event: a settled event's positions move to the historical database together and are never split between this endpoint and `GET /portfolio/positions`. Use this endpoint for positions older than the new `market_positions_last_updated_ts` cutoff returned by `GET /historical/cutoff`. See [Historical Data](https://docs.kalshi.com/getting_started/historical_data.md) for details.

**July 23, 2026**

Subaccount-restricted API keys, previously denied at session start, can now
open WebSocket sessions. Private channels are scoped to the key's locked
subaccount — `fill`, `user_orders`, `market_positions`,
`order_group_updates`, `communications`, and `orderbook_delta`
(`fill`, `user_orders`, `order_group_updates`, and `orderbook_delta` on the
Margin exchange) — so a restricted key sees exactly what a full-account key
sees, minus every sibling subaccount.

* `orderbook_delta` still delivers the full book; only the own-order
  annotation (`subaccount`, `client_order_id`) is withheld when a resting
  order belongs to a sibling subaccount.
* `communications` still broadcasts every RFQ (public by design, so makers
  can quote them); only quotes, acceptances, and executions are scoped.

Full-account keys are unaffected. No new fields are introduced.

**July 23, 2026**

An API key restricted to a single subaccount (created via `POST /api_keys`
with `subaccount`), previously rejected at logon, can now log on to an
`RfqMode` FIX session and run the maker quote lifecycle: `Quote (35=S)`,
`QuoteConfirm (35=U7)`, and `QuoteCancel (35=Z)`.

Every quote is pinned to the key's subaccount: on `Quote (35=S)`, an omitted
`AllocAccount<79>` defaults to it and a mismatching value is rejected;
`QuoteConfirm` and `QuoteCancel` act only on that subaccount's quotes; fills
attribute to it. You can run one restricted key per subaccount with
concurrent RFQ sessions — a quote acceptance routes to the session that
created the quote.

Creating an RFQ (`35=R`) and `AcceptQuote (35=UA)` remain unavailable to
restricted keys. Unrestricted keys are unchanged.

**July 23, 2026**

Authenticated WebSocket clients can subscribe to the new `pyth_value` channel
to receive deduplicated Pyth prices by underlying ticker. The channel supports
filtering, dynamic subscription updates, and discovery of recently streamed
underlyings.

**July 9, 2026**

FIX Tag 2446 (`AggressorSide`) is now supported on `35=X` (Incremental Refresh)
with `MDEntryType=2` (Trade).

**July 9, 2026**

REST now supports looking up a quote within a specific RFQ by passing both the
RFQ ID and quote ID in the path. The quote must belong to the requested RFQ;
otherwise, the endpoint returns `404 Not Found`.

The quote-ID-only lookup endpoint remains supported for now, but is
deprecated. Use the RFQ-scoped lookup endpoint instead.

**Affected endpoints:**

* `GET /trade-api/v2/communications/rfqs/{rfq_id}/quotes/{quote_id}`
* `GET /trade-api/v2/communications/quotes/{quote_id}`

**July 4, 2026**

`GET /trade-api/v2/exchange/announcements` has been removed from the Predictions
REST API. Exchange schedule remains available through
`GET /trade-api/v2/exchange/schedule`.

**Affected endpoints:**

* `GET /trade-api/v2/exchange/announcements`

**July 9, 2026**

The following deprecated fields have been removed from the Predictions REST API schema:

* `Market.response_price_units`
* `Market.fractional_trading_enabled`
* `MarketPosition.resting_orders_count`

`Market.price_level_structure`, `Market.price_ranges`, and the fixed-point count and dollar
fields remain the canonical replacements.

**July 9, 2026**

`GET /trade-api/v2/margin/orders` now includes an `order_reason` field when
`order_source` is `system`. The field is `liquidation` for liquidation orders
and `take_profit_stop_loss` for take-profit/stop-loss orders. User-placed
orders continue to omit `order_reason`.

**Affected endpoints:**

* `GET /trade-api/v2/margin/orders`

**July 23, 2026**

Seven new `price_level_structure` values are being introduced:
`center_whole_edge_half_cent`, `center_whole_edge_quint_cent`,
`center_half_edge_half_cent`, `center_half_edge_quint_cent`,
`center_half_edge_deci_cent`, `center_quint_edge_quint_cent`, and
`center_quint_edge_deci_cent`. Naming follows
`center_{center}_edge_{edge}_cent`, where `whole` = 1¢, `half` = 0.5¢,
`quint` = 0.2¢, and `deci` = 0.1¢. Edge bands are \$0.00–\$0.10 and
\$0.90–\$1.00; the center band is \$0.10–\$0.90. Existing values
(`linear_cent`, `tapered_deci_cent`, `deci_cent`) are unchanged.

There are no new fields and no new decimal precision. The source of truth
for a market's valid prices remains the `price_ranges` array on the market
object (`{ start, end, step }` bands in fixed-point dollars) — consume it
dynamically per market rather than keying logic off the
`price_level_structure` label. Structure changes are delivered on the
existing `market_lifecycle_v2` WebSocket channel via the existing
`price_level_structure_updated` event, which includes the updated
`price_ranges`. When a market moves to a finer tick, resting orders are
preserved and carried over to the new grid.

Rollout: pilot markets switch to the new structures the week of
July 27, 2026, scheduled to avoid disrupting actively-trading markets,
with expansion to higher-volume markets the week of August 3, 2026.

**July 2, 2026**

Multivariate lookup history endpoints are fully deprecated.

**July 2, 2026**

Each position returned by `GET /trade-api/v2/margin/risk` and
`GET /trade-api/v2/margin/positions` now includes an `is_portfolio` flag. When it
is `true`, the position is hedged within a portfolio, so its per-position risk
metrics cannot be attributed to it individually and are not reported — on
`/margin/risk` that means `maintenance_margin_required`, `position_leverage`, and
`estimated_liquidation_price`, and on `/margin/positions` that means `margin_used`
and the derived `roe`. When it is `false`, those per-position values are populated
as before.

**Affected endpoints:**

* `GET /trade-api/v2/margin/risk`
* `GET /trade-api/v2/margin/positions`

**June 30, 2026**

API keys can use `write::trade` to grant access to order, order-group, and
RFQ/quote write endpoints without granting transfer-write access. Parent
`write` keys continue to grant broad write access, including trade and transfer
child scopes.

**July 2, 2026**

The `market_lifecycle_v2` channel now emits an optional `price_ranges` array
alongside `price_level_structure` on `created` and
`price_level_structure_updated` events. Each entry is a `{ start, end, step }`
band in fixed-point dollars describing the market's valid prices — the same
data returned on the REST market object.

This lets consumers read a market's valid-price grid directly from the event,
with no follow-up REST call when a market's tick size / structure changes. The
field is only present on events that carry a `price_level_structure`.

**Affected channel:**

* `market_lifecycle_v2` (`created`, `price_level_structure_updated` events)

**June 29, 2026**

`GET /trade-api/v2/margin/positions` now omits `margin_used` (and the derived
`roe`) for a portfolio-margin position that shares its asset class with other
positions in the same subaccount. Margin for those positions is computed jointly
for the group and is not attributable to a single market. `margin_used` stays
populated for gross markets and for single-position (lone) portfolio markets.

**Affected endpoints:**

* `GET /trade-api/v2/margin/positions`

**June 26, 2026**

Effective immediately, `GET /trade-api/v2/margin/risk` no longer populates per-market maintenance
margin, leverage, or estimated liquidation price unless the data is for a
subaccount with a single position or for a gross margin market.

**Affected endpoints:**

* `GET /trade-api/v2/margin/risk`

**July 2, 2026**

`GET /trade-api/v2/exchange/status` now returns two additional fields:

* `intra_exchange_transfers_active` — whether intra-exchange transfers are
  currently permitted.
* `exchange_index_statuses` — a per-index breakdown with one entry per exchange
  index. Each entry carries `exchange_index`, `exchange_active`,
  `trading_active`, and `intra_exchange_transfers_active`.

**Affected endpoints:**

* `GET /trade-api/v2/exchange/status`

**July 2, 2026**

`GET /trade-api/v2/portfolio/subaccounts/balances` now returns one balance per
exchange index. Each entry includes an `exchange_index` field, so a subaccount
with funds on multiple indexes appears as multiple entries rather than a single
combined row.

**Affected endpoints:**

* `GET /trade-api/v2/portfolio/subaccounts/balances`

**July 2, 2026**

On `AcceptQuote (35=UA)`, when a quote can no longer be accepted the
`AcceptQuoteStatus (35=UC)` reject (`AcceptQuoteStatus<21025>=1`) now reports a
specific reason in `Text<58>` rather than a generic message — notably
`NOT_FOUND` when the quote was cleared by a server roll/restart (or is
otherwise unknown) and `EXPIRED` when it was cancelled or has expired — so RFQ
creators can distinguish a flushed quote from a genuine cancellation.

**Affected FIX messages:**

* `AcceptQuote (35=UA)`

**July 2, 2026**

Previously, some `OrderCancelReplaceRequest (35=G)` and
`OrderCancelRequest (35=F)` failures came back as an `OrderCancelReject (35=9)`
with `Text<58>=INTERNAL_ERROR`, even though the exchange had cleanly rejected
the request for a specific reason. The most common case was replacing an order
with a price the market does not accept, for example a sub-tick price on a
market that does not support fractional prices.

These rejects now report the underlying reason in `Text<58>`, with a
corresponding `CxlRejReason<102>`:

* Invalid price (off-tick, out-of-band, `$0`, or `$1`): `Text<58>=INVALID_PRICE`, `CxlRejReason<102>=99` (Other)
* Unknown market: `Text<58>=MARKET_NOT_FOUND`, `CxlRejReason<102>=99` (Other)
* Duplicate client order ID: `Text<58>=ORDER_ALREADY_EXISTS`, `CxlRejReason<102>=6` (Duplicate ClOrdID)

A rejected cancel or replace does not change the original order; it continues
to rest unchanged. Clients that branched on `Text<58>=INTERNAL_ERROR` for these
cases should switch to reading the specific reason text.

**June 25, 2026**

Effective immediately, RFQ quotes are no longer guaranteed to remain queryable
unless they have reached a post-acceptance state: `accepted`, `confirmed`, or
`executed`. Open quotes and cancelled quotes may still be returned on a
best-effort basis, but clients should not treat them as durable records. If an
open quote is cleared during a server roll or restart, it should be treated as
effectively cancelled and no longer actionable, even if there is no queryable
cancelled quote record. Later requests for that quote may return
`404 Not Found`.

Clients should store the RFQ ID returned for each RFQ and include it alongside
the quote ID when performing quote actions. REST now supports RFQ-scoped quote
action endpoints using `rfq_id` as a path parameter:

* `DELETE /trade-api/v2/communications/rfqs/{rfq_id}/quotes/{quote_id}`
* `PUT /trade-api/v2/communications/rfqs/{rfq_id}/quotes/{quote_id}/accept`
* `PUT /trade-api/v2/communications/rfqs/{rfq_id}/quotes/{quote_id}/confirm`

The existing quote-ID-only action endpoints remain supported for now, but are
deprecated. Use the RFQ-scoped action endpoints instead:

* `DELETE /trade-api/v2/communications/quotes/{quote_id}`
* `PUT /trade-api/v2/communications/quotes/{quote_id}/accept`
* `PUT /trade-api/v2/communications/quotes/{quote_id}/confirm`

For FIX, quote actions now accept optional `RfqId<21023>` together with
`QuoteId<117>` on `QuoteCancel (35=Z)`, `QuoteConfirm (35=U7)`, and
`AcceptQuote (35=UA)`. When `RfqId<21023>` is provided, the quote must belong
to that RFQ; when it is omitted, the exchange will continue to resolve the RFQ
from `QuoteId<117>` on a best-effort basis.

We expect `rfq_id` / `RfqId<21023>` to become required for quote actions in a
future migration, but this requirement will not take effect within the next
7 days. Start sending the RFQ ID now to avoid future migration work.

**Affected endpoints:**

* `GET /trade-api/v2/communications/quotes`
* `GET /trade-api/v2/communications/quotes/{quote_id}`
* `GET /trade-api/v2/communications/rfqs/{rfq_id}/quotes/{quote_id}`
* `DELETE /trade-api/v2/communications/quotes/{quote_id}`
* `PUT /trade-api/v2/communications/quotes/{quote_id}/accept`
* `PUT /trade-api/v2/communications/quotes/{quote_id}/confirm`
* `DELETE /trade-api/v2/communications/rfqs/{rfq_id}/quotes/{quote_id}`
* `PUT /trade-api/v2/communications/rfqs/{rfq_id}/quotes/{quote_id}/accept`
* `PUT /trade-api/v2/communications/rfqs/{rfq_id}/quotes/{quote_id}/confirm`

**Affected FIX messages:**

* `QuoteCancel (35=Z)`
* `QuoteConfirm (35=U7)`
* `AcceptQuote (35=UA)`

**June 25, 2026**

Qualification requirements for all tiers has been halved.

**June 25, 2026**

FIX order entry now supports `ExDestination<100>` for exchange index
selection. `NewOrderSingle (35=D)` and `OrderCancelRequest (35=F)` may use
`ExDestination=-1` to auto-route by market ticker.

ExecutionReport `ExecID<17>` values for non-default exchange indexes include
the exchange index as `clock;event;exchange_index`.

Note: exchange index `0` is currently the only exchange index available in
production.

**June 24, 2026**

FIX RFQ `Quote (35=S)` creation now supports `ExecInst<18>=6`
(ParticipantDontInitiate) to request post-only quote behavior.

**June 23, 2026**

`GET /trade-api/v2/communications/quotes/{quote_id}` will cost 2 tokens per
request, matching the non-default cost for quote create and delete.

**Affected endpoints:**

* `GET /trade-api/v2/communications/quotes/{quote_id}`

**June 20, 2026**

`GET /trade-api/v2/communications/quotes` no longer supports filtering by
`market_ticker` or `event_ticker`, effective immediately. Requests should
filter quotes by user, RFQ, status, or update time instead.

**Affected endpoints:**

* `GET /trade-api/v2/communications/quotes`

**June 19, 2026**

Closed RFQs and cancelled quotes returned by the communications APIs will be
retained for 7 days after their last update, reduced from the previous
14-day retention window.

**Affected endpoints:**

* `GET /communications/rfqs`
* `GET /communications/quotes`

**July 2, 2026**

You can now restrict an API key to a single sub-account when you create it.
Pass `subaccount` (0-63) to `POST /api_keys` or `POST /api_keys/generate`. A
restricted key may only read and trade on that one sub-account: requests that
target another sub-account are rejected, and the key cannot transfer funds
between sub-accounts or create sub-accounts. Restricted keys can use supported
REST and FIX order-entry or market-data sessions; they cannot open WebSocket,
FIX listener, drop-copy, RFQ, or retransmission sessions. `GET /api_keys`
returns each key's `subaccount` (absent when the key is unrestricted). Omit
`subaccount` to create an unrestricted key; existing keys are unaffected.

**Affected endpoints:**

* `POST /api_keys`
* `POST /api_keys/generate`
* `GET /api_keys`

**June 18, 2026**

The events API now returns `settlement_sources` on each event, mirroring the
field already available on series. Each entry has a `name` and `url`
identifying an official source used to determine the event's markets.

**Affected endpoints:**

* `GET /events`
* `GET /events/{event_ticker}`

**June 18, 2026**

`metadata_updated` events on the `market_lifecycle_v2` channel now include
`strike_type` and `cap_strike` (plus `custom_strike` for custom/structured
markets) alongside `floor_strike`. Consumers can reconstruct a market's full
strike range directly from the push — e.g. a `between` band needs both floor
and cap, and `less` markets are cap-only — without a follow-up fetch against
the eventually-consistent read model.

`metadata_updated` is now also emitted when a market's `cap_strike` or
`strike_type` changes; previously only `floor_strike` and `yes_sub_title`
changes triggered it.

**June 18, 2026**

FIX RFQ `Quote (35=S)` notifications sent to RFQ creators now include the
quoter's public communications ID in `NoPartyIDs` with `PartyRole=35`
(Liquidity Provider).

**June 18, 2026**

FIX market data incremental refreshes now include trades as `MDEntryType<269>=2`.
See FIX docs for more information.

**June 18, 2026**

Legacy `/portfolio/orders` mutation endpoints will be deprecated sometime
between June 18 and June 25. Once deprecated, calls to these endpoints will return
`Please switch to the V2 endpoints` with a link to the V2 order API
reference.

Use the V2 event-order endpoints:

* [Create Order (V2)](https://docs.kalshi.com/api-reference/orders/create-order-v2.md)
* [Cancel Order (V2)](https://docs.kalshi.com/api-reference/orders/cancel-order-v2.md)
* [Decrease Order (V2)](https://docs.kalshi.com/api-reference/orders/decrease-order-v2.md)
* [Batch Create Orders (V2)](https://docs.kalshi.com/api-reference/orders/batch-create-orders-v2.md)
* [Batch Cancel Orders (V2)](https://docs.kalshi.com/api-reference/orders/batch-cancel-orders-v2.md)
* [Amend Order (V2)](https://docs.kalshi.com/api-reference/orders/amend-order-v2.md)

**Affected endpoints:**

* `POST /trade-api/v2/portfolio/orders`
* `DELETE /trade-api/v2/portfolio/orders/{order_id}`
* `POST /trade-api/v2/portfolio/orders/{order_id}/decrease`
* `POST /trade-api/v2/portfolio/orders/batched`
* `DELETE /trade-api/v2/portfolio/orders/batched`
* `POST /trade-api/v2/portfolio/orders/{order_id}/amend`

**June 18, 2026**

`GET /trade-api/v2/events` now supports a `tickers` query parameter to
filter the response to a comma-separated list of event tickers.

**Affected endpoints:**

* `GET /trade-api/v2/events`

**June 18, 2026**

Each position returned by `GET /trade-api/v2/margin/positions` now includes
a `subaccount` field with the subaccount number that holds it (0 for primary,
1-63 for subaccounts).

**Affected endpoints:**

* `GET /trade-api/v2/margin/positions`

**June 18, 2026**

API keys can use `read::block_trade_accept` and
`write::block_trade_accept` to grant narrow block-trade proposal viewing and
acceptance permissions without granting broad account `read` or `write`
access. Use `read::portfolio_balance` for narrow balance checks. Parent
scopes still grant broad access, so standard `read` and `write` keys continue
to work.

**Affected endpoints:**

* `GET /trade-api/v2/communications/block-trade-proposals`
* `POST /trade-api/v2/communications/block-trade-proposals/{block_trade_proposal_id}/accept`
* `GET /trade-api/v2/portfolio/balance`

**June 18, 2026**

Sanity limits enforced on orderbook subscriptions:

* Max 500k market subscriptions per session.
* Max 10k/s commands per second enforced.

**June 18, 2026**

`GET /trade-api/v2/communications/quotes` now supports `min_ts` and `max_ts`
query parameters to restrict results to quotes last updated within a time
window, formatted as Unix Timestamps.

Also fixes cursor pagination on this endpoint: previously, paging through a
large set of quotes could end early and silently drop most of the results.

**Affected endpoints:**

* `GET /trade-api/v2/communications/quotes`

**June 11, 2026**

New endpoint: `GET /trade-api/v2/account/api_usage_level/volume_progress` reports your trailing 30d volume and the earn/keep volume goals for each volume-based API usage tier.

**June 11, 2026**

Perps margin market responses now include mark prices and their timestamps.

**Affected endpoints:**

* `GET /trade-api/v2/margin/markets`
* `GET /trade-api/v2/margin/markets/{ticker}`

**June 11, 2026**

Users can now self-promote to the Advanced API tier by calling
`POST /trade-api/v2/account/api_usage_level/upgrade`.

**Affected endpoints:**

* `POST /trade-api/v2/account/api_usage_level/upgrade`

**June 11, 2026**

`GET /trade-api/v2/margin/fee_tiers` now returns active maker and taker
fee rates for each eligible margin market instead of zeroing the response.

**Affected endpoints:**

* `GET /trade-api/v2/margin/fee_tiers`

**June 11, 2026**

Perps market data now includes dollar notional companions for lifetime volume,
24h volume, and open interest contract-count fields. Perps candlesticks also include a
period-specific volume notional field. These fields are additive and preserve
the existing contract-count fields.

**Affected endpoints and channels:**

* `GET /trade-api/v2/margin/markets`
* `GET /trade-api/v2/margin/markets/{ticker}`
* `GET /trade-api/v2/margin/markets/{ticker}/candlesticks`
* WebSocket `margin_ticker`

**June 11, 2026**

Margin market responses now report `tick_size`.

**Affected endpoints:**

* `GET /trade-api/v2/margin/markets`
* `GET /trade-api/v2/margin/markets/{ticker}`

**June 11, 2026**

RFQs will support fractional contract quantities beginning with the June 11,
2026 release. API clients will be able to create RFQs with positive
`contracts_fp` values in `0.01`-contract increments, and quote responses may
include fractional values in fixed-point quantity fields such as
`yes_contracts_offered_fp` and `no_contracts_offered_fp`.

FIX RFQ flows may also carry fractional quantities in `OrderQty(38)`,
`BidSize(134)`, and `OfferSize(135)` on `QuoteRequest (35=R)`,
`Quote (35=S)`, and `QuoteStatusReport (35=AI)` messages.

**Affected endpoints and FIX flows:**

* `POST /communications/rfqs`
* `GET /communications/rfqs`
* `GET /communications/quotes`
* FIX `QuoteRequest (35=R)`, `Quote (35=S)`, and `QuoteStatusReport (35=AI)`

**June 5, 2026**

We're introducing automated API rate-limit tiers: Premier, Paragon, and Prime are now earned
automatically from your trailing trading volume (and can still be granted manually). Each tier is
backed by a **grant**, which you can view in the new `grants` array of
`GET /trade-api/v2/account/limits`.

See [Rate Limits and Tiers](https://docs.kalshi.com/getting_started/rate_limits.md) for the thresholds and how grants work.

**Live Thursday, June 11, 2026.**

**Affected endpoints:**

* `GET /trade-api/v2/account/limits`
* `GET /trade-api/v2/account/limits/perps`

**June 4, 2026**

Legacy `/portfolio/orders` mutation and batch endpoint rate-limit token costs
will be 10x the corresponding V2 `/portfolio/events/orders` endpoint costs.
The V2 endpoint costs are unchanged.

Switch to the V2 event-order endpoints to keep full write rate-limit access
for these workflows:

* [Create Order (V2)](https://docs.kalshi.com/api-reference/orders/create-order-v2.md)
* [Cancel Order (V2)](https://docs.kalshi.com/api-reference/orders/cancel-order-v2.md)
* [Amend Order (V2)](https://docs.kalshi.com/api-reference/orders/amend-order-v2.md)
* [Decrease Order (V2)](https://docs.kalshi.com/api-reference/orders/decrease-order-v2.md)
* [Batch Create Orders (V2)](https://docs.kalshi.com/api-reference/orders/batch-create-orders-v2.md)
* [Batch Cancel Orders (V2)](https://docs.kalshi.com/api-reference/orders/batch-cancel-orders-v2.md)

**Affected endpoints:**

* `POST /trade-api/v2/portfolio/orders` - cost `50` to `100`
* `DELETE /trade-api/v2/portfolio/orders/{order_id}` - cost `10` to `20`
* `POST /trade-api/v2/portfolio/orders/{order_id}/amend` - cost `50` to `100`
* `POST /trade-api/v2/portfolio/orders/{order_id}/decrease` - cost `50` to `100`
* `POST /trade-api/v2/portfolio/orders/batched` - cost `50` to `100`
* `DELETE /trade-api/v2/portfolio/orders/batched` - cost `10` to `20`

**June 4, 2026**

When a post-only order would cross the book, the `last_update_reason` field is
now reported as `PostOnlyCrossCancel` instead of `Decrease`.

**Affected surfaces:**

* `GET /portfolio/orders`
* `GET /portfolio/order/{orderId}`
* `orderbook_delta` WebSocket channel

**June 4, 2026**

**FIX API v1.0.31**

* ExecutionReports (35=8) for post-only orders canceled because they would cross now carry a Text (58) reason of `POST_ONLY_CROSS`

**June 4, 2026**

**FIX API v1.0.30**

* Starting Thursday, June 4, 2026, the FIX API ExecutionReport (35=8) rejection Text (58) distinguishes rejects where the order's outcome is unconfirmed from rejects where the order was definitely not applied
  * `EXCHANGE_UNAVAILABLE` now means the gateway could not confirm whether the order was applied (the exchange was unreachable, the request timed out, or it was interrupted after the order may have been accepted). Reconcile the order's state, or retry with the same ClOrdID
  * `INTERNAL_ERROR` is a new value for a reject from a healthy exchange that could not be mapped to a specific reason. The order was not applied, so it is safe to fix and resubmit
  * Previously both cases returned `EXCHANGE_UNAVAILABLE`

**June 2, 2026**

API keys can now use `write::transfer` to grant access only to
transfer-scoped write endpoints without granting the broad `write` parent
scope. Parent scopes still grant broad access, so `write` continues to grant
all write endpoint groups, including transfer-scoped writes.

**June 1, 2026**

Legacy `/portfolio/orders` mutation and batch endpoint rate-limit token costs
will be 5x the corresponding V2 `/portfolio/events/orders` endpoint costs.
The V2 endpoint costs are unchanged.

**Affected endpoints:**

* `POST /trade-api/v2/portfolio/orders` - cost `15` to `50`
* `DELETE /trade-api/v2/portfolio/orders/{order_id}` - cost `3` to `10`
* `POST /trade-api/v2/portfolio/orders/{order_id}/amend` - cost `15` to `50`
* `POST /trade-api/v2/portfolio/orders/{order_id}/decrease` - cost `15` to `50`
* `POST /trade-api/v2/portfolio/orders/batched` - cost `15` to `50`
* `DELETE /trade-api/v2/portfolio/orders/batched` - cost `3` to `10`

**May 29, 2026**

Public V2 trade responses now include `is_block_trade`, which identifies
trades matched off-book as block trades. The same endpoints now support an
optional `is_block_trade` query parameter; omit it to return all trades, set
it to `true` for only block trades, or set it to `false` for only non-block
trades.

**Affected endpoints:**

* `GET /trade-api/v2/markets/trades`
* `GET /trade-api/v2/historical/trades`

**May 29, 2026**

**FIX API v1.0.29**

* Added market lifecycle support on the `KalshiMD` session via Security Status messages
  * `SecurityStatusRequest` (35=e) subscribes (`263=1`) or unsubscribes (`263=2`) a single `Symbol<55>`
  * `SecurityStatus` (35=f) streams `SecurityTradingStatus<326>` changes: `3`=resume (activated), `2`=trading halt, `100`=Kalshi determined, `101`=Kalshi settled
  * Changes-only: no initial snapshot is sent on subscribe
  * For more info see [Market Data](https://docs.kalshi.com/fix/market-data.md)

**May 28, 2026**

Starting Thursday, May 28, 2026, `GET /portfolio/balance` returns `balance_dollars`, the member's available balance as a fixed-point dollar string, alongside the existing integer-cent `balance` field. This precision change applies only to direct members of the exchange: direct member balances are aligned to centi-cent (`$0.0001`, or `0.01c`) precision. The legacy `balance` field truncates any sub-cent amount, so use `balance_dollars` for exact values.

See [Fee Rounding](https://docs.kalshi.com/getting_started/fee_rounding.md) for balance alignment and rounding mechanics.

**May 28, 2026**

**FIX API v1.0.28**

* Added market data support on the dedicated `KalshiMD` session
  * Subscriptions are identified by `Symbol<55>`
  * `MarketDataRequest` (35=V) requests order book snapshots (`263=0`) or snapshot-plus-updates subscriptions (`263=1`); cancel with `263=2` (symbols in `55`, or none to cancel all)
  * `MarketDataSnapshotFullRefresh` (35=W) returns the full aggregated book; `MarketDataIncrementalRefresh` (35=X) streams subsequent level changes
  * `MarketDataRequestReject` (35=Y) is sent when a request cannot be accepted
  * For more info see [Market Data](https://docs.kalshi.com/fix/market-data.md)

**May 28, 2026**

**FIX API v1.0.27**

* Starting Thursday, May 28, 2026, direct member BALANCE collateral changes on ExecutionReport (35=8) may be emitted with four decimal places

**May 25, 2026**

Effective Monday, May 25, 2026, rate-limit token costs for legacy
`/portfolio/orders` mutation and batch endpoints are increased. The V2
`/portfolio/events/orders` endpoints are unchanged.

**Affected endpoints:**

* `POST /trade-api/v2/portfolio/orders` - cost `10` to `15`
* `DELETE /trade-api/v2/portfolio/orders/{order_id}` - cost `2` to `3`
* `POST /trade-api/v2/portfolio/orders/{order_id}/amend` - cost `10` to `15`
* `POST /trade-api/v2/portfolio/orders/{order_id}/decrease` - cost `10` to `15`
* `POST /trade-api/v2/portfolio/orders/batched` - cost `10` to `15`
* `DELETE /trade-api/v2/portfolio/orders/batched` - cost `2` to `3`

**May 21, 2026**

In certain uncommon cases, responses from `DELETE /trade-api/v2/portfolio/events/orders/{order_id}` and `POST /trade-api/v2/portfolio/events/orders/{order_id}/amend` do not describe the order that was cancelled or amended — the `order_id`, `client_order_id`, and quantity fields (`reduced_by_centicount`, `remaining_centicount`, fill fields) in the response may not correspond to your request. The cancel or amend itself executes correctly against the intended order; only the response body is affected. Downstream order and position state are correct.

As a result, the previously announced rate-limit cost bump on the legacy `/portfolio/orders*` endpoints is delayed until May 21.

**Affected endpoints:**

* `DELETE /trade-api/v2/portfolio/events/orders/{order_id}`
* `POST /trade-api/v2/portfolio/events/orders/{order_id}/amend`

**May 18, 2026**

**FIX API v1.0.26**

* Added `SplitCollateralReturn` (21027) Logon flag
  * With Logon flag `21027=Y`, Execution Reports with `ExecType=Trade` include two new tags:
    * `SingleMarketCollateralReturn` (21030): collateral freed from reducing/closing a position in a single market
    * `RangedMarketCollateralReturn` (21031): collateral freed from MECNET/DIRECNET netting across a market group
  * Both values are in dollars and only present when non-zero
  * These are informational subsets of the existing BALANCE collateral change — they describe components within the total balance delta
  * Without `21027`, Execution Reports remain unchanged (existing behavior)

**May 12, 2026**

`POST /trade-api/v2/portfolio/events/orders/{order_id}/decrease` now
accepts `reduce_by` (fixed-point contract count) in addition to
`reduce_to`. Exactly one of the two must be provided.

**May 12, 2026**

Subaccount creation now supported for all direct members with advanced API access.

**May 12, 2026**

The WebSocket docs now include the current public error code list with each
code's name, message, description, and user-error classification.

WebSocket error code `25` is now returned as `Subscription buffer overflow`
when a subscription's event buffer overflows during a message burst. When this
happens, subscribe to a smaller subset of data, or ensure that your connection
read throughput is optimized.

See the [WebSocket error messages](https://docs.kalshi.com/websockets/websocket-connection.md#error-messages)
section for the full list.

**May 11, 2026**

Cancelled quotes are now automatically deleted 14 days after cancellation. Previously, only quotes associated with closed RFQs were cleaned up. This applies to all cancelled quotes regardless of their parent RFQ status.

Affected endpoint: `GET /communications/quotes`.

**May 11, 2026**

`GET /trade-api/v2/margin/fee_tiers` now returns `maker_fee_rates` and
`taker_fee_rates`. Each is a map from market ticker to the fee rate as
a decimal fraction of notional (e.g. `0.0008` = 0.08% = 8 bps). Compute
the expected fee directly as `notional * rate`.

The previous `maker_fee_tiers` and `taker_fee_tiers` tier-name maps have
been removed from the response.

**Affected endpoints:**

* `GET /trade-api/v2/margin/fee_tiers`

**May 11, 2026**

The `metadata_updated` event on the `market_lifecycle_v2` WebSocket channel
now includes `yes_sub_title` as a top-level field when a market's yes
subtitle changes.

**Affected channels:**

* `market_lifecycle_v2`

**May 8, 2026**

**FIX API v1.0.25**

* BidSize (134) and OfferSize (135) conditionally offered on QuoteStatusReport (35=AI).

**May 7, 2026**

`CreateOrderGroup` now returns `subaccount`, the subaccount number that owns the created order group. The value is `0` for the primary account and `1-63` for subaccounts.

Affected endpoint: `POST /portfolio/order_groups/create`.

**May 7, 2026**

Added `rfq_user_filter` to `GetQuotes` for filtering by quotes in response to RFQs created by the authenticated user.

Affected endpoint: `GET /communications/quotes`.

**May 7, 2026**

**FIX API v1.0.24**

* OrderGroupResponse (UOH) now echoes AllocAccount (tag 79), with `79=0` for the primary account and `79=1-63` for subaccounts

**May 6, 2026**

Order, Fill, and Trade responses now include two new normalized direction
fields. Each carries the full directional bit on its own — combining
`action` with `side` is no longer required to know what the user is
positioned for. The two fields encode the same bit in two vocabularies:
`bid` is equivalent to `yes`, `ask` is equivalent to `no`.

* `outcome_side` (`yes` | `no`) — the outcome the user profits from.
  Buy-yes and sell-no produce `yes`; buy-no and sell-yes produce `no`.
* `book_side` (`bid` | `ask`) — same bit in book vocabulary.

Affected REST responses (`svc-api2`):

* `Order` (GetOrders, GetOrder, GetHistoricalOrders, and order-write responses)
* `Fill` (GetFills, GetFillsHistorical)
* `Trade` (public) — fields are named `taker_outcome_side` and `taker_book_side` to match the existing `taker_side`

Affected WebSocket channels (`apiexternal-ws`):

* `user_orders`
* `fill`
* `trade` — `taker_outcome_side` and `taker_book_side`

`outcome_side` describes directional exposure only; it does not change
the order's price. An order at price `p` with `outcome_side=no` is
matched by an order at the same price `p` with `outcome_side=yes` —
both parties trade at the same price, just on opposite directions.

Existing `action`, `side`, `is_yes`, `purchased_side`, and `taker_side`
fields are now marked deprecated. `outcome_side` and `book_side` are
the canonical way to determine order/trade direction going forward.
The legacy fields **will not be removed before May 28, 2026** — please
migrate to the new fields when integrating against these endpoints.

See the [Order direction](https://docs.kalshi.com/getting_started/order_direction.md) reference
page for the full migration table and equivalence rules.

**May 7, 2026**

Added the dedicated external Trade API hosts to the docs and examples:

* Production REST: `https://external-api.kalshi.com/trade-api/v2`
* Production WebSocket: `wss://external-api-ws.kalshi.com/trade-api/ws/v2`
* Demo REST: `https://external-api.demo.kalshi.co/trade-api/v2`
* Demo WebSocket: `wss://external-api-ws.demo.kalshi.co/trade-api/ws/v2`

Existing shared hosts remain supported for compatibility. Request signing is unchanged: sign the full request path from the API root, without the hostname or query string.

**May 5, 2026**

The `market_lifecycle_v2` WebSocket channel now supports a new event type
`metadata_updated`. Initially this will only be triggered by a floor strike
update, but may expand to more fields in the future. The message contains the
updated `floor_strike` as a top-level field.

**Affected channels:**

* `market_lifecycle_v2`

**May 5, 2026**

Added `post_only` as an option when creating a quote.
If the quote is marked post-only, it will never take resting orders on the book or be subject to a taker fee: it will be automatically cancelled at the normal execution if it were to match with a resting order.

**May 5, 2026**

Added `GET /trade-api/v2/portfolio/deposits` and `GET /trade-api/v2/portfolio/withdrawals` endpoints.

* Query deposit/withdrawal history for the authenticated user
* Cursor-based pagination via `limit` and `cursor` parameters

**New endpoints:**

* `GET /trade-api/v2/portfolio/deposits`
* `GET /trade-api/v2/portfolio/withdrawals`

**May 5, 2026**

V2 order mutating endpoints now include a `ts_ms` field carrying the
matching engine's wall-clock timestamp at which the request was
processed, as Unix epoch milliseconds:

* `POST /trade-api/v2/portfolio/events/orders`
* `DELETE /trade-api/v2/portfolio/events/orders/{order_id}`
* `POST /trade-api/v2/portfolio/events/orders/{order_id}/decrease`
* `POST /trade-api/v2/portfolio/events/orders/{order_id}/amend`
* `POST /trade-api/v2/portfolio/events/orders/batched`
* `DELETE /trade-api/v2/portfolio/events/orders/batched`

The `order_group_updates` WebSocket channel payload now includes a
`ts_ms` field with the same matching-engine timestamp, matching the
pattern already used by `trades`, `fill`, `user_orders`, and
`orderbook_delta`.

**May 5, 2026**

**FIX API v1.0.23**

* Quote (35=S) now accepts `RestRemainder` (21015)
  * Set `21015=Y` to rest the quote remainder after execution
  * Omitting the tag or setting `21015=N` preserves the existing behavior

**May 1, 2026**

Added `user_filter=self` to filter RFQs and quotes by the authenticated user.
Existing creator user ID filters remain supported temporarily but are considered deprecated.

**Apr 30, 2026**

The deprecated `tick_size` field on Market response objects has been
deprecated since **Jan 5, 2026** and will be removed on **May 7, 2026**.

Use `price_level_structure` and `price_ranges[].step` to determine each
market's valid tick sizes.

**Affected responses:**

* Market response objects returned by REST API v2 endpoints

**Apr 30, 2026**

Beginning Apr 30, 2026, `GET /trade-api/v2/account/limits` returns a
nested object per bucket with `refill_rate` (tokens added per second)
and `bucket_capacity` (max tokens the bucket can hold). When the bucket
has no burst headroom, `bucket_capacity` equals `refill_rate` — i.e.
one second of budget.

```json theme={null}
{
  "usage_tier": "advanced",
  "read":  {"refill_rate": 200, "bucket_capacity": 200},
  "write": {"refill_rate": 100, "bucket_capacity": 200}
}
```

See [Rate Limits and Tiers](https://docs.kalshi.com/getting_started/rate_limits.md) for budget
semantics.

**Affected endpoints:**

* `GET /trade-api/v2/account/limits`

**Apr 28, 2026**

**FIX API v1.0.22**

* Added `AlwaysEmitNewBeforeTrade` (21026) Logon flag
  * With Logon flag `21026=Y`, the gateway always emits a standalone `New<0>` execution report before any `Trade<F>` report, even when an order takes liquidity in the same matching cycle as its placement
  * Without `21026`, the New ack continues to be folded into the first Trade report when both events arrive in the same batch (existing behavior)
  * Useful for clients whose state machines require an explicit `39=0` ack before they can issue replaces against the order

**Apr 22, 2026**

Added a public endpoint to inspect the routes whose configured token
cost differs from the default 10-token cost.

The response includes `default_cost` for context and lists only the
endpoints that do not use that default cost.

**Affected endpoints:**

* `GET /trade-api/v2/account/endpoint_costs`

**Apr 23, 2026**

Write endpoints now allow brief bursts above your per-second budget — when
your client is running below its steady rate, the unused capacity
accumulates and can be spent in a single pulse. See
[Rate Limits and Tiers](https://docs.kalshi.com/getting_started/rate_limits.md) for details.

**Apr 22, 2026**

**New endpoints:**

* `POST /trade-api/v2/portfolio/events/orders` — create
* `DELETE /trade-api/v2/portfolio/events/orders/{order_id}` — cancel
* `POST /trade-api/v2/portfolio/events/orders/{order_id}/amend` — amend
* `POST /trade-api/v2/portfolio/events/orders/{order_id}/decrease` — decrease
* `POST /trade-api/v2/portfolio/events/orders/batched` — batch create
* `DELETE /trade-api/v2/portfolio/events/orders/batched` — batch cancel

**We recommend all clients switch over.** The existing `/portfolio/orders*` endpoints will be marked deprecated no earlier than **May 21, 2026**. Rate-limit costs on the legacy `/portfolio/orders*` endpoints may also increase starting **May 14, 2026** — migrate to the V2 endpoints to avoid disruption.

**Apr 23, 2026**

Rolling out a new token-cost rate-limit system with separate read and write
budgets and a new **Paragon** tier. All existing tiers get at least as much
headroom as before and no client changes are required. See
[Rate Limits and Tiers](https://docs.kalshi.com/getting_started/rate_limits.md) for full details.

In the coming weeks, single-query read endpoints will be priced below
the default cost.

**Apr 20, 2026**

Added `get_snapshot` action to `update_subscription` on the `orderbook_delta` WebSocket channel.

Sends an `orderbook_snapshot` response for the requested markets without adding them to the subscription or affecting the existing delta stream.

```json theme={null}
{
  "cmd": "update_subscription",
  "params": {
    "sids": [456],
    "market_tickers": ["MARKET-1", "MARKET-2"],
    "action": "get_snapshot"
  }
}
```

Only `market_tickers` is supported (not `market_ticker`, `market_id`, or `market_ids`).

**Affected channel:**

* `orderbook_delta`

**Apr 20, 2026**

**FIX API v1.0.21**

* OrderGroupRequest (UOG) now accepts AllocAccount (tag 79) to scope the operation to a subaccount
  * Applies to all five actions: Create, Reset, Delete, Trigger, Update
  * Omit or set `79=0` to operate on the primary account
  * An OrderGroupID created under one subaccount cannot be managed without the matching AllocAccount on the follow-up request
* OrderGroupResponse (UOH) now echoes OrderGroupContractsLimit (tag 20132) on Create and Update responses

**Apr 17, 2026**

The `fractional_trading_enabled` field on `Market` and `EventChildMarket` responses is deprecated. It no longer carries information:

* `Market` and `EventChildMarket` responses now support fractional trading unconditionally — the field is always `true`.

The `fractional_trading_updated` event on the `market_lifecycle_v2` WebSocket channel is removed, since the underlying state can no longer change.

The `fractional_trading_enabled` field will be removed in a future release after a separate pre-announcement that includes the exact removal date. Clients relying on this field should stop reading it; treat every active market returned by these responses as fractional.

**Apr 16, 2026**

Added `occurrence_datetime` to API v2 market responses.

This field returns the recorded datetime when the underlying event occurred, when that value is available.

**Affected endpoints:**

* `GET /trade-api/v2/markets`
* `GET /trade-api/v2/markets/:ticker`
* `GET /trade-api/v2/events`
* `GET /trade-api/v2/events/:event_ticker`

**Apr 15, 2026**

Added new millisecond Unix timestamp fields to non-margin WebSocket messages while keeping the existing seconds and RFC3339 timestamp fields unchanged for now.

```diff theme={null}
+ ticker.ts_ms
+ trade.ts_ms
+ fill.ts_ms
+ orderbook_delta.ts_ms
+ user_order.created_ts_ms
+ user_order.last_updated_ts_ms
+ user_order.expiration_ts_ms
```

The older timestamp fields are now deprecated in the AsyncAPI documentation:

```diff theme={null}
- ticker.ts
- ticker.time
- trade.ts
- fill.ts
- orderbook_delta.ts
- user_order.created_time
- user_order.last_update_time
- user_order.expiration_time
```

These deprecated fields will be removed in a future API version only after a separate pre-announcement that includes the exact removal date.

**Affected WebSocket channels:**

* `ticker`: added `ts_ms`
* `trade`: added `ts_ms`
* `fill`: added `ts_ms`
* `orderbook_delta`: added optional `ts_ms`
* `user_order`: added `created_ts_ms`, `last_updated_ts_ms`, and `expiration_ts_ms`

**Apr 10, 2026**

Added `series_ticker` filtering to `GET /trade-api/v2/historical/markets`.

This filter follows the existing historical markets behavior and is mutually exclusive with the other primary historical filters (`tickers`, `event_ticker`, and `mve_filter`).

**Affected endpoints:**

* `GET /trade-api/v2/historical/markets`

**Mar 30, 2026**

Removed `client_order_id` from `GET /portfolio/fills` and `GET /portfolio/fills/historical` responses.

**Affected endpoints:**

* `GET /trade-api/v2/portfolio/fills`
* `GET /trade-api/v2/portfolio/fills/historical`

**Mar 30, 2026**

Added `GET /trade-api/v2/markets/orderbooks` endpoint.

* Accepts a list of market tickers via `tickers` query parameter (up to 100)
* Returns one orderbook per requested ticker

**Affected endpoints:**

* `GET /trade-api/v2/markets/orderbooks`

**Mar 25, 2026**

**Effective April 2, 2026**

This release removes the last remaining legacy fields:

* Removed `yes_total_cost` and `no_total_cost` (integer cents) from `GET /portfolio/settlements`. Use `yes_total_cost_dollars` and `no_total_cost_dollars`.
* Removed `yes_price_fixed` and `no_price_fixed` (string aliases) from `GET /portfolio/fills`. Use `yes_price_dollars` and `no_price_dollars`.
* Removed `position_cost`, `realized_pnl`, `fees_paid`, and `position_fee_cost` (integer centi-cents) from the `market_positions` WebSocket channel. Use the `_dollars` equivalents.

**Mar 26, 2026**

* The `subaccount` field is now returned on **WebSocket** `quote_accepted` and `quote_executed` messages when the quote or RFQ was placed from a subaccount.
* The **REST** `Quote` object now includes `creator_subaccount` and `rfq_creator_subaccount` fields, visible to the respective party.

**Mar 25, 2026**

Fixed `GET /markets` and `GET /markets/{ticker}` so `custom_strike["Multivariate Event Ticker"]` returns the actual multivariate event ticker instead of the MVE collection ticker.

**Mar 19, 2026**

Added a new `multivariate_market_lifecycle` WebSocket channel for multivariate event (MVE) markets.

This channel emits MVE lifecycle messages for:

* `created`
* `activated`
* `deactivated`
* `close_date_updated`
* `determined`
* `settled`

The existing `market_lifecycle_v2` channel continues to exclude `KXMVE`-prefixed tickers.

**Affected channels:**

* `multivariate_market_lifecycle`
* `market_lifecycle_v2`

**Mar 20, 2026**

* `Trade.created_time` and `MarketPosition.last_updated_ts` are now required in the OpenAPI contract.
* Deprecated compatibility fields on `Market` and `Settlement` remain available, but are no longer marked as required.
* Fixed schema inconsistencies where `Trade.price` and `EventPosition.resting_orders_count` were listed as required without defined properties.
* Added semantic deprecation markers for deprecated fields such as `EventData.category` and `MarketPosition.resting_orders_count`.

**Mar 12, 2026**

Two new event types added to the `market_lifecycle_v2` WebSocket channel:

* **`fractional_trading_updated`**: emitted when a market's fractional trading setting is changed. Includes `fractional_trading_enabled` (boolean).
* **`price_level_structure_updated`**: emitted when a market's price level structure is changed. Includes `price_level_structure` (string, e.g. `"linear_cent"`, `"deci_cent"`, `"tapered_deci_cent"`).

Additionally, the `created` event now includes `fractional_trading_enabled` and `price_level_structure` fields.

**Affected channel:**

* `market_lifecycle_v2`

**Mar 11, 2026**

When pulling quotes, two new fields return the computed quote size (measured in contracts) derived from the specified prices and the requested notional size in the RFQ.

**Mar 11, 2026**

* The following legacy fields are temporarily restored to allow additional migration time. Their `_dollars` equivalents remain the recommended fields:
  * `market_positions` WebSocket: `position_cost`, `realized_pnl`, `fees_paid`, `position_fee_cost`
  * `GET /portfolio/settlements`: `yes_total_cost`, `no_total_cost`
* `yes_bid_size_fp` and `yes_ask_size_fp` are now correctly populated on nested market responses (`GET /events/{ticker}`).

**Mar 10, 2026**

* `Fill` responses now expose `yes_price_dollars` and `no_price_dollars` to align with the API-wide `_dollars` naming convention. Legacy `yes_price_fixed` and `no_price_fixed` remain available for now but are deprecated.
* `GET /portfolio/settlements` now exposes `yes_total_cost_dollars` and `no_total_cost_dollars` in fixed-point dollars.
* Legacy settlement cent fields `yes_total_cost` and `no_total_cost` remain available for now because these `_dollars` fields were added late in the fixed-point migration, but clients are recommended to migrate now.

See [Fixed-Point Migration](https://docs.kalshi.com/getting_started/fixed_point_migration.md) for the recommended field mappings.

**Mar 8, 2026**

* Legacy integer count fields (with `_fp` equivalents) and integer cents price fields (with `_dollars` equivalents) will be **removed** from all REST and WebSocket response payloads on **March 12, 2026**
* Fractional trading will be enabled on 10 additional markets on **March 12**
* Subpenny pricing goes live on 2 markets on **March 9**: `KXGREENLAND-29` (deci\_cent) and `KXGDPNOM-RUS26` (tapered\_deci\_cent)

See [Fixed-Point Migration](https://docs.kalshi.com/getting_started/fixed_point_migration.md) for details.

**Mar 7, 2026**

Selected portfolio response `_dollars` fields now emit up to `6` decimal places, using micro\_cent source values from upstream portfolio protos.

**Affected endpoints:**

* `GET /portfolio/orders`
* `GET /portfolio/orders/{order_id}`
* `GET /portfolio/fills`
* `GET /portfolio/positions`

**Mar 6, 2026**

Added `GET /historical/trades` — a public endpoint for querying all trades archived to the historical database. Supports the same filters as `GET /markets/trades`.

Use this endpoint for trades that occurred before the `trades_created_ts` cutoff returned by `GET /historical/cutoff`. See [Historical Data](https://docs.kalshi.com/getting_started/historical_data.md) for details.

**Mar 5, 2026**

* Added `is_yes` (boolean) to the `user_orders` WebSocket channel
* `side` (string `"yes"`/`"no"`) remains available for compatibility

**Mar 3, 2026**

* Legacy integer count fields (with `_fp` equivalents) and integer cents price fields (with `_dollars` equivalents) will be removed on **March 12, 2026**
* Fractional trading will roll out per-market starting the week of **March 9, 2026**; check `fractional_trading_enabled` on Market responses
* On fractional-enabled markets, legacy integer fields may be truncated; migrate to `_fp` and `_dollars` to avoid data loss

Docs: [Fixed-Point Migration](https://docs.kalshi.com/getting_started/fixed_point_migration.md) and [Fee Rounding](https://docs.kalshi.com/getting_started/fee_rounding.md).

**Mar 1, 2026**

**FIX API v1.0.20**

* Added `OrderExpiryCancel` support for expired status mapping in execution reports
  * With Logon flag `21012=Y`, both `CloseCancel` and `OrderExpiryCancel` emit `ExecType(150)=C` and `OrdStatus(39)=C`
  * Without `21012`, behavior remains `Canceled<4>` for compatibility

**Feb 27, 2026**

**FIX API v1.0.19**

* SettlementPrice (730) precision extended in MarketSettlementReport
  * SettlementPrice will continue to be in cents but may have up to two decimal places (e.g. `30.60` instead of `30`)
  * This enables sub-cent settlement values to be represented without truncation
* MiscFeeAmt (137) now reports actual settlement fees in MarketSettlementReport
  * Previously hardcoded to zero; now reflects the real settlement fee for each position

**Feb 24, 2026**

Market responses now include:

* `yes_bid_size_fp`: total contract size of orders to buy yes at the best bid price
* `yes_ask_size_fp`: total contract size of orders to sell yes at the best ask price

Affected endpoints:

* `GET /markets`
* `GET /markets/{ticker}`

**Feb 23, 2026**

New endpoints for managing netting settings on individual subaccounts:

* **`GET /portfolio/subaccounts/netting`**: returns the netting enabled status for all subaccounts
* **`PUT /portfolio/subaccounts/netting`**: updates the netting enabled status for a specific subaccount (pass `subaccount_number` and `enabled` in the request body)

Use `subaccount_number=0` for the primary account or `1`–`63` for numbered subaccounts. New subaccounts inherit the primary account's netting setting at creation time.

**Feb 21, 2026**

Fractional share trading is now available for testing in the demo environment on the following markets:

* `KXUCL-26-ARS`
* `KXUCL-26-AJA`

Legacy fields will be deprecated on `March 5, 2026`:

* Integer count fields with an `_fp` equivalent will no longer be returned. See [Fixed-Point Contracts](https://docs.kalshi.com/getting_started/fixed_point_contracts.md) for migration details.
* Integer cents price fields (e.g., `yes_bid`, `no_ask`, `last_price`) will no longer be returned. Their `_dollars` equivalents are already available. See [Subpenny Pricing](https://docs.kalshi.com/getting_started/subpenny_pricing.md) for details.

More information will be forthcoming on how fee rounding works with fractional contracts.

**Feb 19, 2026**

The `market_lifecycle_v2` WebSocket channel now includes a `settlement_value` field (fixed-point dollar string) on `market_determined` events, indicating the settlement price of the market.

Expected release date: `February 26, 2026`

**Feb 17, 2026**

`GET /portfolio/balance` now accepts an optional `subaccount` query parameter, consistent with other portfolio endpoints (orders, fills, positions, settlements).

* **Omitted or `subaccount=0`**: returns balance and portfolio value for the primary account (default)
* **`subaccount=N`**: returns balance and portfolio value for that specific subaccount

**Feb 13, 2026**

The `liquidity` and `liquidity_dollars` fields on Market responses are deprecated and will return 0.

Affected endpoints:

* `GET /markets`
* `GET /markets/{ticker}`
* `GET /events`
* `GET /events/{ticker}`
* `GET /events/multivariate`

**Feb 16, 2026**

The deprecation timeline for non fixed-point count fields has been pushed back.
Fields that have a `_fp` equivalent will continue to be returned via API until at least `February 26, 2026`.

See [Fixed-Point Contracts](https://docs.kalshi.com/getting_started/fixed_point_contracts.md) for updated migration details.

**Feb 19, 2026**

Kalshi now partitions exchange data into **live** and **historical** tiers. Historical data must be accessed via the new historical API endpoints. The `GET /historical/cutoff` endpoint returns the cutoff timestamps that define this boundary.

**Cutoff timestamps and what they mean:**

* `market_settled_ts` — partitioned by **market settlement time**. Markets and their candlesticks that settled before this timestamp are only available via `GET /historical/markets` and `GET /historical/markets/{ticker}/candlesticks`.
* `trades_created_ts` — partitioned by **trade fill time**. Fills that occurred before this timestamp are only available via `GET /historical/fills`.
* `orders_updated_ts` — partitioned by **order cancellation or execution time**. Orders canceled or fully executed before this timestamp are only available via `GET /historical/orders`. **Resting (active) orders are unaffected** and always appear in `GET /portfolio/orders`.

**New endpoints:**

* `GET /historical/cutoff` — returns the market, trade, and order cutoff timestamps
* `GET /historical/markets` — settled markets older than the cutoff
* `GET /historical/markets/{ticker}` — single historical market by ticker
* `GET /historical/markets/{ticker}/candlesticks` — candlestick data for historical markets
* `GET /historical/fills` — trade fills older than the cutoff
* `GET /historical/orders` — canceled/executed orders older than the cutoff

**Impacted live endpoints:**

* `GET /markets`, `GET /markets/{ticker}` — settled markets older than `market_settled_ts` will not appear
* `GET /events` with `with_nested_markets=true` — nested markets older than `market_settled_ts` will not be included
* `GET /series/{series_ticker}/markets/{ticker}/candlesticks`, `GET /markets/candlesticks` — candlestick data is tied to the market; historical markets' candlesticks must be fetched from `GET /historical/markets/{ticker}/candlesticks`
* `GET /markets/trades`, `GET /portfolio/fills` — fills older than `trades_created_ts` will not appear
* `GET /portfolio/orders` — completed/canceled orders older than `orders_updated_ts` will not appear (resting orders are unaffected)

**Feb 12, 2026**

**FIX API v1.0.18**

* Execution report precision extended for fractional shares
  * On qty fields, Kalshi will return at least a scale of 2 instead of 0.
  * E.g. on a trade which executes for 10 contracts, Kalshi will return `CumQty: 14=10.00` as opposed to `14=10`
  * Despite the change in precision, the numerical value will remain unchanged for now because fractional trading is not yet enabled on any market.
  * Affected fields: `LastQty`, `CumQty`, `LeavesQty`

**Feb 11, 2026**

`POST /portfolio/orders` removed `type`; `type=market` is no longer offered.

**Feb 12, 2026**

The `market_lifecycle_v2` WebSocket channel no longer emits lifecycle messages for multivariate event (MVE) markets and events.
All events and markets with `KXMVE` ticker prefix are now filtered from all lifecycle message types on this channel.

**Affected channel:**

* `market_lifecycle_v2`

**Feb 12, 2026**

The `ticker_v2` WebSocket channel has been removed. This was an undocumented experimental channel
intended as a v2 iteration of the ticker channel but was rolled back due to user feedback.

Users should continue using the standard `ticker` channel for real-time market updates, which includes
top-of-book prices, sizes, and last trade information.

**Removed channel:**

* `ticker_v2`

**Feb 11, 2026**

* `ticker` channel now provides high precision `time` field.
* `skip_ticker_ack` subscription-level flag supports skipping market tickers sent in the OK message following a channel update.

**Feb 11, 2026**

Market response payloads now include `fractional_trading_enabled` consistently across event and market data surfaces.

**Affected endpoints:**

* `GET /events`
* `GET /events/{event_ticker}`
* `GET /markets`
* `GET /markets/{ticker}`

**Feb 5, 2026**

The `GET /incentive_programs` endpoint now returns a `market_id` field containing the market's unique identifier for each incentive program.

**Affected endpoint:**

* `GET /incentive_programs`

**Feb 3, 2026**

Added `user_orders` WebSocket channel to stream real-time order updates (created, updated, canceled, executed)
for the authenticated user. Supports optional `market_tickers` filter and dynamic
`update_subscription` commands to add or remove markets.

**New channel:**

* `user_orders`

**Feb 3, 2026**

`GET /portfolio/order_groups` and `GET /portfolio/order_groups/{order_group_id}` now accept an optional `subaccount` query parameter.
When provided, results are filtered to that specific subaccount.
When omitted, results are returned across all subaccounts.

**Affected endpoints:**

* `GET /portfolio/order_groups`
* `GET /portfolio/order_groups/{order_group_id}`

**Feb 2, 2026**

The `POST /communications/rfqs` endpoint now accepts an optional `subaccount` parameter to create RFQs on behalf of a subaccount.
The `GET /communications/rfqs` endpoint now accepts an optional `subaccount` query parameter to filter RFQs by subaccount.

**Affected endpoints:**

* `POST /communications/rfqs`
* `GET /communications/rfqs`

**Jan 30, 2026**

Order queue position returns `queue_position_fp` representing the quantity of shares preceeeding the given order.
Note: the new field is 0-indexed, e.g. the first order in the queue returns `0.00`.

Affected endpoints:

* `GET /portfolio/orders/queue_positions`
* `GET /portfolio/orders/{order_id}/queue_position`

**Feb 12, 2026**

The `ticker` and `margin_ticker` WebSocket channels now include top-of-book sizes and last trade size:

* `yes_bid_size_fp` / `bid_size_fp` — number of contracts at the best bid price
* `yes_ask_size_fp` / `ask_size_fp` — number of contracts at the best ask price
* `last_trade_size_fp` — number of contracts in the most recent trade

Size changes (even without price changes) now trigger ticker updates. All size fields are fixed-point strings supporting fractional contracts.

**Affected channels:**

* `ticker`
* `margin_ticker`

**Jan 29, 2026**

Order responses now include `subaccount_number` (0 for primary, 1-63 for subaccounts) for direct users.

**Affected endpoints:**

* `GET /portfolio/orders`
* `GET /portfolio/orders/{order_id}`

**Jan 29, 2026**

The `subaccount` query parameter behavior has been updated for orders, fills, and settlements.
When `subaccount` is omitted, results are returned across all subaccounts for the authenticated direct member.
When `subaccount` is provided (including `0` for primary), results are filtered to that specific subaccount.

**Affected endpoints:**

* `GET /portfolio/orders`
* `GET /portfolio/fills`
* `GET /portfolio/settlements`

**Jan 29, 2026**

See [Fixed-Point Contracts](https://docs.kalshi.com/getting_started/fixed_point_contracts.md) for updated migration details.

**Jan 29, 2026**

Fill WebSocket messages now include `fee_cost` as a fixed-point dollars string.

**Affected channel:**

* `fill`

**Jan 28, 2026**

The following endpoints now accept an optional `subaccount` parameter:

**Order operations:**

* `DELETE /portfolio/orders/{order_id}` - Cancel order
* `POST /portfolio/orders/{order_id}/amend` - Amend order
* `POST /portfolio/orders/{order_id}/decrease` - Decrease order

**Order group operations:**

* `POST /portfolio/order_groups` - Create order group
* `PUT /portfolio/order_groups/{order_group_id}/limit` - Update order group limit
* `PUT /portfolio/order_groups/{order_group_id}/trigger` - Trigger order group
* `DELETE /portfolio/order_groups/{order_group_id}` - Delete order group

**Jan 28, 2026**

Batch cancel now supports per-order subaccounts while remaining backwards compatible with the existing `ids` payload.

**Batch cancel:**

* `POST /portfolio/orders/batched/cancel`
* New request shape: `orders: [{ order_id, subaccount? }]` (subaccount defaults to `0`)
* Legacy `ids` array is still accepted and maps to subaccount `0`

**Jan 28, 2026**

Added `target_cost_dollars` (and `rfq_target_cost_dollars` on quotes) as a fixed-point dollar string
to RFQ and Quote responses. The `CreateRFQ` endpoint now accepts `target_cost_dollars` as an alternative
to `target_cost_centi_cents`.

The `target_cost_centi_cents` and `rfq_target_cost_centi_cents` fields are now deprecated.

**Affected endpoints:**

* `POST /communications/rfqs`
* `GET /communications/rfqs`
* `GET /communications/rfqs/{rfq_id}`
* `GET /communications/quotes`
* `GET /communications/quotes/{quote_id}`

**Jan 27, 2026**

The subaccount balance field will be represented as a fixed-point dollars string instead of
a centicent integer.

**Affected endpoint:**

* `GET /portfolio/subaccounts/balances`

**Jan 27, 2026**

The exhange `fee_cost` will be made available on the Fills API starting `January 28, 2026`.

**Affected endpoint:**

* `GET /portfolio/fills`

**Jan 26, 2026**

Added more specific error codes for order validation failures. These replace the generic `invalid_order` response in certain cases:

**New error codes:**

* `invalid_order_size` - Order quantity is invalid
* `available_balance_too_low` - Insufficient available balance for the order
* `order_id_and_client_order_id_mismatch` - OrderID does not match ClOrdID on amend/cancel
* `order_side_mismatch` - Order side mismatch on amend/cancel
* `order_ticker_mismatch` - Market ticker mismatch on amend/cancel

**Affected endpoints:**

* `POST /portfolio/orders`
* `POST /portfolio/orders/{order_id}/amend`
* `DELETE /portfolio/orders/{order_id}`

**Jan 22, 2026**

The `POST /communications/quotes` endpoint now accepts an optional `subaccount` parameter to create quotes on behalf of a subaccount.

**Affected endpoint:**

* `POST /communications/quotes`

**Jan 22, 2026**

New endpoint which provides authorized user their api tier and corresponding read and write limits.

**New endpoint:**

* `GET /account/limits`

Release date: `January 28, 2026`

**Jan 22, 2026**

Added `order_group_updates` WebSocket channel to stream order group lifecycle updates
(created, triggered, reset, deleted, limit\_updated). Payloads include `contracts_limit_fp`
for created and limit\_updated events.

**New channel:**

* `order_group_updates`

Release date: `January 29, 2026`

**Jan 21, 2026**

The `client_order_id` and `updated_client_order_id` fields in amend order requests are now optional.

**Behavior changes:**

* You can now amend orders without providing `client_order_id` fields by using only the `order_id` from the URL path
* If you provide an `updated_client_order_id`, the order can be found by the exchange and the `client_order_id` updated just on `order_id` alone

**Affected endpoint:**

* `POST /trade-api/v2/portfolio/orders/{order_id}/amend`

**Example:**

```json theme={null}
{
  "ticker": "MARKET-TICKER",
  "side": "yes",
  "action": "buy",
  "count_fp": "50.00",
  "yes_price": 30
}
```

This will amend the order identified by `order_id` without requiring `client_order_id` fields.

Release date: `January 28, 2026`

**Jan 29, 2026**

Release date: `January 29, 2026`

**Jan 29, 2026**

Added an endpoint to update the contracts limit for an order group (rolling 15-second window). If the updated limit would immediately trigger the group, all orders in the group are canceled and the group is triggered.

**New endpoint:**

* `PUT /portfolio/order_groups/{order_group_id}/limit`

**Response updates:**

* `GET /portfolio/order_groups`
* `GET /portfolio/order_groups/{order_group_id}`

Both now include `contracts_limit` and `contracts_limit_fp`.

Release date: `January 29, 2026`

**Jan 22, 2026**

Added `*_fp` fixed-point contract count fields in the WebSocket AsyncAPI spec and examples
(orderbook, ticker, trades, fills, positions, communications). See the [WebSocket reference](https://docs.kalshi.com/websockets.md).

Release date: `January 22, 2026`

**Jan 21, 2026**

Added `updated_time` to Market responses and `min_updated_ts` filter to `GET /markets`, which filters for only markets updated later than the provided unix ts.

Affected endpoints:

* `GET /markets/{ticker}`
* `GET /markets`.

**Jan 20, 2026**

Currently, a market settled to a scalar result will return `""` in the `market_result` field.
Starting in the next release, this value will read `"scalar"` instead.

Affected endpoints:

* `GET /markets/{ticker}`
* `GET /markets`

Release date: `January 28, 2026`

**Jan 21, 2026**

Added manual trigger support for order groups.

**New endpoint:**

* `PUT /portfolio/order_groups/{order_group_id}/trigger`

Release date: `January 22, 2026`

**Jan 16, 2026**

Maker RFQ client order IDs now use the format `quote:<hash>:<quote_id>`, where `hash` is an
8-character hash segment and the maker's quote ID is added as a suffix.

Release date: `January 22, 2026`

**Jan 16, 2026**

Added `include_latest_before_start` parameter to the single market candlesticks endpoint for price continuity.

When set to `true`, prepends a synthetic candlestick that:

* Uses the close price from the most recent candlestick before `start_ts`
* Sets `previous_price` to enable continuous price charting

**Affected endpoint:**

* `GET /series/{series_ticker}/markets/{ticker}/candlesticks`

Release date: `January 22, 2026`

**Jan 15, 2026**

Added `*_fp` string fields for contract counts across REST API requests and responses.

**Example order response:**

```json theme={null}
{
  "count": 10,
  "count_fp": "10.00",
  "fill_count": 5,
  "fill_count_fp": "5.00"
}
```

See [Fixed-Point Contracts](https://docs.kalshi.com/getting_started/fixed_point_contracts.md) for migration details.

Release date: `Jan 22, 2026`

**Jan 13, 2026**

Settlement value on component legs are now reported when pulling MVEs.

Release date: `January 13, 2025`

**Jan 12, 2026**

Added sharding support to the `communications` WebSocket channel for high-throughput RFQ/quote consumers.

**New subscription parameters:**

* `shard_factor` (int): Number of shards to divide messages across (e.g., 4)
* `shard_key` (int): Which shard this connection receives (0 to shard\_factor-1)

Messages are sharded by `market_ticker` using consistent hashing. Clients can run multiple connections with different `shard_key` values to distribute load while ensuring complete coverage.

**Validation:**

* `shard_factor` must be > 0 when provided
* `shard_key` must be >= 0 and \< `shard_factor`
* `shard_key` requires `shard_factor` to be set

**Example subscription:**

```json theme={null}
{
  "id": 1,
  "cmd": "subscribe",
  "params": {
    "channels": ["communications"],
    "shard_factor": 4,
    "shard_key": 0
  }
}
```

**No breaking changes:** When these parameters are omitted, all messages are received as before. Existing integrations are unaffected.

**Jan 9, 2026**

New endpoints for managing subaccounts within a user's portfolio.

**New endpoints:**

* `POST /portfolio/subaccounts` - Create a new subaccount
* `GET /portfolio/subaccounts/balances` - Get balances for all subaccounts
* `POST /portfolio/subaccounts/transfer` - Transfer funds between subaccounts
* `GET /portfolio/subaccounts/transfers` - Get paginated history of subaccount transfers

**Note:** Transfers require a unique `client_transfer_id` for idempotency.

**Jan 9, 2026**

On `GET /markets`, responses may bear `is_provisional: true`, indicating that the market will be removed
from the API if it has no activity by settlement time.

Notes:

* Historical and existing markets are unaffected, this change only applies going forward.
* A market will never transition into the provisional state if it was not created as provisional.

Expected release date: `January 9, 2025`.

**Jan 6, 2026**

Added optional `volume` field to Series responses showing total contracts traded across all events in the series.

**Affected endpoints:**

* `GET /series` - Added `include_volume` query parameter (default: `false`)
* `GET /series/{series_ticker}` - Added `include_volume` query parameter (default: `false`)

When `include_volume=true`, the response includes the `volume` field with the total contracts traded.

Release date: `January 15, 2026`

**Jan 6, 2026**

Cent-denominated price fields will be removed from Market responses.

Affected endpoints:

* `GET /markets`
* `GET /markets/{ticker}`
* `GET /events`
* `GET /events/{ticker}`

Fields to be removed:

* `response_price_units`, `notional_value`, `yes_bid`, `yes_ask`, `no_bid`, `no_ask`, `last_price`, `previous_yes_bid`, `previous_yes_ask`, `previous_price`, `liquidity` → Use `*_dollars` equivalents (e.g., `yes_bid_dollars`)
* `tick_size` → Use `price_level_structure` and `price_ranges`

Release date: `January 15, 2026`

**Jan 5, 2026**

The deprecated fields `category` and `risk_limit_cents` will be removed from Market responses.

**Affected endpoints:**

* `GET /markets`
* `GET /markets/{ticker}`

Release date: `January 8, 2026`

**Dec 22, 2025**

Search endpoints now accept lowercase query parameters for improved flexibility and consistency.

Release date: `December 22, 2025`

**Dec 19, 2025**

Added `settlement_ts` field to `GET /markets` and `GET /markets/{ticker}` responses.

Release date: `December 25, 2025`

**Dec 16, 2025**

The `Market` response object now documents all possible `status` values: `initialized`, `inactive`, `active`, `closed`, `determined`, `disputed`, `amended`, `finalized`.

**Dec 13, 2025**

In `GET /markets`, markets that have been paused by an administrator will be available under new the `paused` status filter.

**Dec 11, 2025**

`GET /portfolio/settlements` will return each settled position's Event Ticker.
Release Date: `December 18, 2025`

**Dec 18, 2025**

API keys now support a `scopes` field. Valid scopes are `read` and `write`. Keys default to full access if not specified. All existing API keys will have both scopes.

Release date: `December 18, 2025`

**Dec 5, 2025**

`GET /portfolio/positions` will only return unsettled positions. For fetching settled market positions, switch to `GET /portfolio/settlements`.

Release date: December 11, 2025

**Dec 2, 2025**

Breaking Change: `GET /events` excludes multivariate events

Release date: December 4, 2025

**Dec 1, 2025**

Release date: `December 4, 2025`

**Dec 1, 2025**

`DELETE /portfolio/orders/batched` is now generally available. Advanced API access is no longer required. (The Nov 14th update only applied to `POST`.)

Release date: `December 4, 2025`

**Nov 30, 2025**

**FIX API v1.0.17**

* **BREAKING CHANGE**: Tag reorganization for improved compatibility
  * QuoteConfirmStatus now uses tag 21010 (currently supporting both 297 and 21010)
  * SkipPendingExecReports now uses tag 21011 (currently accepting both 21003 and 21011)
  * Tag 297 designated for standard QuoteStatus field
  * Tag 21003 designated for ResendEventCount field
  * Clients should update to use new tags; legacy support will be removed in future version

**Nov 30, 2025**

**FIX API v1.0.16**

* Added MaxExecutionCost (21009) NewOrderSingle flag.

**Nov 29, 2025**

`GET /live_data/{type}/milestone/{milestone_id}` and `GET /live_data/batch` now returns `milestone_id` in the response.

Release date: `December 4, 2025`

**Nov 23, 2025**

Updates to filtering in `GET /markets`

* Inactive markets during tradable hours will returned in the `open` selector.
* Inactive markets during tradable hours no longer appear in the `closed` selector.
* Restricting to a single status filter allowed per request (previously announced).

Release date: `November 27, 2025`

**Nov 21, 2025**

Subpenny fields `yes_bid_dollars` and `no_bid_dollars` available on the Get Quote API. Affected endpoints:

* `GET /communications/quotes`
* `GET /communications/quotes/{quote_id}`

**Nov 27, 2025**

Adds new endpoint `GET /markets/candlesticks`

Retrieve candlestick data for multiple markets in a single API call. Supports up to 10,000 candlesticks total across all requested markets.

Expected release: `November 27, 2025`

**Nov 21, 2025**

**Breaking changes to order expiration and immediate-or-cancel (IoC) handling:**

1. **Past expiration timestamps now rejected**: Orders with `expiration_ts` in the past will be rejected with error "Expiration timestamp must be in the future" instead of being automatically converted to IoC orders.

2. **IoC + expiration\_ts combination rejected**: Orders cannot specify both `time_in_force: "immediate_or_cancel"` and `expiration_ts`. This will be rejected at the API level with error "Cannot specify both immediate\_or\_cancel and expiration\_ts".

3. **IoC orders no longer support expiration**: The IoC order type is now independent and does not accept an expiration timestamp.

**Migration guide**: If you were previously using past `expiration_ts` values to indicate IoC behavior, you must now explicitly set `time_in_force: "immediate_or_cancel"` instead.

Expected release: `TBD`

**Nov 21, 2025**

**FIX API v1.0.15**

* Added PreserveOriginalOrderQty (21008) Logon flag to maintain original OrderQty across all execution reports

**Nov 20, 2025**

'Pending' is being removed from the status enum on orders

Expected release: `November 27, 2025`

**Nov 14, 2025**

`POST /portfolio/orders/batched` will now be generally available. Advanced API access is no longer a prerequisite.

Release date: `November 20, 2025`

**Nov 14, 2025**

Added `created_time` to `GET /markets` && `GET /market` responses.

Release date: `November 20, 2025`

**Nov 11, 2025**

Breaking changes planned to `GET /markets` endpoint for performance reasons:
Timestamp filters will be mutually exclusive from other timestamp filters and certain status filters.

| Compatible Timestamp Filters | Additional Status Filters |
| - | - |
| min\_created\_ts, max\_created\_ts | `unopened`, `open`, *empty* |
| min\_close\_ts, max\_close\_ts | `closed`, *empty* |
| min\_settled\_ts, max\_settled\_ts | `settled`, *empty* |

**Nov 11, 2025**

Added new timestamp filters for the `GET /markets` endpoint:

* `min_created_ts`
* `max_created_ts`
* `min_settled_ts`
* `max_settled_ts`

**Nov 7, 2025**

* `GET /portfolio/positions` will no longer return `resting_orders_count` in both the `event_positions` and `market_positions` field.
* The `resting_order_count` filter on `GET /portfolio/positions` will no longer be supported. Requests specifying this filter will return a 400 error.

Expected release: `November 13, 2025`

**Nov 13, 2025**

`GET /portfolio/settlements` now returns the sum of trade fees paid by the user on a settled market position.

**Nov 6, 2025**

Fixed two issues with the `GET /events` endpoint's `limit` parameter:

* **Default increased**: The default limit is now 200 (previously 100) to return more results per page
* **Parameter**: Requests with `with_nested_markets=true` now properly respect `limit=200` instead of being capped at 100

**Nov 6, 2025**

The `GET /portfolio/positions` endpoint now includes `total_cost_shares`, which tracks the total number of shares traded on an event (including both YES and NO contracts).

**Nov 6, 2025**

Added comprehensive support for multivariate events (combos) with new API endpoints and enhanced filtering:

**New Endpoint and deprecation of multivariate events in GetEvents endpoint**

* `GET /events/multivariate` - Retrieve multivariate events with filtering by series and collection ticker.
* `GET /events` will EXCLUDE multivariate events upon the next release (November 13th). Please use the new endpoint!

**Enhanced Market Filtering:**

* `GET /markets` now supports `mve_filter` parameter:
  * `"only"` - Returns only multivariate events
  * `"exclude"` - Excludes multivariate events
  * No parameter - Returns all events (default behavior)

Expected release: `November 6th, 2025`

**Oct 24, 2025**

Fixed batch order creation to return proper error details when post-only orders cross the market. The response now includes:

* Error code: `"invalid order"`
* Error details: `"post only cross"`

This makes the batch endpoint consistent with single order creation and provides clear feedback on why post-only orders were rejected.

**Oct 20, 2025**

The `GET /portfolio/orders` endpoint's `event_ticker` parameter now supports filtering by multiple events using comma-separated values.

**Example usage:**

```
GET /portfolio/orders?event_ticker=EVENT1,EVENT2,EVENT3
```

**Backward Compatible:**

* Single event ticker queries continue to work as before
* Multiple event tickers return orders from all specified events

**Oct 19, 2025**

Fixed missing fields in Quote responses: `rfq_target_cost_centi_cents`, `rfq_creator_order_id`, and `creator_order_id` are now properly included in all Quote-related endpoints.

**Oct 16, 2025**

The `GET /events` endpoint now supports an optional flag, `with_milestones`, that includes all milestones related to the returned events.

Expected release: `October 16, 2025`

**Oct 14, 2025**

The order returned by create order is now the same model as the model returned by get order.

**Oct 13, 2025**

The `GET /v2/incentive_programs` and `GET /incentive_programs` endpoints now return a `series_ticker` field for each incentive program.

Expected release: `October 13, 2025`

**Oct 10, 2025**

The `price_level_structure` field has been moved from the event level to the market level. Each market now has its own `price_level_structure` field.

**Affected endpoints:**

* `GET /trade-api/v2/events`
* `GET /trade-api/v2/events/:event_ticker`
* `GET /trade-api/v2/markets`
* `GET /trade-api/v2/markets/:ticker`

**Note:** The `price_level_structure` field on event objects is now deprecated and will be removed. Please use the field on individual market objects instead.

Expected release date: `Oct 15th, 2025`

**Oct 13, 2025**

Fixed the `GET /series` endpoint's tags parameter to properly support tags containing spaces. Previously, the parameter would split on both commas AND spaces, breaking searches for tags like "Rotten Tomatoes".

**Breaking Change:**

* The `tags` query parameter now **only** splits on commas (`,`), not spaces
* Tags with spaces (e.g., "Rotten Tomatoes") now work correctly
* Multiple tags must be comma-separated: `?tags=Rotten Tomatoes,Television`

**Before (broken):**

```
GET /series?tags=Rotten Tomatoes
// Was incorrectly parsed as: ["Rotten", "Tomatoes"]
// Result: No matches found
```

**After (fixed):**

```
GET /series?tags=Rotten Tomatoes
// Correctly parsed as: ["Rotten Tomatoes"]
// Result: Returns series with the "Rotten Tomatoes" tag

GET /series?tags=Rotten Tomatoes,Television
// Correctly parsed as: ["Rotten Tomatoes", "Television"]
// Result: Returns series with either tag
```

This change may affect integrations that relied on space-separated tags. Please update to use comma-separated tags only.

**Oct 8, 2025**

Fixed routing inconsistency where certain collection endpoints required trailing slashes, causing unnecessary 301 redirects for requests without them.

**Endpoints now returning 200 for requests without trailing slash** (previously returned 301):

* `GET /milestones`
* `GET /structured_targets`
* `GET /multivariate_event_collections`
* `GET /series`
* `GET /api_keys`
* `POST /api_keys`

**Note:** Requests with trailing slashes (e.g., `/milestones/`) will now receive a 301 redirect to the version without the trailing slash, which is the opposite of the previous behavior.

**Oct 9, 2025**

Subpenny fields have been added to orders (`taker_fees_dollars`, `maker_fees_dollars`), as well as to public trades (`yes_price_dollars`, `no_price_dollars`).

Endpoints affected:

* `GET /trade-api/v2/portfolio/orders`
* `GET /trade-api/v2/markets/trades`

**Oct 9, 2025**

Fields have been added to all RFQ and quote messages to support subpenny pricing via the dollar normalized price fields.
For more info reference:

* [Subpenny Pricing](https://docs.kalshi.com/getting_started/subpenny_pricing.md)
* [WebSocket Documentation](https://docs.kalshi.com/websockets.md)

**Oct 7, 2025**

Enhanced the existing `GET /portfolio/balance` endpoint to include a `portfolio_value` field that provides the total portfolio value (available balance plus current market value of all positions), both in cents.

**Oct 1, 2025**

The `GET /series/fee_changes` endpoint now returns user-facing fee type names (`quadratic`, `quadratic_with_maker_fees`, `flat`) instead of internal fee structure names. This change also applies to CustomerIO notifications for scheduled series fee updates.

Expected release: `October 1, 2025`

**Oct 1, 2025**

**FIX API v1.0.14**

* Added support for subpenny pricing across multiple FIX messages
* For more info see [Subpenny Pricing](https://docs.kalshi.com/fix/subpenny-pricing.md)

**Sep 25, 2025**

Repeated subscriptions on the same WebSocket call will no longer error. If passing
the same market tickers as before, no action will be taken. If passing new market tickers,
they will be added to your existing subscription.

Additionally, the user may supply WS Command `list_subscriptions` to view their existing subscriptions.

Expected release: `October 1, 2025`

**Sep 25, 2025**

For optimization purposes, partial fills generated by self-crossing FoK orders are not rolled back.
If a FoK order self-crosses, order execution proceeds based on `self_trade_prevention_type`:

* `taker_at_cross`: the taker is canceled, execution stops. Any partial fills are executed.
* `maker`: the maker is canceled, execution continues. After execution, remaining taker quantity is canceled.
  Any fills are executed.

This fixes a bug where partially filled FoK orders with Maker STP entered into the book after self-crossing.
Expected enforced date: `Oct 1, 2025`.

**Sep 22, 2025**

User seeking a simple way to determine the direction of their fill should reference purchased\_side. Both BUY YES or SELL NO result in purchased\_side = YES. The addition of this field is the first step in standardizing the fills WebSocket and REST endpoints, which have different conventions for the interpretation 'side' and 'user\_action'.

Expected Enforce Date: deprecation date for existing fields not yet scheduled.

**Sep 21, 2025**

Added new public API endpoint for getting all of a series' scheduled fees:

* `GET /series/fee_changes` - Get a series' fee changes. If query string parameter show\_historical is set to true, ALL fee changes previous and upcoming will be shown. If set to false, only upcoming fee changes will be shown

**Sep 25, 2025**

Specifying `order_type` is no longer required and only `limit` type orders will be supported.
Price must be supplied based on the underlying market structure. Example usage:

```
{"yes_price": 99, "side: "yes"} // buy yes or sell no at market price
{"no_price": 99, "side: "no"} // buy no or sell yes at market price
```

Expected enforce date: `Sep 25, 2025`

**Sep 18, 2025**

WebSocket connections per user are limited by usage tier. The default limit begins at 200 and increases based on API usage tier.

**Sep 18, 2025**

A new WS channel is being introduced for streaming information related to pre-trade communications (RFQs and quotes).

**Sep 15, 2025**

Additional metadata is being added to RFQs on multivarate events (MVEs) that break down their component parts explicitly. Market payloads are also being expanded with these new optional fields that are filled only for MVE markets.

**Sep 15, 2025**

Added new public API endpoint for event candlesticks:

* `GET /candlesticks` - Get candlesticks for all markets associated with an event. If the # of candlesticks exceeds 5000, paginate the results and return an adjustedEndTs which should be used as the start\_ts for your next request.

**Sept 11, 2025**

The TypeScript SDK is now available through NPM! Install with `npm install kalshi-typescript`.

Documentation and examples available at docs.kalshi.com

**Sep 11, 2025**

Added new public API endpoint for forecast percentiles history:

* `GET /forecast_percentiles_history` - Get percentile history of a event forecast

**Sep 10, 2025**

Added new public API endpoint for incentive programs (not yet live):

* `GET /incentive_programs` - List incentive programs with filtering options (by market ticker, active status, payout status)

**Sep 9, 2025**

Subpenny pricing fields have been added to WebSocket messages. Any message bearing price in cents will now also bear
an equivalent fixed-point dollars field.

For more info, see [Subpenny Pricing](https://docs.kalshi.com/getting_started/subpenny_pricing.md).

**Sep 9, 2025**

Both the individual and batch `GET` events endpoints now also return `available_on_brokers` which indicates that they are available on intermediate platforms/ brokers.

**Sep 6, 2025**

The python SDK is being generated from our OpenAPI spec and is available through pip with pip install kalshi-python.
Docs for the new SDK are available on docs.kalshi.com/python-sdk.

**Aug 31, 2025**

Subpenny pricing fields have been added to APIs involving price, fees, and money in general.
E.g. next to a field called `"price": 12` (representing 12 cents), you will also see `"price_dollars": "0.1200"`,
which is a string bearing a fixed-point representation of money accuate to at 4 decimal points.

For now, this change is read-only, meaning that the minimum allowable tick size for orders is still 1c. Eventually,
we will introduce sub-penny pricing on orders. For now, please prepare for an eventual migration to the higher granularity
price representation.

For more info, see [Subpenny Pricing](https://docs.kalshi.com/getting_started/subpenny_pricing.md).

**Sep 2, 2025**

The market payload has been updated to include two new fields that describe markets which are part of Multivariate Events.

**Sep 2, 2025**

The market payload has been updated to include two new fields that describe markets which are part of Multivariate Events.

**Aug 21, 2025**

The MVE payload has been expanded to support more flexible structures. Several fields that are now redundant are deprecated, but not yet removed.

**Aug 21, 2025**

The Settlements API now includes the settlement value for a yes contract.

**Aug 21, 2025**

The get\_milestones endpoint now uses case-insensitive matching for the category parameter, resolving inconsistent filtering behavior between "Sports" and "sports".

**Aug 15, 2025**

**FIX API v1.0.13**

* Added Order Group management messages (UOG/UOH)
* Support for automatic order cancellation with contracts limits
* Create, Reset, and Delete operations for order groups

**Aug 14, 2025**

Filtering events by close ts and series by tags supported in the API.

**Aug 13, 2025**

The batch order endpoints are now available to all API users in the demo environment:

**Affected Endpoints:**

* `POST /portfolio/orders/batched` (BatchCreateOrders)
* `DELETE /portfolio/orders/batched` (BatchCancelOrders)

**Changes:**

* Basic tier users can now access batch endpoints in demo environment
* Production environment remains unchanged - Advanced tier or higher still required
* Rate limits still apply based on user tier

This change enables developers to test batch order functionality without needing Advanced tier access in the demo environment.

**Aug 13, 2025**

The error messages when an incorrect API signature is passed have been improved

**Aug 9, 2025**

The OpenAPI specification for the Kalshi API is now available at `https://docs.kalshi.com/openapi.yaml`. This allows developers to easily generate client libraries and integrate with the API using OpenAPI-compatible tools.

**Aug 8, 2025**

Added `client_order_id` field to orderbook delta WebSocket messages. This field appears only when you caused the orderbook change and contains the client\_order\_id of your order that triggered the delta.

**WebSocket Message Enhancement:**

* New field: `client_order_id` (string, optional)
* Present only when the authenticated user's order causes the orderbook change
* Contains the client-provided order ID of the triggering order

See the WebSocket documentation for implementation details.

**Aug 1, 2025**

Added `GET /portfolio/orders/queue_positions` endpoint for retrieving queue positions of multiple resting orders.

**Request Parameters:**

* `market_tickers` (optional): Array of market tickers to filter by
* `event_ticker` (optional): Event ticker to filter by

Note: You must specify one of `market_tickers` and `event_ticker` in the request.

**July 31, 2025**

We are migrating our API documentation to a new platform:

* **RSS feed moved** from `https://trading-api.readme.io/changelog.rss` to `https://docs.kalshi.com/changelog/rss.xml`
* **Documentation site** `trading-api.readme.io` is now deprecated
* **New documentation home**: `https://docs.kalshi.com`
* Historical changelog entries will not be backfilled to the new RSS feed

Please update your bookmarks and RSS subscriptions.

**July 31, 2025**

The GetEventMetadata endpoint has been expanded to include settlement sources.

**July 29, 2025**

The GetApiVersion endpoint has been removed. API versioning will not be available for the time being.

**June 26, 2025**

**FIX API v1.0.12**

* Added support for ListenerSession Logon flag for KalshiNR/KalshiRT
* Added support for ReceiveSettlementReports Logon flag for KalshiRT
* Deprecated SecurityGroup

**June 12, 2025**

**FIX API v1.0.11**

* Removed Required from OrderQty on Cancel 35=F
* Added PostOnly to Create 35=D

**Apr 15, 2025**

**FIX API v1.0.10**

* Removed deprecated event settlement message type
* Added ListenerSession and SkipPendingExecReports flag to Logon message type


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.