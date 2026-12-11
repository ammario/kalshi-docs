---
url: https://docs.kalshi.com/getting_started/fixed_point_migration
lastmod: 2026-12-08T18:30:22.719Z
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

# Fixed-Point Representation

> Fixed-point prices, contract quantities, and margin monetary amounts.

Last Updated: November 25, 2026

## Overview

Kalshi APIs use fixed-point strings for prices, contract quantities, and selected monetary amounts:

1. **Prices**: fixed-point dollar strings (`_dollars` suffix), up to 4 decimal places
2. **Contract quantities**: fixed-point strings (`_fp` suffix), up to 2 decimal places
3. **Margin monetary amounts**: [response fields](https://docs.kalshi.com/margin/decimal-order-entry.md#api-changes) use dollar strings with up to 6 decimal places (existing fields in the Perps REST API; `_fp` counterparts in the Clearing Member API)

Use each field's documented unit and precision: the `_fp` suffix alone does not distinguish contract quantities from dollar amounts. Not every fixed-point field carries a suffix: the V2 order requests, for example, take `count` and `price` as fixed-point strings.

***

## Prices

Prices are represented as fixed-point dollar strings.

```json theme={null}
{
    "price_dollars": "0.1200"
}
```

* `*_dollars` price fields are fixed-point dollar strings with up to 4 decimal places (e.g., `"0.1200"`)
* Integer-cent fields cannot represent sub-cent prices; on markets with sub-cent ticks, read prices from the `*_dollars` fields
* When combined with fractional contract sizes, intermediate calculations can reach up to 6 decimal places (for example, in fee rounding math)

### Price Level Structures

Each market's valid prices form a fixed grid, described by two fields on Market responses:

* `price_ranges` — an array of `{ start, end, step }` bands in fixed-point dollars. This is the source of truth for valid prices: any price on the grid is valid, and any off-grid price is rejected. Consume it dynamically per market and snap order and quote prices to the relevant band's `step`.
* `price_level_structure` — a human-readable label for the grid. Do not key pricing logic off this name; new structures are introduced over time, and a client that reads `price_ranges` is automatically compatible with all of them.

| Structure | Ranges | Tick Size |
| - | - | - |
| `linear_cent` | \$0.00 – \$1.00 | \$0.01 |
| `deci_cent` | \$0.00 – \$1.00 | \$0.001 |
| `tapered_deci_cent` | \$0.00 – \$0.10 | \$0.001 |
| | \$0.10 – \$0.90 | \$0.01 |
| | \$0.90 – \$1.00 | \$0.001 |
| `center_whole_edge_half_cent` | \$0.00 – \$0.10 | \$0.005 |
| | \$0.10 – \$0.90 | \$0.01 |
| | \$0.90 – \$1.00 | \$0.005 |
| `center_whole_edge_quint_cent` | \$0.00 – \$0.10 | \$0.002 |
| | \$0.10 – \$0.90 | \$0.01 |
| | \$0.90 – \$1.00 | \$0.002 |
| `center_half_edge_half_cent` | \$0.00 – \$1.00 | \$0.005 |
| `center_half_edge_quint_cent` | \$0.00 – \$0.10 | \$0.002 |
| | \$0.10 – \$0.90 | \$0.005 |
| | \$0.90 – \$1.00 | \$0.002 |
| `center_half_edge_deci_cent` | \$0.00 – \$0.10 | \$0.001 |
| | \$0.10 – \$0.90 | \$0.005 |
| | \$0.90 – \$1.00 | \$0.001 |
| `center_quint_edge_quint_cent` | \$0.00 – \$1.00 | \$0.002 |
| `center_quint_edge_deci_cent` | \$0.00 – \$0.10 | \$0.001 |
| | \$0.10 – \$0.90 | \$0.002 |
| | \$0.90 – \$1.00 | \$0.001 |
| `center_centi_edge_centi_cent` | \$0.00 – \$1.00 | \$0.0001 |
| `center_deci_edge_centi_cent` | \$0.00 – \$0.01 | \$0.0001 |
| | \$0.01 – \$0.99 | \$0.001 |
| | \$0.99 – \$1.00 | \$0.0001 |

Newer structures follow the naming convention `center_{center}_edge_{edge}_cent`, where the shorthands are `whole` = \$0.01, `half` = \$0.005, `quint` = \$0.002, `deci` = \$0.001, and `centi` = \$0.0001. Tapered structures apply the finer edge tick near the boundaries of the price range — where small absolute price differences represent large relative changes in implied probability — and the center tick in between; most taper below \$0.10 and above \$0.90, while `center_deci_edge_centi_cent` tapers below \$0.01 and above \$0.99. When the center and edge ticks are equal, the grid is uniform. The older names (`linear_cent`, `tapered_deci_cent`, `deci_cent`) predate this convention.

Whole-cent prices are valid in every structure. Structures are assigned per market, and markets of one kind need not share one: a multivariate (combo) market is created with the structure of its collection — `center_deci_edge_centi_cent`, for example — and collections can differ. Read `price_level_structure` and `price_ranges` on the market you trade rather than assuming a structure. When a market's structure changes, the `price_level_structure_updated` event on the `market_lifecycle_v2` WebSocket channel carries the new `price_ranges`. That channel leaves out combo markets (tickers starting with `KXMVE`) and cover markets (tickers starting with `KXRFQ`), and their own lifecycle channels don't send this event, so for those markets read `price_ranges` from the market itself.

***

## Fractional Contracts

Contract count fields use fixed-point strings. Markets with fractional trading enabled accept fractional order sizes.

```json theme={null}
{
  "count_fp": "10.00"
}
```

* Contract quantity `*_fp` fields are strings
* Accept 0-2 decimal places on input (responses always emit 2 decimals)
* Minimum granularity is 0.01 contracts
* In requests where both integer and `_fp` fields are provided, they must match

On markets that support fractional contracts, fills may be fractional even when you submit whole-contract orders. For integer arithmetic, represent quantities in hundredths of a contract: `"1.55"` is 155 units.

For perpetual market tickers, rollout dates, and API precision, see [Perps Decimal Order Entry](https://docs.kalshi.com/margin/decimal-order-entry.md).

***

## Fee Rounding

Both sub-cent pricing and fractional contracts can produce balance changes with more precision than a user's balance alignment. When this happens, the exchange applies a rounding fee to restore the applicable balance precision, and a fee accumulator issues rebates to prevent systematic overpayment.

See [Fee Rounding](https://docs.kalshi.com/getting_started/fee_rounding.md) for the mechanics and worked examples.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.