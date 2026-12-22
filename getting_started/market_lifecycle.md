---
url: https://docs.kalshi.com/getting_started/market_lifecycle
lastmod: 2026-12-21T22:39:41.027Z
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

# Market Lifecycle

> How markets move from creation to settlement

Markets on Kalshi follow a lifecycle from creation through trading to determination and settlement. This page describes the states a market passes through and what to expect at each stage.

## Statuses

The REST API returns these statuses on `GET /markets` and `GET /markets/{ticker}`:

| Status | Meaning |
| - | - |
| `initialized` | Created but not yet open for trading. Transitions to `active` when `open_time` passes. |
| `active` | Open for trading. |
| `inactive` | Temporarily deactivated by the exchange. Trading is paused but the market has not closed. |
| `closed` | Past `close_time`. No new orders accepted. Awaiting determination. |
| `determined` | Result is known. Settlement timer is running. |
| `disputed` | Result has been challenged. May be re-determined. |
| `amended` | Re-determined after a dispute. Settlement timer restarts. |
| `finalized` | Settlement complete. Positions have been paid out. Terminal state. |

When filtering with `GET /markets?status=`, the values map as follows:

| Filter value | Matches |
| - | - |
| `unopened` | `initialized` (before `open_time`) |
| `open` | `active` |
| `paused` | `inactive` |
| `closed` | Any market past `close_time` that is not yet `finalized` |
| `settled` | `finalized` |

## Transitions

Some transitions are implicit (time-based), others are explicit (event-driven).

**Implicit (no WebSocket event):**

* `initialized` → `active`: when `open_time` passes. There is no `activated` WebSocket event for this transition.
* `active` / `inactive` → `closed`: when `close_time` passes.

**Explicit (WebSocket event emitted):**

* `active` → `inactive`: exchange deactivates the market. Event: `deactivated`.
* `inactive` → `active`: exchange reactivates a paused market. Event: `activated`. All resting orders are cancelled on this reactivation.
* `closed` → reopened `active`: `close_time` is moved into the future. Events: `close_date_updated`, then `activated`.
* Close time updated: `close_time` changes. Event: `close_date_updated`. This can happen when a market is closed ahead of its scheduled close time, including before determination.
* `closed` → `determined`: result is set. Event: `determined`.
* `determined` / `amended` → `finalized`: positions paid out. Event: `settled`.

## Time fields

Markets have several time fields:

| Field | Meaning |
| - | - |
| `open_time` | When the market opens for trading. |
| `close_time` | When trading stops. May be moved earlier if `can_close_early` is true. |
| `expected_expiration_time` | When the outcome is expected to be known. |
| `latest_expiration_time` | Latest possible expiration time. |

## Determination and settlement

After a market closes and the outcome is known, the market is determined and `result` is set to `yes`, `no`, or `scalar`.

A settlement timer then runs for `settlement_timer_seconds`, which is visible in the REST response. During this window the market remains at `determined` and the result may be disputed.

Once settlement completes, positions are paid out. In REST, settled markets end up at `finalized` rather than a separate `settled` status, and `settlement_ts` is populated.

## Orders after close

Once `close_time` passes, all order operations, including cancellations, are rejected. A new order, or a request for an order that is still resting, is refused over REST with `409` `market_inactive`, on FIX with `MARKET_INACTIVE`. Resting orders are cancelled shortly after close, and cancellation updates are published on the usual user channels. From then on, a cancel, amend, or decrease of one of those orders finds no order and is refused with `404` `not_found` instead (on FIX, `NOT_FOUND`); a batch cancel returns `200` with that error on the order's own entry.

## WebSocket

Market lifecycle events are delivered on three channels:

| Channel | Markets covered | Event types |
| - | - | - |
| `market_lifecycle_v2` | All markets except MVE (`KXMVE*`) and cover (`KXRFQ*`) | `created`, `activated`, `deactivated`, `close_date_updated`, `determined`, `settled`, `price_level_structure_updated`, `metadata_updated` |
| `multivariate_market_lifecycle` | MVE markets only (`KXMVE*`) | `created`, `activated`, `deactivated`, `close_date_updated`, `determined`, `settled` |
| `cover_market_lifecycle` | Cover markets only (`KXRFQ*`) | `created`, `activated`, `deactivated`, `close_date_updated`, `determined`, `settled` |

All three channels also emit `event_lifecycle` messages when new events are created.

The `market_lifecycle_v2` channel additionally emits `event_fee_update` messages when an event-level fee override is set or cleared.

It emits `event_finalized` once every market in an event has settled, after the `settled`
message for the last one. The message carries the `event_ticker` and `finalized_ts`, a Unix
timestamp in seconds. An event that still has an unsettled market does not emit it.

It emits `milestone_updated` when a field returned by `GET /milestones/{milestone_id}`
changes on an existing milestone. This includes edits to team IDs, other `details`,
ticker links, dates, text, and public source IDs. A change to `last_updated_ts` alone
does not trigger a message. The `msg.milestone` object is the full public milestone at
that revision. When `last_updated_ts_us` is newer than your saved revision, replace
your local milestone with that object. Team, competitor, and other type-specific
fields are in `milestone.details`.

If the ID was deleted and reused, an equal revision can still describe the deleted
milestone. Wait for a read that has reached the replacement's creation revision, or
verify a field known to distinguish the replacement. Until then, treat the mapping
as unconfirmed.

Delivery is best effort. A correction can be missed while the socket stays connected
and its sequence numbers stay consecutive. Reconcile periodically and after reconnecting.

1. Record when the REST scan starts. Query from the start of your last completed REST
   scan minus an overlap for replica lag, cache age, clock skew, and whole-second
   rounding. For example, `GET /milestones?limit=500&min_updated_ts=1796140000`
   uses a cutoff in Unix seconds. For an initial scan, omit `min_updated_ts`.
2. Pass each returned `cursor` on the next request with the same cutoff and `limit`
   until the cursor is empty. Deduplicate by milestone ID and revision across pages,
   scans, and WebSocket updates.
3. After every page succeeds, save this scan's start time as the next checkpoint.
   A failed scan retains the previous checkpoint. WebSocket timestamps do not advance it.

The WebSocket `settled` event corresponds to settlement being processed; in REST, settled markets end up at `finalized`.

## FAQ

> [accordion] Why can `expected_expiration_time` be before `close_time`?
>
> `expected_expiration_time` is the time the event is likely to resolve (for a sports game, typically a few hours after the scheduled start). `close_time` is when the market automatically closes for trading, and may be set well into the future to allow for rescheduling. That means `expected_expiration_time` can be earlier than `close_time`.

> [accordion] Why might `GET /markets/\{ticker\}` return `404` right after a `created` event?
>
> The market may not be queryable immediately after a `created` event. Retry with backoff.

> [accordion] Do event responses include a top-level `status` field?
>
> `GET /events` supports a `status` filter with values `unopened`, `open`, `closed`, and `settled`. The filter matches on child market statuses, not an event-level status; an event appears in results if **any** of its child markets has a matching status. For example, an event with four open markets and one settled market matches both `status=open` and `status=settled`. Use `with_nested_markets=true` if you need individual market statuses. To learn when every market in an event has settled, listen for `event_finalized` on the `market_lifecycle_v2` WebSocket channel.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.