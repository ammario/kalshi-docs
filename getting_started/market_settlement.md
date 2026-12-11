---
url: https://docs.kalshi.com/getting_started/market_settlement
lastmod: 2026-12-08T20:32:36.322Z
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

# Market Settlement

> How market outcomes are determined and positions are resolved

Settlement occurs after a market's outcome is determined. Positions are automatically resolved and funds transferred. See [Market Lifecycle](https://docs.kalshi.com/getting_started/market_lifecycle.md#determination-and-settlement) for the statuses a market passes through on the way.

## How It Works

* **Yes outcome**: Yes contract holders receive \$1 per contract
* **No outcome**: No contract holders receive \$1 per contract
* **Scalar outcome**: Yes contract holders receive the market's settlement value per contract, and No contract holders receive \$1 minus that value
* Only net positions are settled (after netting)
* Markets with a settlement floor can pay YES holders part of the payout before settlement. See [Settlement Bounds](https://docs.kalshi.com/getting_started/settlement_bounds.md)

## Settlement Timing

Markets typically settle shortly after expiration, but timing can vary based on market type, data source availability, and manual review requirements.

## Fees

Settlement fees are zero for simple yes/no determinations but may apply for scalar settlement. When a payout would leave your available balance finer than your account's balance precision, the balance is rounded down to that precision (`$0.0001` for direct members, `$0.01` for non-direct members; see [Fee Rounding](https://docs.kalshi.com/getting_started/fee_rounding.md)) and the remainder is charged as a settlement fee. When markets of an event with collateral return (a `collateral_return_type` of `MECNET` or `DIRECNET`) settle together, direct members, and non-direct members' subaccounts with netting enabled, are rounded across those markets rather than one market at a time. This is done separately for each subaccount, so each subaccount's settlement fees across those markets total less than one unit of balance precision. The fee reported for a market is never negative: either each market reports its own rounding fee, or the total is reported on one of the markets and the others report zero. In that case the market carrying the fee reports its payout before rounding less that fee, and the other markets report theirs as they stood before rounding, each cut to `$0.0001`, so for a non-direct member a single market's payout need not be a multiple of `$0.01`.

In every case the reported payout (`CollateralAmountChange`) is net of the reported fee (`MiscFeeAmt`), so for each market `CollateralAmountChange + MiscFeeAmt` equals that market's pre-rounding settlement value to within `$0.0001`. Where a group's fee is reported on one market, each reported payout is cut to `$0.0001`, so the payouts summed across the group can be up to `$0.0001` per market below the amount the settlement pays. On an event with collateral return, part of that amount may already have been credited to your balance before settlement, so the change in your balance at settlement can be smaller than the summed payouts.

## Protocol-Specific Details

* [FIX Market Settlement Messages](https://docs.kalshi.com/fix/market-settlement.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.