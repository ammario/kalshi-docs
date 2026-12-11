---
url: https://docs.kalshi.com/getting_started/order_groups
lastmod: 2026-12-11T17:35:04.728Z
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

# Order Groups

> Automatic order cancellation based on rolling contract limits

Order groups provide automatic order cancellation when a contracts limit is reached within a rolling 15-second window. When an order group is triggered, all resting orders in that group are canceled and no new orders can be placed until the group is reset.

## How It Works

1. **Create** a group with a contracts limit (1–1,000,000). The server generates the group ID and returns it in the response.
2. **Place orders** with the group's ID. Each order is tracked against the group.
3. **As orders execute**, filled contract counts accumulate within a rolling 15-second window.
4. **If the rolling total exceeds the limit**, the group is triggered: all resting orders in the group are canceled.

## Group States

| State | Behavior |
| - | - |
| **Active** | Orders can be placed; rolling volume is tracked against the limit |
| **Triggered** | All resting orders canceled; new orders rejected until the group is reset |

A group enters the triggered state when:

* The rolling 15-second volume exceeds the contracts limit
* A manual **Trigger** action is issued, which cancels all orders regardless of whether the limit has been reached
* The limit is **Updated** to a value below the current rolling volume

A **Reset** clears the triggered state and the rolling volume counter, returning the group to active.

**Delete** removes the group entirely and cancels all resting orders in it.

## Market Multipliers

By default every filled contract adds 1 to its group's rolling total. A multiplier changes that for one market: each contract filled there adds `multiplier` to the rolling total, so a fill of 10 contracts in a market with a multiplier of 5 counts as 50 against the limit.

* Multipliers are whole numbers from 0 to 10,000 and are set per subaccount and market, not per group. Every order group of that subaccount uses them.
* A multiplier of 0 exempts the market: its fills never count toward a limit. Setting 1 restores the default.
* A new multiplier applies to fills after the update. Contracts already counted in the rolling window keep the weight they were filled at.
* A market's multiplier is cleared when the market settles.
* Multipliers are available on prediction markets only.

Multipliers are set and listed over REST with [Update Order Group Multiplier](https://docs.kalshi.com/api-reference/order-groups/update-order-group-multiplier.md) and [Get Order Group Multipliers](https://docs.kalshi.com/api-reference/order-groups/get-order-group-multipliers.md).

## Error Handling

Business-logic errors (e.g. order group not found) are returned as rejects. Refer to the protocol-specific pages for error message formats.

A group belongs to the subaccount and exchange index it was created with, and only orders from that subaccount on markets of that exchange index can join it. Over REST, a Create Order request that names a group ID returns:

| Situation | Response |
| - | - |
| The group is triggered | `400` with code `exceeded_order_group_contracts_limit` |
| The group does not exist on the market's exchange index | `404` with code `order_group_not_found` |
| The group belongs to a different subaccount | `404` with code `not_found` |

See [Order Errors](https://docs.kalshi.com/getting_started/order_errors.md) for the other codes the order endpoints return.

## Protocol-Specific Details

* [FIX Order Group Messages](https://docs.kalshi.com/fix/order-groups.md)
* [REST Order Group Endpoints](https://docs.kalshi.com/api-reference/order-groups/get-order-groups.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.