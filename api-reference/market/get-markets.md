---
url: https://docs.kalshi.com/api-reference/market/get-markets
lastmod: 2026-12-31T09:45:20.713Z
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

# Get Markets

> Endpoint for getting data about multiple markets, with optional filters.

 Filter by market status with `status`. Possible values: `unopened`, `open`, `paused`, `closed`, `settled`. Leave empty to return markets with any status. These filter values are not the values of a market's `status` field; see [Market Lifecycle](https://docs.kalshi.com/getting_started/market_lifecycle) for how they map.
 - Only one `status` filter may be supplied at a time.
 - Timestamp filters will be mutually exclusive from other timestamp filters and certain status filters.

 | Compatible Timestamp Filters | Additional Status Filters| Extra Notes |
 |------------------------------|--------------------------|-------------|
 | min_created_ts, max_created_ts | `unopened`, `open`, `paused`, *empty* | |
 | min_close_ts, max_close_ts | `closed`, *empty* | |
 | min_settled_ts, max_settled_ts | `settled`, *empty* | |
 | min_updated_ts, max_updated_ts | *empty* | Incompatible with all filters besides `mve_filter=exclude`. May be combined with `series_ticker`, which requires `mve_filter=exclude` |

 Markets that settled before the historical cutoff are only available via `GET /historical/markets`. See [Historical Data](https://docs.kalshi.com/getting_started/historical_data) for details.

 Paging and ordering:
 - When `event_ticker` or `tickers` is the only filter (no `status`, `series_ticker`, timestamp filter, `mve_filter`, or `cursor`), every matching market is returned in one response, in no guaranteed order. `limit` is not applied and the returned `cursor` is empty.
 - Otherwise results are sorted by creation time, newest first, with these exceptions. With `min_updated_ts` or `max_updated_ts` they are sorted by last update time, oldest first. When neither `event_ticker` nor `tickers` is supplied, `status=closed`, `min_close_ts` or `max_close_ts` sorts by close time, latest first, and `min_settled_ts` or `max_settled_ts` sorts by settlement time, latest first. A request that supplies `event_ticker` or `tickers` together with another filter is sorted by creation time, even when that filter is `status=closed` or a close-time or settlement-time filter. The unpaged case above, where `event_ticker` or `tickers` is the only filter, has no guaranteed order.
 - A market whose close time changes while you page through a listing sorted by close time can be skipped or returned twice. Deduplicate by `ticker`.
 - A `cursor` that cannot be decoded is ignored and the first page is returned, with no error. Pass the cursor exactly as it was returned, and stop when the returned `cursor` is empty.

 Responses are cached for a short time, so prices, sizes, and `status` can lag the exchange by several seconds, and filtered listings can lag longer than a read of a single market. Use the [WebSocket API](https://docs.kalshi.com/websockets/websocket-connection) when you need current state.




## OpenAPI

````yaml /openapi.yaml get /markets
openapi: 3.0.0
info:
  title: Kalshi Trade API Manual Endpoints
  version: 3.43.0
  description: >-
    Manually defined OpenAPI spec for endpoints being migrated to spec-first
    approach
servers:
  - url: https://external-api.kalshi.com/trade-api/v2
    description: >-
      Production trading (POST, PUT, DELETE). For GET, use
      https://external-api-read.kalshi.com/trade-api/v2
  - url: https://api.elections.kalshi.com/trade-api/v2
    description: Production reads and writes
  - url: https://external-api.demo.kalshi.co/trade-api/v2
    description: >-
      Demo trading (POST, PUT, DELETE). For GET, use
      https://external-api-read.demo.kalshi.co/trade-api/v2
  - url: https://demo-api.kalshi.co/trade-api/v2
    description: Demo reads and writes
security: []
tags:
  - name: api-keys
    description: API key management endpoints
  - name: orders
    description: Order management endpoints
  - name: order-groups
    description: Order group management endpoints
  - name: portfolio
    description: Portfolio and balance information endpoints
  - name: communications
    description: Request-for-quote (RFQ) endpoints
  - name: multivariate
    description: Multivariate event collection endpoints
  - name: exchange
    description: Exchange status and information endpoints
  - name: live-data
    description: Live data endpoints
  - name: markets
    description: Market data endpoints
  - name: milestone
    description: Milestone endpoints
  - name: search
    description: Search and filtering endpoints
  - name: incentive-programs
    description: Incentive program endpoints
  - name: fcm
    description: FCM member specific endpoints
  - name: events
    description: Event endpoints
  - name: structured-targets
    description: Structured targets endpoints
paths:
  /markets:
    get:
      tags:
        - market
      summary: Get Markets
      description: |
        Endpoint for getting data about multiple markets, with optional filters.

         Filter by market status with `status`. Possible values: `unopened`, `open`, `paused`, `closed`, `settled`. Leave empty to return markets with any status. These filter values are not the values of a market's `status` field; see [Market Lifecycle](https://docs.kalshi.com/getting_started/market_lifecycle) for how they map.
         - Only one `status` filter may be supplied at a time.
         - Timestamp filters will be mutually exclusive from other timestamp filters and certain status filters.

         | Compatible Timestamp Filters | Additional Status Filters| Extra Notes |
         |------------------------------|--------------------------|-------------|
         | min_created_ts, max_created_ts | `unopened`, `open`, `paused`, *empty* | |
         | min_close_ts, max_close_ts | `closed`, *empty* | |
         | min_settled_ts, max_settled_ts | `settled`, *empty* | |
         | min_updated_ts, max_updated_ts | *empty* | Incompatible with all filters besides `mve_filter=exclude`. May be combined with `series_ticker`, which requires `mve_filter=exclude` |

         Markets that settled before the historical cutoff are only available via `GET /historical/markets`. See [Historical Data](https://docs.kalshi.com/getting_started/historical_data) for details.

         Paging and ordering:
         - When `event_ticker` or `tickers` is the only filter (no `status`, `series_ticker`, timestamp filter, `mve_filter`, or `cursor`), every matching market is returned in one response, in no guaranteed order. `limit` is not applied and the returned `cursor` is empty.
         - Otherwise results are sorted by creation time, newest first, with these exceptions. With `min_updated_ts` or `max_updated_ts` they are sorted by last update time, oldest first. When neither `event_ticker` nor `tickers` is supplied, `status=closed`, `min_close_ts` or `max_close_ts` sorts by close time, latest first, and `min_settled_ts` or `max_settled_ts` sorts by settlement time, latest first. A request that supplies `event_ticker` or `tickers` together with another filter is sorted by creation time, even when that filter is `status=closed` or a close-time or settlement-time filter. The unpaged case above, where `event_ticker` or `tickers` is the only filter, has no guaranteed order.
         - A market whose close time changes while you page through a listing sorted by close time can be skipped or returned twice. Deduplicate by `ticker`.
         - A `cursor` that cannot be decoded is ignored and the first page is returned, with no error. Pass the cursor exactly as it was returned, and stop when the returned `cursor` is empty.

         Responses are cached for a short time, so prices, sizes, and `status` can lag the exchange by several seconds, and filtered listings can lag longer than a read of a single market. Use the [WebSocket API](https://docs.kalshi.com/websockets/websocket-connection) when you need current state.
      operationId: GetMarkets
      parameters:
        - $ref: '#/components/parameters/MarketLimitQuery'
        - $ref: '#/components/parameters/CursorQuery'
        - $ref: '#/components/parameters/SingleEventTickerQuery'
        - $ref: '#/components/parameters/SeriesTickerQuery'
        - $ref: '#/components/parameters/MinCreatedTsQuery'
        - $ref: '#/components/parameters/MaxCreatedTsQuery'
        - $ref: '#/components/parameters/MinUpdatedTsQuery'
        - $ref: '#/components/parameters/MaxUpdatedTsQuery'
        - $ref: '#/components/parameters/MaxCloseTsQuery'
        - $ref: '#/components/parameters/MinCloseTsQuery'
        - $ref: '#/components/parameters/MinSettledTsQuery'
        - $ref: '#/components/parameters/MaxSettledTsQuery'
        - $ref: '#/components/parameters/MarketStatusQuery'
        - $ref: '#/components/parameters/TickersQuery'
        - $ref: '#/components/parameters/MveFilterQuery'
      responses:
        '200':
          description: Markets retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetMarketsResponse'
        '400':
          description: Bad request
        '401':
          description: Unauthorized
        '500':
          description: Internal server error
      servers:
        - url: https://external-api-read.kalshi.com/trade-api/v2
          description: Production reads
        - url: https://api.elections.kalshi.com/trade-api/v2
          description: Production reads and writes
        - url: https://external-api-read.demo.kalshi.co/trade-api/v2
          description: Demo reads
        - url: https://demo-api.kalshi.co/trade-api/v2
          description: Demo reads and writes
components:
  parameters:
    MarketLimitQuery:
      name: limit
      in: query
      description: Number of results per page. Defaults to 100. Maximum value is 1000.
      schema:
        type: integer
        format: int64
        minimum: 0
        maximum: 1000
        default: 100
        x-oapi-codegen-extra-tags:
          validate: omitempty,gte=0,lte=1000
    CursorQuery:
      name: cursor
      in: query
      description: >-
        Pagination cursor. Use the cursor value returned from the previous
        response to get the next page of results. Leave empty for the first
        page.
      schema:
        type: string
        x-go-type-skip-optional-pointer: true
    SingleEventTickerQuery:
      name: event_ticker
      in: query
      description: Event ticker to filter by. Only a single event ticker is supported.
      schema:
        type: string
        x-go-type-skip-optional-pointer: true
    SeriesTickerQuery:
      name: series_ticker
      in: query
      description: Filter by series ticker
      schema:
        type: string
        x-go-type-skip-optional-pointer: true
    MinCreatedTsQuery:
      name: min_created_ts
      in: query
      description: Return markets created at or after this Unix timestamp (in seconds).
      schema:
        type: integer
        format: int64
    MaxCreatedTsQuery:
      name: max_created_ts
      in: query
      description: Return markets created at or before this Unix timestamp (in seconds).
      schema:
        type: integer
        format: int64
    MinUpdatedTsQuery:
      name: min_updated_ts
      in: query
      description: >-
        Return markets with metadata updated later than this Unix timestamp (in
        seconds). Tracks non-trading changes only. May be combined with
        max_updated_ts and mve_filter=exclude. May also be combined with
        series_ticker, which requires mve_filter=exclude. Incompatible with
        other filters.
      schema:
        type: integer
        format: int64
    MaxUpdatedTsQuery:
      name: max_updated_ts
      in: query
      description: >-
        Return markets with metadata updated at or before this Unix timestamp
        (in seconds). Tracks non-trading changes only. May be combined with
        min_updated_ts and mve_filter=exclude. May also be combined with
        series_ticker, which requires mve_filter=exclude. Incompatible with
        other filters.
      schema:
        type: integer
        format: int64
    MaxCloseTsQuery:
      name: max_close_ts
      in: query
      description: >-
        Return markets whose close time is at or before this Unix timestamp (in
        seconds).
      schema:
        type: integer
        format: int64
    MinCloseTsQuery:
      name: min_close_ts
      in: query
      description: >-
        Return markets whose close time is at or after this Unix timestamp (in
        seconds).
      schema:
        type: integer
        format: int64
    MinSettledTsQuery:
      name: min_settled_ts
      in: query
      description: Return markets settled at or after this Unix timestamp (in seconds).
      schema:
        type: integer
        format: int64
    MaxSettledTsQuery:
      name: max_settled_ts
      in: query
      description: Return markets settled at or before this Unix timestamp (in seconds).
      schema:
        type: integer
        format: int64
    MarketStatusQuery:
      name: status
      in: query
      description: >-
        Filter by market status. Leave empty to return markets with any status.
        These filter values differ from the values of a market's `status` field.
        `unopened` matches `initialized` markets whose open time has not passed,
        `open` matches `active`, `paused` matches `inactive`, `closed` matches
        markets past their close time that are not `finalized`, and `settled`
        matches `finalized`. The filter tests each market's stored status, while
        the `status` field in the response also accounts for the open and close
        times at the moment of the read, so the two can disagree. A market
        stored as `active` that has passed its close time matches both `open`
        and `closed` and is returned with `status` `closed`.
      schema:
        type: string
        enum:
          - unopened
          - open
          - paused
          - closed
          - settled
    TickersQuery:
      name: tickers
      in: query
      description: >-
        Filter by specific market tickers. Comma-separated list of market
        tickers to retrieve.
      schema:
        type: string
    MveFilterQuery:
      name: mve_filter
      in: query
      description: >-
        Filter by multivariate events (combos). 'only' returns only multivariate
        events, 'exclude' excludes multivariate events.
      schema:
        type: string
        enum:
          - only
          - exclude
  schemas:
    GetMarketsResponse:
      type: object
      required:
        - markets
        - cursor
      properties:
        markets:
          type: array
          items:
            $ref: '#/components/schemas/Market'
        cursor:
          type: string
    Market:
      type: object
      required:
        - ticker
        - event_ticker
        - market_type
        - yes_sub_title
        - no_sub_title
        - created_time
        - updated_time
        - open_time
        - close_time
        - latest_expiration_time
        - settlement_timer_seconds
        - status
        - notional_value_dollars
        - yes_bid_dollars
        - yes_ask_dollars
        - no_bid_dollars
        - no_ask_dollars
        - yes_bid_size_fp
        - yes_ask_size_fp
        - last_price_dollars
        - previous_yes_bid_dollars
        - previous_yes_ask_dollars
        - previous_price_dollars
        - volume_fp
        - volume_24h_fp
        - open_interest_fp
        - result
        - can_close_early
        - expiration_value
        - rules_primary
        - rules_secondary
        - price_level_structure
        - price_ranges
        - settlement_bounds_type
      properties:
        ticker:
          type: string
        event_ticker:
          type: string
        market_type:
          type: string
          enum:
            - binary
            - scalar
          x-enumNames:
            - MarketMarketTypeBinary
            - MarketMarketTypeScalar
          description: Identifies the type of market
        title:
          type: string
          deprecated: true
          x-go-type-skip-optional-pointer: true
        subtitle:
          type: string
          deprecated: true
          x-go-type-skip-optional-pointer: true
        yes_sub_title:
          type: string
          description: Shortened title for the yes side of this market
        no_sub_title:
          type: string
          deprecated: true
          description: >
            Deprecated. Use `yes_sub_title` instead. Equal to `yes_sub_title` on
            every market created since September 2024.
        created_time:
          type: string
          format: date-time
        updated_time:
          type: string
          format: date-time
          description: Time of the last non-trading metadata update.
        open_time:
          type: string
          format: date-time
        close_time:
          type: string
          format: date-time
        expected_expiration_time:
          type: string
          format: date-time
          nullable: true
          x-omitempty: true
          description: >-
            Time when this market is expected to expire. Never later than
            `latest_expiration_time`.
        latest_expiration_time:
          type: string
          format: date-time
          description: Latest possible time for this market to expire
        settlement_timer_seconds:
          type: integer
          description: The amount of time after determination that the market settles
        status:
          type: string
          enum:
            - initialized
            - inactive
            - active
            - closed
            - determined
            - disputed
            - amended
            - finalized
          description: >-
            The current status of the market in its lifecycle. See [Market
            Lifecycle](https://docs.kalshi.com/getting_started/market_lifecycle)
            for what each status means and how the `status` filter values of
            `GET /markets` map to these values.
        yes_bid_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Price for the highest YES buy offer on this market in dollars
        yes_bid_size_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            Total contract size of orders to buy YES at the best bid price
            (fixed-point count string).
        yes_ask_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Price for the lowest YES sell offer on this market in dollars
        yes_ask_size_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            Total contract size of orders to sell YES at the best ask price
            (fixed-point count string).
        no_bid_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Price for the highest NO buy offer on this market in dollars
        no_ask_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Price for the lowest NO sell offer on this market in dollars
        last_price_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Price for the last traded YES contract on this market in dollars
        volume_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: String representation of the market volume in contracts
        volume_24h_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: String representation of the 24h market volume in contracts
        result:
          type: string
          enum:
            - 'yes'
            - 'no'
            - scalar
            - ''
        can_close_early:
          type: boolean
        open_interest_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            String representation of the number of contracts bought on this
            market disconsidering netting
        notional_value_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: The total value of a single contract at settlement in dollars
        previous_yes_bid_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Price for the highest YES buy offer on this market a day ago in
            dollars
        previous_yes_ask_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Price for the lowest YES sell offer on this market a day ago in
            dollars
        previous_price_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Price for the last traded YES contract on this market a day ago in
            dollars
        settlement_value_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          nullable: true
          x-omitempty: true
          description: >-
            The settlement value of the YES/LONG side of the contract in
            dollars. Only filled after determination
        settlement_ts:
          type: string
          format: date-time
          nullable: true
          x-omitempty: true
          description: >-
            Timestamp when the market was settled. Only filled for settled
            markets
        settlement_bounds_type:
          type: string
          enum:
            - default
            - floor
          description: >-
            Which settlement bounds apply to this market. default means the
            market has no settlement bounds
        settlement_floor_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          nullable: true
          x-omitempty: true
          description: >-
            The lowest value the YES/LONG side of the contract can settle at in
            dollars. Only filled when settlement_bounds_type is floor
        expiration_value:
          type: string
          description: The value that was considered for the settlement
        occurrence_datetime:
          type: string
          format: date-time
          nullable: true
          description: >-
            The recorded datetime when the underlying event occurred, if
            available
        fee_waiver_expiration_time:
          type: string
          format: date-time
          nullable: true
          x-omitempty: true
          description: Time when this market's fee waiver expires
        early_close_condition:
          type: string
          nullable: true
          x-omitempty: true
          description: The condition under which the market can close early
          x-go-type-skip-optional-pointer: true
        strike_type:
          type: string
          enum:
            - greater
            - greater_or_equal
            - less
            - less_or_equal
            - between
            - functional
            - custom
            - structured
          x-omitempty: true
          description: Strike type defines how the market strike is defined and evaluated
          x-go-type-skip-optional-pointer: true
        floor_strike:
          type: number
          format: double
          nullable: true
          x-omitempty: true
          description: Minimum expiration value that leads to a YES settlement
        cap_strike:
          type: number
          format: double
          nullable: true
          x-omitempty: true
          description: Maximum expiration value that leads to a YES settlement
        custom_strike:
          type: object
          nullable: true
          x-omitempty: true
          x-go-type: json.RawMessage
          x-go-type-skip-optional-pointer: true
          description: Expiration value for each target that leads to a YES settlement
        rules_primary:
          type: string
          description: A plain language description of the most important market terms
        rules_secondary:
          type: string
          description: A plain language description of secondary market terms
        mve_collection_ticker:
          type: string
          x-omitempty: true
          description: The ticker of the multivariate event collection
          x-go-type-skip-optional-pointer: true
        mve_selected_legs:
          type: array
          x-omitempty: true
          items:
            $ref: '#/components/schemas/MveSelectedLeg'
          x-go-type-skip-optional-pointer: true
        allowed_leg_misses:
          type: integer
          minimum: 0
          description: >-
            For a combo market (`mve_collection_ticker` is set), the number of
            selected legs that may lose while the market still resolves Yes. `0`
            is a standard combo, in which every selected leg must win. The value
            is a property of the collection and never changes. Present on every
            combo market and omitted otherwise, except for a combo whose
            collection no longer exists: its rule is unknown and the field is
            omitted. Do not treat a combo without it as standard.
        primary_participant_key:
          type: string
          nullable: true
          x-omitempty: true
        price_level_structure:
          type: string
          description: >-
            Price level structure for this market, defining price ranges and
            tick sizes
        price_ranges:
          type: array
          description: Valid price ranges for orders on this market
          items:
            $ref: '#/components/schemas/PriceRange'
        is_provisional:
          type: boolean
          x-omitempty: true
          description: >-
            If true, the market may be removed after determination if there is
            no activity on it
          x-go-type-skip-optional-pointer: true
        exchange_index:
          allOf:
            - $ref: '#/components/schemas/ExchangeIndex'
          x-go-type-skip-optional-pointer: true
          x-omitempty: false
    FixedPointDollars:
      type: string
      description: >-
        Fixed-point US dollar string. Most request fields accept 2-4 decimal
        places (e.g., "0.56", "0.5600"); responses emit up to 6. Valid quote
        intervals for a given market are constrained by that market's price
        level structure.
      example: '0.5600'
    FixedPointCount:
      type: string
      description: >-
        Fixed-point contract count string (2 decimals, e.g., "10.00"; referred
        to as "fp" in field names). Requests accept 0-2 decimal places (e.g.,
        "10", "10.0", "10.00"); responses always emit 2 decimals. Fractional
        contract values (e.g., "2.50") are supported; the minimum granularity is
        0.01 contracts.
      example: '10.00'
    MveSelectedLeg:
      type: object
      properties:
        event_ticker:
          type: string
          description: Unique identifier for the selected event
          x-go-type-skip-optional-pointer: true
        market_ticker:
          type: string
          description: Unique identifier for the selected market
          x-go-type-skip-optional-pointer: true
        side:
          type: string
          description: The side of the selected market
          x-go-type-skip-optional-pointer: true
        yes_settlement_value_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          nullable: true
          x-omitempty: true
          description: >-
            The settlement value of the YES/LONG side of the contract in
            dollars. Only filled after determination
    PriceRange:
      type: object
      required:
        - start
        - end
        - step
      properties:
        start:
          type: string
          description: Starting price for this range in dollars
        end:
          type: string
          description: Ending price for this range in dollars
        step:
          type: string
          description: Price step/tick size for this range in dollars
    ExchangeIndex:
      type: integer
      description: Identifier for an exchange shard.
      example: 0

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.