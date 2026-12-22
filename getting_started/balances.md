---
url: https://docs.kalshi.com/getting_started/balances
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

# Balances and Transfers

> Where your cash sits across the Predictions and Perps accounts, exchange shards, and subaccounts, and which API call moves it

You have one login and a separate account on each exchange: a Predictions
account and, once [margin is enabled](https://docs.kalshi.com/margin.md), a Perps account. Inside each
account, cash sits in separate balances, and an order spends only the balance
it lands on. This page maps those balances for an account traded through the
API, and links the call that reads or moves each. It does not apply to FCM
members or self-clearing members.

## Where cash sits

| | Values | Applies to |
| - | - | - |
| **Account** | Predictions (`event_contract`) and Perps (`margined`) | Two separate accounts, each with its own cash, positions, and subaccounts. |
| **Exchange shard** | `exchange_index` | The Predictions account only. See [Exchange Sharding](https://docs.kalshi.com/getting_started/exchange_sharding.md). |
| **Subaccount** | Primary (`0`) and numbered subaccounts `1`–`63` | Each account, separately. See [Subaccounts](https://docs.kalshi.com/getting_started/subaccounts.md). |

A Predictions order spends the balance of its `subaccount` on its market's
shard. A Perps order spends the margin of its `subaccount`. An order never
draws on the other account's cash, or on another subaccount's.

## Moving cash

| Move | Call | Amount |
| - | - | - |
| Between shards | [Intra Account Transfer](https://docs.kalshi.com/api-reference/portfolio/intra-account-transfer.md) | `amount`, in centicents |
| Between subaccounts in the Predictions account | [Transfer Between Subaccounts](https://docs.kalshi.com/api-reference/portfolio/transfer-between-subaccounts.md) | `amount_cents`, in cents |
| Between subaccounts in the Perps account | [Transfer Between Subaccounts](https://docs.kalshi.com/margin-rest/portfolio/transfer-between-subaccounts.md) | `amount_cents`, in cents |
| Between the Predictions and Perps accounts | [Intra Account Transfer](https://docs.kalshi.com/api-reference/portfolio/intra-account-transfer.md) | `amount`, in centicents |

The two calls take different units: a value meant as cents is a hundredth of
the amount when sent as centicents.

A transfer between the two accounts moves cash between their primary
subaccounts. Transfers out of the Perps account can be refused around
settlement and funding: see
[Transfers around settlement, funding, and corporate actions](https://docs.kalshi.com/margin.md#transfers-around-settlement-funding-and-corporate-actions).

An order sent through the API is not funded from your other balances: its
subaccount must already hold enough on the market's shard, or the order is
rejected. See [Order Errors](https://docs.kalshi.com/getting_started/order_errors.md). To have cash moved
between shards for you, you can set a
[target balance allocation](https://docs.kalshi.com/api-reference/portfolio/set-target-balance-allocation.md).

## Reading balances

| To read | Call |
| - | - |
| A Predictions subaccount, across all shards | [Get Balance](https://docs.kalshi.com/api-reference/portfolio/get-balance.md) with `subaccount` |
| A Predictions subaccount on one shard | Get Balance with `subaccount` and `exchange_index` |
| Every Predictions subaccount on every shard | [Get All Subaccount Balances](https://docs.kalshi.com/api-reference/portfolio/get-all-subaccount-balances.md) |
| The Perps account, per subaccount | [Get Balance](https://docs.kalshi.com/margin-rest/portfolio/get-balance.md), with `compute_available_balance=true` for `available_balance` |


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.