---
url: https://docs.kalshi.com/margin/price-banding
lastmod: 2027-01-01T21:28:09.262Z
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

# Price Banding

> How price banding works for Kalshi margin markets

For perpetual markets, prices move in ticks of the market's `tick_size`, `0.0001` dollars unless the market says otherwise. Price banding limits how far from the market an order may be priced. A band violation normally returns `400` `invalid_price`. The fair-value band can instead limit how far a new crossing order trades.

Band widths are set per market and per asset class. The widths on this page are the defaults; the exchange can widen or narrow them for a market without notice.

**Book band**

Anchored on the opposite side's best price. A bid must be at most the higher of twice the best ask or 1,000 ticks above the best ask. An ask must be at least the lower of half the best bid or 1,000 ticks below the best bid. When the opposite side is empty, the band anchors on the underlying's recent reference price instead, scaled by contract size and underlying multiplier, and imposes no limit without one.

**Fair-value band**

Applies to every perpetual market by default. The exchange can turn it off for an asset class or a market. Anchored on an external reference price for the underlying, such as the national best bid and offer (NBBO) and Pyth, where the band is 5% wide. Once the market has had a bid and an offer near the reference price for ten minutes, the anchor is the middle of three prices: the market's book price, the reference price, and the reference price shifted by the book's recent average gap from it. When no recent reference price is available, the band anchors on a 30-second moving average of the market's book price instead, where it is 8% wide, or 20% for the first ten minutes after the book first shows a price.

When a new order crosses the book, fills stop at your limit or the crossing band, whichever comes first. If your limit falls outside the crossing or resting band, the exchange cancels any remainder that would otherwise rest. Your submitted price stays on the order and must still pass the book and overnight settlement checks.

Noncrossing orders, post-only orders and amendments must still pass all applicable bands.

If a fair-value check fails and nothing can trade in band, the API returns `400` `invalid_price`. This includes cases where self-trade prevention blocks the only eligible quote. If only part can trade, an immediate-or-cancel (IOC) order fills that part and cancels the rest. A fill-or-kill (FOK) order fills nothing and returns `409` `fill_or_kill_insufficient_resting_volume`.

For `good_till_canceled` orders with or without `expiration_time`, compare `fill_count` with the submitted `count` to see whether the entire order filled. If two of three contracts fill and the band cancels the third, the REST API returns `201` with `"fill_count": "2.00"` and `"remaining_count": "0.00"`.

**Overnight settlement band**

For US equities during the overnight session (8 PM to 4 AM ET, on nights before a trading day), every order must be priced within 20% of the market's 4 PM ET settlement price from the day the session opened, whichever side it is on and whether or not it would trade. A market without that day's settlement price has no overnight band until the price arrives, and a stock split rebases the settlement price onto post-split prices. While the band applies, the fair-value band never limits a bid below the band's floor or an ask above its cap, so the market can always trade at the band's limits. When the band takes effect or moves, resting orders priced outside it are canceled.

**Pre-open band**

Applies in a [pre-open session](https://docs.kalshi.com/margin.md#trading-sessions), where every order rests. Anchored on the underlying's recent reference price, scaled by contract size and underlying multiplier: by default a bid must be at or below 150% of it and an ask at or above 50% of it, with no limit when no recent reference price is available. The book band still applies, at 150% of the best ask instead of twice it; the market's `schedule.pre_open` gives both widths. The fair-value and overnight settlement bands do not apply. An order left resting outside the overnight settlement band when the session ends is canceled at that band's next check, if the overnight session is still running then.

**Notes**

* Unless the opposite side is empty, the book band limits only orders that cross the market. The fair-value band limits how high a bid and how low an ask may be; it never rejects a bid below it or an ask above it.
* Resting orders are not canceled when the book, fair-value, or pre-open bands move. The overnight settlement band cancels resting orders outside it when it takes effect or moves.
* A price that is zero or not on the market's tick also returns `invalid_price` (message `invalid price`), so check the price against `tick_size` before assuming a band rejected it.
* An amend that only raises the quantity is checked too, at the order's current price.
* Liquidations and fired exit triggers are placed by the exchange and must be able to cross a thin book, so they are not subject to the book band. Outside a pre-open session they remain subject to the fair-value and overnight settlement bands.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.