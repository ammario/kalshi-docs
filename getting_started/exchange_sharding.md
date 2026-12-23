---
url: https://docs.kalshi.com/getting_started/exchange_sharding
lastmod: 2026-12-23T00:27:04.936Z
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

# Exchange Sharding

> Exchange sharding in the Predictions API

## Overview

Kalshi splits trading across multiple matching engines to scale capacity.
Each exchange shard serves specific categories (e.g. "crypto" or "combos").
Kalshi plans to add shards incrementally to maintain a healthy balance of traffic.

## Balance Management

Kalshi's collateralization checks run within the matching engine. Programmatic traders normally need to fund the relevant exchange shard before placing an order. FCM members can instead enable [automatic collateral transfers on eligible FIX sessions](https://docs.kalshi.com/fix/authentication.md#optional-fields). [Balances and Transfers](https://docs.kalshi.com/getting_started/balances.md) shows how shards fit with subaccounts and with the separate Predictions and Perps accounts.

**Funding Overview**

* Account transfers can be made through the [Intra Account Transfer API](https://docs.kalshi.com/api-reference/portfolio/intra-account-transfer.md).
* Manual transfers are also available through the [Kalshi UI](https://kalshi.com/account/exchange-indexes).
* [Get Balance](https://docs.kalshi.com/api-reference/portfolio/get-balance.md) provides a breakdown of account balances across exchange indexes.

**Automatic Order Transfers on the App and Web**

Since the exchange sharding rollout, orders placed through the Kalshi App and Web
automatically transfer capital between exchange shards as needed to fund the order.
Market makers can disable this feature on the
[Exchange Indexes settings page](https://kalshi.com/account/exchange-indexes).

**Subaccounts Overview**

* To fund a subaccount on a new exchange shard, first transfer user-level funds to the desired exchange shard.
* Next, use [Create Subaccount](https://docs.kalshi.com/api-reference/portfolio/create-subaccount.md) with the `exchange_index` parameter to provision the subaccount on the new shard.
* Then, use [Transfer Between Subaccounts](https://docs.kalshi.com/api-reference/portfolio/transfer-between-subaccounts.md) with the `exchange_index` parameter to transfer funds from the primary account to the subaccount on that shard.
* [Get All Subaccount Balances](https://docs.kalshi.com/api-reference/portfolio/get-all-subaccount-balances.md) provides a breakdown of subaccount balances for each `(exchange_index, subaccount)` pair.

**Auto-Rebalancing**

* Users may opt in to automatic rebalancing between exchange shards.
* The customer supplies a target balance allocation as a percentage of their balance across exchange shards. For example, `{Default: 80, Combos: 20}`.
* Every 10 seconds, Kalshi computes the customer's balance on each exchange shard as its account balance minus the value of its resting orders.
* If the balance has drifted from the target allocation, Kalshi creates an automatic transfer only when the amount to move is at least **\$100 per transfer**. Smaller adjustments are skipped, so balances can remain away from the target even after the target allocation is saved successfully.
* For a smaller adjustment, use the [Intra Account Transfer API](https://docs.kalshi.com/api-reference/portfolio/intra-account-transfer.md) or transfer funds manually on the [Exchange Indexes settings page](https://kalshi.com/account/exchange-indexes).
* Target balance allocations can be configured through the [REST API](https://docs.kalshi.com/api-reference/portfolio/set-target-balance-allocation.md) and the clearing portal.

## Order routing

### Market Data

* The `exchange_index` field is provided on [`GET /markets`](https://docs.kalshi.com/api-reference/market/get-markets), [`GET /events`](https://docs.kalshi.com/api-reference/events/get-events), and via the [market and event lifecycle WebSocket streams](https://docs.kalshi.com/websockets/market-and-event-lifecycle.md) for newly created events and markets.
* Market ticker formats are unaffected by exchange sharding. The `exchange_index` field is the authoritative source of truth.

> [!WARNING]
>
> Auto-routing requires the market ticker: for API2, `ticker` on order creates and amends and `market_ticker` on cancels and decreases; for FIX, `Symbol<55>`. An order ID alone cannot identify the exchange shard.

### API2

`exchange_index` is available on a per-endpoint basis: a request body field on order creates, amends, and decreases, and a query parameter on single-order cancels.

* If `exchange_index >= 0`, routes directly to the target exchange.
* If `exchange_index` is `-1`, auto-routes using the required market ticker.
* If `exchange_index` is omitted and the market ticker is provided, auto-routes using the market ticker.
* Otherwise, defaults to exchange index `0`.

An order can only be cancelled, amended, or decreased on the shard where it rests. A request that reaches another shard is rejected with code `not_found`, `market_not_found`, or `insufficient_shard_balance` (an HTTP `404` on a single-order request) and leaves the order untouched. Send `market_ticker` on every cancel and decrease so the request is routed by ticker. See [Requests sent to the wrong exchange shard](https://docs.kalshi.com/getting_started/order_errors.md#requests-sent-to-the-wrong-exchange-shard).

### FIX

[`ExDestination<100>`](https://docs.kalshi.com/fix/order-entry) is available on a per-message basis for event-contract sessions.

* If `ExDestination<100> >= 0`, routes directly to the target exchange.
* If `ExDestination<100>` is `-1`, auto-routes using the required market ticker in `Symbol<55>`.
* If `ExDestination<100>` is omitted and `Symbol<55>` is provided, auto-routes using `Symbol<55>`.

Sessions with `UseCapReservation<21032>` or [automatic collateral transfers (`AutoTransfer<21035>`)](https://docs.kalshi.com/fix/authentication#optional-fields) enabled must omit `ExDestination<100>` or use `-1` for new orders and replacements.

## Series Shard Assignments

The following assignments determine the shard where new events are created. Shard 0 is the catch-all for all categories and tags not listed below.

| Shard index | Category | Tags | Series list |
| - | - | - | - |
| 0 | *All other categories* | *All other tags* | — |
| 1 | Exotics (Combos) | — | [`GET /series?category=Exotics`](https://external-api-read.kalshi.com/trade-api/v2/series?category=Exotics) |
| 2 | Crypto | — | [`GET /series?category=Crypto`](https://external-api-read.kalshi.com/trade-api/v2/series?category=Crypto) |
| 2 | Commodities | — | [`GET /series?category=Commodities`](https://external-api-read.kalshi.com/trade-api/v2/series?category=Commodities) |
| 3 | Sports | Tennis, Baseball, Basketball | [`GET /series?category=Sports&tags=Tennis,Baseball,Basketball`](https://external-api-read.kalshi.com/trade-api/v2/series?category=Sports\&tags=Tennis%2CBaseball%2CBasketball) |

## FAQ

* All child markets of an event will live on the same exchange shard.
* There is currently no plan to migrate any live market to a new exchange shard.
* Single REST order writes that explicitly target a nonzero shard are rate-limited against that shard's Write budget. Auto-routed single REST order writes are billed to the unscoped Write bucket and every nonzero shard's Write bucket. REST batch writes and explicit shard 0 writes use only the unscoped Write budget. See [Rate Limits and Tiers](https://docs.kalshi.com/getting_started/rate_limits.md#predictions-per-shard-write-budgets).
* Providing `ExDestination` / `exchange_index` is unnecessary for all RFQ operations, including FIX [`QuoteRequest` (`35=R`), `Quote` (`35=S`), and `AcceptQuote` (`35=UA`)](https://docs.kalshi.com/fix/rfq-messages), which are routed internally by Kalshi.
* When trading via FIX, both `MassCancelRequest` and `CancelOrdersOnDisconnect` will target all exchange shards for the FIX session.
* Automatic routing will incur an additional latency cost.
* Subaccount balances are local to a specific exchange shard.
* Order groups do not function across exchange shards. An order that names a group created on a different `exchange_index` than its market is rejected with code `order_group_not_found`.
* `client_order_id` uniqueness and the open order limit apply per exchange shard. See [Order Errors](https://docs.kalshi.com/getting_started/order_errors.md).
* [`KXMVECROSSCATEGORY-SHARD1-R`](https://external-api-read.demo.kalshi.co/trade-api/v2/multivariate_event_collections/KXMVECROSSCATEGORY-SHARD1-R) is live in demo for testing.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.