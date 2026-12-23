---
url: https://docs.kalshi.com/getting_started/concert_rfqs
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

# Concert Cover Markets

> Create a market on whether a concert is postponed or canceled, then trade it through an RFQ

Concert cover markets let you trade whether a concert is called off: one show, on the date it is scheduled for, and what counts as called off. The market doesn't exist until someone asks for it. You create it with one request, then trade it through the [RFQ system](https://docs.kalshi.com/getting_started/rfqs.md).

## Flow

1. Check what can be created with [Get Concert Cancellation Market Availability](https://docs.kalshi.com/api-reference/markets/get-concert-cancellation-market-availability.md).
2. Find the show with [Get Concerts](https://docs.kalshi.com/api-reference/markets/get-concerts.md) or [Search Concerts](https://docs.kalshi.com/api-reference/markets/search-concerts.md).
3. Call [Create Concert Cancellation Market](https://docs.kalshi.com/api-reference/markets/create-concert-cancellation-market.md) with the show, its scheduled date, and a cover. It returns the `market_ticker`, creating the market if it doesn't exist yet.
4. Send an RFQ for that ticker with `POST /communications/rfqs`.
5. Makers quote, you accept one side, and the maker confirms. This part is the same as for any other RFQ.
6. The market closes one minute before the show is scheduled to start, and pays on what the show's listing first shows before the scheduled start. Settlement is expected about 12 hours after the scheduled date ends at the venue.

Makers skip steps 1 to 4: the RFQ arrives as `rfq_created` on the `communications` WebSocket channel with the market's ticker, and the ticker says which show and cover it is for (see [Tickers](#tickers)).

## What you can request

A market is defined by three things: the show, the date it is scheduled for, and the cover.

| `cover` | Settles Yes when, within the market's period (from its creation to the show's scheduled start, one minute after trading stops), the show's listing first shows it as | Series |
| - | - | - |
| `postponed` | Postponed, or moved to a later date | `KXRFQCONCERTP` |
| `cancelled` | Canceled | `KXRFQCONCERTC` |
| `either` | Either of the above | `KXRFQCONCERT` |

A show can have one market per cover. Not every cover is offered everywhere, and the set can differ between production and demo. The availability endpoint is the source of truth: a cover missing from its `covers` list can't be created, and `enabled: false` means creation is off entirely. `enabled: true` doesn't promise the reverse: where concerts are listed before markets are offered, every create request returns 409. It needs no authentication.

**Show.** A concert listed by JamBase, named by its `jambase_event_id` (`jambase:<id>`). The show must still be listed as scheduled: one that has already been canceled or postponed is refused. Only shows at larger venues are offered. Some shows are never offered, and a create request for one returns 409: festivals, shows held only online, shows the listing gives no start time for yet, school, youth, and student performances, and acts with performers under 18. The listing and search are a way to find shows, not a requirement: a qualifying show can be created by its `jambase_event_id` even when neither returns it (a metro that isn't listed, or past their result limits).

**Date.** `scheduled_date` is the date the show is scheduled for, local to the venue, as YYYY-MM-DD. It must match the show's listing at the moment the market is created. If the show has moved since you read the listing, the request returns 409 with the new date in `details`.

**Timing.** A new market's show must start more than 7 days from now, and no more than `max_days_ahead` days out (from the availability endpoint). A show whose listing gives only a date and no start time isn't offered until it has one. The 7 days hold for a market that already exists too: see [Create a market](#create-a-market).

## Find a show

Availability lists the metros whose concerts you can browse, with the number of upcoming shows in each:

```bash theme={null}
curl "https://external-api-read.demo.kalshi.co/trade-api/v2/concert_cancellation_markets/availability"
```

```json theme={null}
{
  "enabled": true,
  "covers": ["postponed", "cancelled", "either"],
  "max_days_ahead": 180,
  "metros": [
    { "id": "jambase:1", "name": "New York", "latitude": 40.6943, "longitude": -73.9249, "upcoming_shows": 1482 }
  ]
}
```

Pass `date_from` and `date_to` (YYYY-MM-DD, both inclusive) to count only the shows in those dates.

List a metro's concerts, soonest first, 50 to a page:

```bash theme={null}
curl "https://external-api-read.demo.kalshi.co/trade-api/v2/concert_cancellation_markets/concerts?metro_id=jambase:1&date_from=<YYYY-MM-DD>&date_to=<YYYY-MM-DD>" \
  -H "KALSHI-ACCESS-KEY: $KEY_ID" \
  -H "KALSHI-ACCESS-SIGNATURE: $SIGNATURE" \
  -H "KALSHI-ACCESS-TIMESTAMP: $TIMESTAMP"
```

An abbreviated example:

```json theme={null}
{
  "concerts": [
    {
      "jambase_event_id": "jambase:16543035",
      "name": "Example Band at Example Hall",
      "headliner": "Example Band",
      "lineup": ["Example Band", "Opening Act"],
      "venue_name": "Example Hall",
      "city": "New York",
      "region": "NY",
      "country": "US",
      "timezone": "America/New_York",
      "scheduled_date": "2026-11-20",
      "start_time": "2026-11-20T20:00:00",
      "markets": [
        {
          "cover": "postponed",
          "event_ticker": "KXRFQCONCERTP-JB16543035-26NOV20",
          "market_ticker": "KXRFQCONCERTP-JB16543035-26NOV20-PPD"
        }
      ]
    }
  ],
  "page": 1,
  "total_pages": 20
}
```

* `scheduled_date` and `start_time` are local to the venue, in `timezone`. `start_time` has no UTC offset. A show whose start time isn't announced yet isn't listed.
* `markets` has one entry per offered cover, with the tickers the show has or would get. A ticker listed here names a market that may not exist yet, so create it before sending an RFQ.
* Read further pages with `page`, up to `total_pages`. A listing holds at most 20 pages (1,000 shows), so narrow the dates to reach later shows in a busy metro.

`GET /concert_cancellation_markets/concerts/search?q=<name>` returns up to 50 concerts in the same shape, normally across the metros that availability lists. While the exchange's concert catalog is still loading, a search goes to JamBase directly and can return shows in other US metros too. `q` is matched against the acts on the bill and may also match venues and cities. Both endpoints need authentication and return only shows a market can still be created for.

## Create a market

```bash theme={null}
curl -X POST https://external-api.demo.kalshi.co/trade-api/v2/concert_cancellation_markets \
  -H "KALSHI-ACCESS-KEY: $KEY_ID" \
  -H "KALSHI-ACCESS-SIGNATURE: $SIGNATURE" \
  -H "KALSHI-ACCESS-TIMESTAMP: $TIMESTAMP" \
  -H "Content-Type: application/json" \
  -d '{
    "jambase_event_id": "jambase:16543035",
    "scheduled_date": "2026-11-20",
    "cover": "postponed"
  }'
```

```json theme={null}
{
  "cover": "postponed",
  "event_ticker": "KXRFQCONCERTP-JB16543035-26NOV20",
  "market_ticker": "KXRFQCONCERTP-JB16543035-26NOV20-PPD",
  "created": true
}
```

Sign the request like any other authenticated request (see [Quick Start: Authenticated Requests](https://docs.kalshi.com/getting_started/quick_start_authenticated_requests.md)), and take `jambase_event_id` and `scheduled_date` from a listing or search result.

The same request returns the same market, with `created: false` once it exists, while its show is more than 7 days away. You can call it before each RFQ. Inside those 7 days the request returns 409, as it would for a new market, because the call is how you get a market to send an RFQ on. The 7 days are counted to the market's `close_time` or to the show's start as now listed, whichever is earlier: a market created while the listing gave only a date closes one minute before the start of that day at the venue, so its last day of requests ends 7 days before that. The market itself is unaffected: it stays open until its `close_time`, your positions in it are unchanged, `GET /markets/{ticker}` still returns it, and it settles as described below.

Further out, an existing market is usually returned even when new markets are no longer offered, but not where creation or its cover is switched off: that returns 409. A market created a moment ago may not be readable yet: if `GET /markets/{ticker}` returns 404 right after creation, retry.

Then request quotes on it with `POST /communications/rfqs`:

```json theme={null}
{
  "market_ticker": "KXRFQCONCERTP-JB16543035-26NOV20-PPD",
  "contracts_fp": "100.00",
  "rest_remainder": false
}
```

Sizing, quoting, acceptance, and timing follow [Request for Quote (RFQ)](https://docs.kalshi.com/getting_started/rfqs.md). These markets use the shorter High Volatility Market windows: a maker has 3 seconds to confirm an accepted quote, and execution can start 1 second after that. Execution can still fail (for example, a post-only maker order that would cross), so take the outcome from the execution event or your fills, not from the timing.

## Tickers

A ticker fully defines its market, so a maker can tell what an RFQ is for from the ticker alone.

`KXRFQCONCERTP-JB16543035-26NOV20-PPD`

| Segment | Example | Meaning |
| - | - | - |
| Series | `KXRFQCONCERTP` | The cover (see the table above) |
| Show | `JB16543035` | The JamBase event id: `jambase:16543035` |
| Scheduled date | `26NOV20` | `YYMONDD`, local to the venue: November 20, 2026 |
| Cover | `PPD` | `PPD` postponed, `CXL` canceled, `OFF` either |

The first three segments are the event ticker. Each event holds one market, so a show with all three covers has three events, one in each series.

The market's `title` names the act, venue, date, and venue-local start time, and `rules_primary` states the show and what resolves it to Yes in words.

## Finding these markets

Series starting with `KXRFQ` are left out of unscoped listings, so that markets created for one request don't crowd out everything else:

* `GET /markets` and `GET /historical/markets` skip them unless the request sets `series_ticker`, `event_ticker` or `tickers` to one of them. On `GET /markets`, `mve_filter=exclude` skips them even then. `GET /historical/markets` takes only one of those four filters at a time.
* `GET /markets/trades` and `GET /historical/trades` skip their trades unless the request sets `ticker`.
* `GET /events` leaves them out, including when the request sets `series_ticker` to one of their series. `GET /series` leaves their series out.
* The WebSocket `trade` and `ticker` channels deliver them only to subscriptions that list the market. `market_lifecycle_v2` leaves them out; `cover_market_lifecycle` carries their lifecycle.

Fetching one by ticker works as for any market: `GET /markets/{ticker}`, `GET /events/{event_ticker}`, and `GET /series/{series_ticker}`.

## Settlement

* The market's period runs from when it was created until the show is scheduled to start, or, for a market created before shows without a start time stopped being offered, until the start of the scheduled day at the venue. Trading stops one minute before that (`close_time`).
* The outcome depends on what the show's JamBase listing **first shows within that period**. Kalshi keeps a record of the listing over that time and determines the market from it. A change the listing first shows in the last minute, after trading has stopped and before the show's scheduled start, still counts.
* A cancellation or postponement first shown in that time counts, whatever the listing says afterwards: a show that is postponed and later reinstated was postponed. One first shown after the period doesn't count.

| What the listing showed within the period | `postponed` | `cancelled` | `either` |
| - | - | - | - |
| No cancellation or postponement | No | No | No |
| Postponed, or moved to a later date | Yes | No | Yes |
| Canceled | No | Yes | Yes |
| Postponed, then canceled | Yes | Yes | Yes |

* A new start time on the scheduled date, or within six hours of the scheduled start, is not a postponement. A change of supporting acts, or a move to a venue within 50 miles, is neither a postponement nor a cancellation.
* The removal of the listing is not by itself a cancellation or postponement: what it showed before governs.
* Kalshi reads the listing every few minutes. A change that the listing shows and withdraws between two readings is not seen, so that interval is the precision of "first shown within the period".
* The market is determined on or after `expected_expiration_time`: 12 hours after the scheduled date has ended in the venue's time zone. Nothing the listing first shows after the period changes the outcome.
* A market is determined No without review only when the listing stayed exactly as it was when the market was created, at every reading through the end of its period. Any change to the listing's status, date, time, venue, or bill within the period is reviewed by the exchange before the market is determined, as is a listing that is removed or merged, or a change that can't be placed before or after the end of the period. No market is determined Yes without that review. Where a show is canceled or postponed, the exchange reviews the cause before any of its markets is determined, including those the change doesn't pay: a cancellation or postponement caused by an excluded disruption is resolved as the contract's Excluded Disruptions terms provide, which can mean a last fair price rather than Yes or No. `latest_expiration_time` is 10:00 AM ET one week after the final day of the market's period: the day, at the venue (the time zone the market's rules state its period in), of the last moment before the show's scheduled start. A market on a show starting at 7:30 PM ET on November 25 has a `latest_expiration_time` of 10:00 AM ET on December 2. That day is the day of `close_time` except for a show listed to start within the first minute after midnight, whose period ends on the day it starts. `expected_expiration_time` is never later.

Each market's `rules_primary` and `rules_secondary` carry the full terms.

## Limits and errors

The create endpoint is charged against your write [rate limit](https://docs.kalshi.com/getting_started/rate_limits.md), and the listing and search against your read limit. Creation and search limits are separate from request-rate limits.

| Status | `code` | What's going on |
| - | - | - |
| 400 | `bad_request` | The body isn't valid JSON, or a field has the wrong type |
| 400 | `missing_parameters` | A required body field is missing or empty |
| 400 | `invalid_parameters` | The request can't be served as sent: an unknown cover or metro, an id that isn't `jambase:<id>`, a `scheduled_date` that isn't YYYY-MM-DD, a `date_to` before `date_from` on the concert listing, or a show scheduled further ahead than `max_days_ahead` |
| 404 | `not_found` | JamBase has no show with that id |
| 409 | `concert_cancellation_market_unavailable` | Valid, but not offered: concert markets or the cover are switched off, the show is now listed on another date, has already been canceled or postponed, starts in 7 days or less (whether or not its market already exists), isn't a concert, is at a venue smaller than those offered, or its market has closed |
| 429 | `concert_cancellation_market_limit_exceeded` | Your account's limit on new concert markets in a rolling 24 hours was reached. A request that returns an existing market (`created: false`) never counts toward it. Retrying at once doesn't help |
| 429 | `concert_search_limit_exceeded` | The limit on searches across all users was reached. Browse by metro instead, or retry later |
| 429 | `too_many_requests` | Your API rate limit |
| 503 | `service_unavailable` | The concert listing couldn't be read just now. Retry later |

The specific reason is in the error's `details` when there is one; a rate-limit error can come without it. A query parameter on the listing, search, or availability endpoints that is missing or of the wrong form (a date that isn't YYYY-MM-DD, a `page` outside 1 to 20, a `q` shorter than 2 or longer than 80 characters) returns 400 before the request is looked at further. Such a 400 comes before authentication, with a body of the form `{"msg": "<reason>"}` and no `error` object. A listing or search request that passes that check but still can't be served, such as an unknown `metro_id`, a `date_to` before `date_from`, or a `q` too short once surrounding spaces are removed, is refused after authentication with `invalid_parameters` in the usual `error` object. The `bad_request` 400 for a body that can't be read carries `code`, `message`, and `details` at the top level, not under `error`.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.