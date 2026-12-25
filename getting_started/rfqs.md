---
url: https://docs.kalshi.com/getting_started/rfqs
lastmod: 2026-12-24T22:14:01.966Z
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

# Request for Quote (RFQ)

> How the Kalshi RFQ system works

Kalshi implements an RFQ (Request for Quote) system for pre-execution communication between members. RFQs allow a requester to solicit quotes from market makers on a specific market and size. Execution follows a two-step lock: accept, then confirm.

RFQs are available on any market, including combo (multivariate event) markets. Combo markets, and some others, are classified as High Volatility Markets (HVM), which have shorter timing windows (see [Timing](#timing)).

## Interfaces

RFQs are accessible over [REST](https://docs.kalshi.com/api-reference/communications), [FIX](https://docs.kalshi.com/fix/rfq-messages.md), and [WebSocket](https://docs.kalshi.com/websockets.md). Quote notifications arrive on the `communications` WebSocket channel, not the orderbook channel.

## Flow

1. **Requester** creates an RFQ specifying a market ticker, size, and whether to rest any remainder.
2. The RFQ is broadcast to all makers.
3. **Makers** respond with quotes containing a `yes_bid` and `no_bid`. Quotes are for the full RFQ size. Each quote is private between the requester and the individual maker. Makers cannot see each other's quotes.
4. **Requester** accepts one side of a quote. The exchange fills the earliest open quote at that quote's price on that side, so the requester gets the price and size it accepted. A maker that re-sends an unchanged price keeps its place in line on that side. The quote that fills can belong to a different maker than the one named, and its id arrives on `quote_accepted` and `quote_executed`. The named quote must still be open. On FIX, `PreferBetterQuote` (21022) fills the best-priced open quote instead, at its own price and size.
5. **Maker** whose quote is accepted confirms within the confirmation window. Once confirmed, neither party can withdraw.
6. After the execution timeout, orders are placed on the public book.

## Creator identity and privacy

Public communications IDs are pseudonymous identifiers derived from a user ID
with a salted hash. By default, makers see the requester's public communications
ID and can recognize it across RFQs.

Set `obscure_creator_id: true` when creating an RFQ over REST, or
`ObscureCreatorId` (`21034`) to `Y` in the FIX `NoRelatedSym` group, to hide that
identifier from other users. RFQs on cover markets (tickers starting with `KXRFQ`)
are always obscured until a successful execution, whether or not the request asks.

Obscured creator fields display the shared placeholder
`e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`.

The placeholder appears in these fields for other users:

| Surface | Field |
| - | - |
| REST RFQ responses before successful execution | `creator_id` |
| REST quote responses before successful execution | `rfq_creator_id` |
| WebSocket `rfq_created`, and `rfq_deleted` unless the RFQ executed | `creator_id` |
| WebSocket `quote_created` and `quote_accepted` | `rfq_creator_id` |
| FIX RFQ notifications | `PartyID` (`448`) inside `NoPartyIDs` (`453`) |

Creators still see their own normal ID. After successful quote execution, the
hashed RFQ creator identity will become visible. Subsequent REST RFQ responses
show the normal public communications ID to all viewers. The WebSocket
`rfq_deleted` event sent when the RFQ executes shows it too. For an RFQ that is
not part of a batch, that event is not sent to the requester or the winning
maker: they receive `quote_executed` instead, so they should not wait for an
`rfq_deleted`. A batch child can close differently; see
[RFQ batch children](#rfq-batch-children). This applies to RFQs on
cover markets too. The executed quote's
REST response and WebSocket `quote_executed` event also show that ID to its
participants.

## Sizing

When creating an RFQ, the requester specifies size in exactly one of:

* `contracts_fp`: number of contracts, including partial contracts in `0.01`-contract increments.
* `target_cost_dollars`: dollar amount to spend. The exchange derives a contract count from the quote price, returned as `yes_contracts_fp` / `no_contracts_fp` on the quote.

By default the target cost caps principal *plus* Kalshi fees: the derived
contract count is the maximum whose total cost including your taker fee fits
inside `target_cost_dollars`, so your debit can never exceed it. Set
`target_cost_excludes_fees: true` to size as principal only — the count becomes
`target_cost / price` and your taker fee is charged on top of the target cost.
`contracts_fp`-sized RFQs are never reduced for fees under either mode.

## Unaccepted RFQs

Makers price every RFQ they receive. If you create a large number of RFQs and
few of them end with an accepted quote, creating an RFQ can cost more tokens
than usual from your Write budget, so you reach `429` `too_many_requests`
sooner. A create that costs more than your Write bucket holds returns `403`
`rfq_cost_exceeds_limit`. The cost returns to normal as more of your RFQs end
with an accepted quote. See [Rate Limits and Tiers](https://docs.kalshi.com/getting_started/rate_limits.md)
for how token costs and budgets work.

## Quotes

Each quote has two prices: `yes_bid` (price per YES contract) and `no_bid` (price per NO contract). These are typically different. Either can be `"0.00"` to decline that side, but not both. Each bid must be below `$1`, and a quote with both bids above `$0.75` is rejected as a likely pricing mistake. Over REST each of these returns `400` `invalid_parameters`; for a bid of `$1` or more and for two zero bids, `details` gives the reason.

Quoters do not specify a size. Each quote is implicitly for the full RFQ amount (`contracts_fp`, or whatever count `target_cost_dollars` resolves to at the quoted prices).

Quote prices use their own grid, not the market's `price_ranges`. Quotes on a single market must be in whole cents. Combo quotes use a finer grid: `$0.001` steps between `$0.01` and `$0.99`, and `$0.0001` steps below `$0.01` and above `$0.99`. A price off the grid returns `invalid_parameters`.

A new quote on the same RFQ replaces the maker's previous quote.

### Quote timeouts

Repeated failures to confirm accepted quotes can temporarily prevent you from
creating new quotes. While quoting is restricted, Create Quote returns `409`
`quote_timed_out`. For a temporary restriction, the `X-Retry-After` response
header specifies the remaining quote timeout duration in seconds. If the
restriction persists, contact support.

We use the **lower of the two timeouts** in the table below,
based on the confirm rate for each window.

> [tab] Standard
>
> | Confirm Rate | Last 50 (seconds) | Last 10,000 (seconds) |
> | -: | -: | -: |
> | 100% | 0.0 | 0.0 |
> | 90% | 0.0 | 0.0 |
> | 88% | 0.2 | 14.4 |
> | 86% | 0.7 | 57.6 |
> | 84% | 1.6 | 129.6 |
> | 82% | 2.8 | 230.4 |
> | 80% | 4.4 | 360.0 |
> | 70% | 17.8 | 360.0 |
> | 50% | 71.1 | 360.0 |
> | 25% | 187.8 | 360.0 |
> | 0% | 360.0 | 360.0 |

> [tab] Burst
>
> | Confirm Rate | Last 50 (seconds) | Last 10,000 (seconds) |
> | -: | -: | -: |
> | 100% | 0.0 | 0.0 |
> | 90% | 0.0 | 0.0 |
> | 88% | 0.0 | 0.0 |
> | 86% | 0.0 | 0.0 |
> | 84% | 0.0 | 0.0 |
> | 82% | 0.0 | 0.0 |
> | 80% | 0.0 | 0.0 |
> | 70% | 5.6 | 360.0 |
> | 50% | 50.6 | 360.0 |
> | 25% | 170.2 | 360.0 |
> | 0% | 360.0 | 360.0 |

A burst lasts three minutes and can start once per hour.
[Get Quote Stats](https://docs.kalshi.com/api-reference/communications/get-quote-stats.md) shows when your latest burst started.

#### Post-only quotes

If [CreateQuote](https://docs.kalshi.com/api-reference/communications/create-quote.md) detects that a
post-only quote would cross the book, it rejects the quote with HTTP 400
and the error code `post_only_cross`.

Even if creation succeeds, the exchange cancels the confirmed quote if the
order would cross the book at execution. This cancellation counts against
your confirm rate just like a missed confirmation.

## Timing

The exchange designates certain markets as High Volatility Markets (HVM). All combo markets are HVMs, and so are markets whose event ticker begins with `KXMLB`, `KXNBA`, `KXNFL`, or `KXRFQ`. The last is the prefix of the [weather](https://docs.kalshi.com/getting_started/weather_rfqs.md) and [concert](https://docs.kalshi.com/getting_started/concert_rfqs.md) cover markets. HVMs use shorter confirmation and execution windows.

| | Standard | HVM |
| - | - | - |
| **Confirmation window** | 30 s | 3 s |
| **Execution timer** | 15 s | 1 s |

After acceptance, the maker has the confirmation window to confirm. Upon confirmation, the platform begins the execution timer. At the end of the timer, orders are entered into the book. Fills appear in `GET /portfolio/fills`. Match a fill's `order_id` against the executed quote's `creator_order_id` (maker) or `rfq_creator_order_id` (requester), or against `order_id` on the WebSocket `quote_executed` message.

An open RFQ is closed automatically about 3 hours after it was created, and its open quotes are cancelled. A new quote does not extend that time. An RFQ with a confirmed quote is left to execute. The close arrives as `rfq_deleted` on the WebSocket channel.

## WebSocket

Subscribe to the `communications` channel (requires auth). By default, `rfq_created` and `rfq_deleted` arrive for every user's RFQs. Subscribe with `user_filter: "self"` to receive them only for RFQs you created, and with `shard_factor` and `shard_key` to receive only the events on one shard. The `rfq_deleted` for an executed RFQ that is not part of a batch is not sent to its requester or winning maker, who receive `quote_executed` instead. `quote_created`, `quote_accepted`, and `quote_executed` go only to the involved requester and maker. `quote_accepted` and `quote_executed` carry the id of the quote that executes, which can differ from the quote the requester named.

## Combos (MVE)

Combo RFQs include `mve_collection_ticker` and `mve_selected_legs`. Use [Multivariate Event Collections](https://docs.kalshi.com/api-reference/multivariate/get-multivariate-event-collections.md) to discover eligible combinations.

A combo market must exist before it can be quoted or traded. [Create Market In Multivariate Event Collection](https://docs.kalshi.com/api-reference/multivariate/create-market-in-multivariate-event-collection.md) creates it. When the same legs were created before, it returns the existing market instead, and that does not count toward your creation limit. The legs are checked again each time, so a selection that worked before can later return one of the `400` codes below, for example once a leg is no longer open for trading.

On the production API, the standard limit is 5,000 new combo markets per user per rolling 7 days, counted both across all collections and within each collection. The demo environment uses different limits. Over either limit, the endpoint returns `429` `too_many_requests`. Ordinary request-rate limiting returns the same status and code, so the response alone does not tell you which one you hit. Back off and retry as usual. A `429` that persists can still be either one, so compare your own count of new combos over the last 7 days against the limit. At the limit, creations free up as earlier ones pass the 7-day mark.

A leg selection the exchange will not combine returns `400` with one of these `code` values. Branch on `code`; `message` explains the specific conflict in words and can change, and `details` lists the legs involved when they are known.

| Code | What's going on |
| - | - |
| `conflicting_leg_outcomes` | Two legs cannot both resolve the way you selected |
| `duplicated_legs` | A leg is redundant: it repeats another leg or is already guaranteed by one |
| `invalid_market_combination` | The legs are not eligible to be combined |
| `invalid_parameters` | The request does not meet the collection's rules, such as the number of legs, or a leg is not open for trading |

## RFQ batch children

An RFQ batch requests quotes on several combos at once, for example every
parlay of a round robin. Each child of a batch is also an ordinary RFQ, with
`rfq_batch_id` set: it arrives as `rfq_created` on WebSocket and as a
`QuoteRequest` (`35=R`) on FIX, where the batch ID is `RFQBatchId<21040>`, is
listed by `GET /communications/rfqs`, and closes with `rfq_deleted` (`35=AG`)
unless you traded it. You can quote it
like any RFQ. Your quote competes with other makers' quotes on the batch, and
the requester accepts every child at once, each at its best quote.

A quote on a batch child differs from a quote on a single RFQ:

* It counts for 30 seconds after you send it. Resending an unchanged price
  keeps its time priority only within those 30 seconds.
* Nothing executes until every child's winning maker confirms. A confirmed
  quote can still close without a fill, as `batch closed`, if another winner
  doesn't confirm in time.
* Once accepted, it can't be cancelled. Not confirming it lapses with the same
  penalty as cancelling.
* `rfq_creator_id` on its messages and in its REST responses is the shared
  placeholder, and the requester never sees your quote before accepting.
* Your balance must cover every child you quote on one batch at once, on
  either side.
* An executed child does not always send `quote_executed`. When the child
  fills against other resting orders and not against your order, no
  `quote_executed` is sent for it and the child closes with `rfq_deleted`, so
  treat either message as closing your quote. That `rfq_deleted` is for the
  requester's RFQ: a subscription using `user_filter: "self"` does not
  receive it and gets no message for this case. The requester gets each
  child's outcome from `rfq_batch_executed`.
* Its `quote_id` comes back in lowercase, as the exchange stores it.

## Subaccounts

Requesters can create an RFQ under a numbered subaccount by passing
`subaccount` on `POST /communications/rfqs`. Makers can likewise pass
`subaccount` on `POST /communications/quotes`. Execution, fills, and
settlement follow the subaccount the RFQ or quote was created under.

The full REST RFQ lifecycle — including combo-market creation — is also
available to [subaccount-restricted API keys](https://docs.kalshi.com/getting_started/subaccounts.md#restricted-api-keys),
scoped to the key's locked subaccount. On FIX, restricted keys support the
maker quote lifecycle only.

## Common errors

These are the REST `code` values. FIX reports the same conditions in uppercase, for example `RFQ_CLOSED`.

| Error | What's going on |
| - | - |
| `400` `invalid_parameters` | Price not on a valid step, a bid of `$1` or more, two zero bids, or a quote with both bids above `$0.75` |
| `409` `rfq_closed` | RFQ was deleted, expired, or already executed |
| `400` `expired` | The quote or RFQ is no longer in a state that allows this action |
| `400` `insufficient_balance` | Not enough funds for the trade |
| `409` `quote_timed_out` | Your account is restricted from creating quotes. See [Quote timeouts](#quote-timeouts) |
| `409` `already_exists` | You already have an open RFQ on this market ticker and did not set `replace_existing` |
| `429` `open_rfq_limit_exceeded` | You have too many open RFQs (the limit is about 100 per subaccount) and did not set `replace_existing`. Retrying does not help until some close |
| `400` `rfq_market_not_open` | The market is not open for RFQs |
| `403` `rfq_creation_blocked` | Your account is blocked from creating RFQs. Retrying does not help; contact support. Some blocked accounts get `400` `invalid_parameters` instead |
| `403` `rfq_cost_exceeds_limit` | Few of your RFQs are accepted, so this one costs more tokens than your Write bucket holds. Retrying does not help until the cost falls; see [Unaccepted RFQs](#unaccepted-rfqs) |
| `429` `too_many_requests` | Usually your Write budget is exhausted. RFQ creation can cost more when few of your RFQs are accepted; see [Unaccepted RFQs](#unaccepted-rfqs). Creating an RFQ batch also returns this when you are at your open-batch limit and did not set `replace_existing`; retrying does not help until a batch closes |


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.