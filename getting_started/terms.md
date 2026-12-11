---
url: https://docs.kalshi.com/getting_started/terms
lastmod: 2026-11-12T04:15:11.781Z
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

# Kalshi Glossary

> Core terminology used in the Kalshi exchange

Here are some core terminologies used in Kalshi exchange:

**Category:** A high-level discovery grouping for related series, such as sports, crypto, or weather. Each series has a primary `category` and a list of discovery categories, `categories`. Use [Get Series List](https://docs.kalshi.com/api-reference/market/get-series-list.md) with the `category` filter to browse series in a category; the filter matches any of a series' categories.

**Subcategory:** A narrower discovery grouping within a category. A series can belong to multiple subcategories. In API filters, subcategories are often represented as tags; use [Get Tags for Series Categories](https://docs.kalshi.com/api-reference/search/get-tags-for-series-categories.md) to discover tags grouped by category.

**Market:** A single binary market. This is a low level object which rarely will need to be exposed on its own to members. The usage of the term "market" here is consistent with how it's used in the backend and API.

**Event:** An event is a collection of markets and the basic unit that members should interact with on Kalshi.

**Series:** A series is a collection of related events. The following should hold true for events that make up a series:

* Each event should look at similar data for determination, but translated over another, disjoint time period.
* Series should never have a logical outcome dependency between events.
* Events in a series should have the same ticker prefix.

## How the Objects Fit Together

The series is the top-level object. Each event belongs to exactly one series (`series_ticker`), and each market belongs to exactly one event (`event_ticker`).

Categories and subcategories are not levels above the series. They are fields on the series, used for discovery:

* `category` is the series' **primary** category. Each series has exactly one.
* `categories` lists every category the series appears under. The `category` filter on [Get Series List](https://docs.kalshi.com/api-reference/market/get-series-list.md) matches against this list.
* `tags` lists the series' subcategories. The `tags` filter on Get Series List matches against this list. A series' tags can come from more than one of its categories.

[Get Tags for Series Categories](https://docs.kalshi.com/api-reference/search/get-tags-for-series-categories.md) returns the category-to-tag map, built from series that currently have open markets.

For example, the monthly US gas price series has `Economics` as its primary category and also appears under `Commodities`. Its `Oil and energy` tag is an Economics subcategory and its `Oil & Gas` tag is a Commodities subcategory. The series has one event per month, and each event has one market per price strike:

```mermaid theme={null}
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    subgraph S["Series · KXAAAGASM · US gas price, monthly"]
        P["category (primary)<br/>Economics"]
        CS["categories<br/>Economics, Commodities"]
        TG["tags<br/>Oil and energy, Oil & Gas"]
    end
    S --> E1["Event<br/>KXAAAGASM-26SEP30<br/>On Sep 30, 2026"]
    S --> E2["Event<br/>KXAAAGASM-26OCT31<br/>On Oct 31, 2026"]
    E1 --> M1["Market<br/>KXAAAGASM-26SEP30-3.00<br/>Above 3.00"]
    E1 --> M2["Market<br/>KXAAAGASM-26SEP30-3.10<br/>Above 3.10"]
    E1 --> M3["More strikes…"]
    classDef primary stroke-width:3px,font-weight:bold
    class P primary
```

| Object | Example | Parent field | How to list it |
| - | - | - | - |
| Series | `KXAAAGASM` | None (top level) | [Get Series List](https://docs.kalshi.com/api-reference/market/get-series-list.md) with `category=Economics` or `category=Commodities` |
| Event | `KXAAAGASM-26SEP30` | `series_ticker` | [Get Events](https://docs.kalshi.com/api-reference/events/get-events.md) with `series_ticker=KXAAAGASM` |
| Market | `KXAAAGASM-26SEP30-3.00` | `event_ticker` | [Get Markets](https://docs.kalshi.com/api-reference/market/get-markets.md) with `event_ticker=KXAAAGASM-26SEP30` |

## Ticker Conventions

Categories and subcategories help organize and filter series, but they are not part of the ticker convention.

Tickers often follow `Series -> Event -> Market`: for example, the `KXHIGHNY` series may have an event like `KXHIGHNY-24JAN01`, and that event may have a market like `KXHIGHNY-24JAN01-T60`. There are occasional exceptions, so do not parse ticker strings to infer relationships. Best practice is to use the series, event, market, and search endpoints and rely on fields like `series_ticker`, `event_ticker`, `category`, and `tags`.

> [!NOTE]
>
> Please see the "Timeline and Payout" dropdown on a market's page to find the Market, Event, and Series tickers. Note that the market ticker will depend on which market you are looking at on that page. For example, Trump and Harris are each their own market.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.