---
url: https://docs.kalshi.com/margin-rest/market/get-markets
lastmod: 2026-12-30T15:39:00.113Z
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

> Endpoint for listing available margin markets.



## OpenAPI

````yaml /perps_openapi.yaml get /margin/markets
openapi: 3.0.0
info:
  title: Kalshi Trade API Manual Endpoints
  version: 0.0.1
  description: >-
    Manually defined OpenAPI spec for endpoints being migrated to spec-first
    approach
servers:
  - url: https://external-api.kalshi.com/trade-api/v2
    description: >-
      Production trading (POST, PUT, DELETE). For GET, use
      https://external-api-read.kalshi.com/trade-api/v2
  - url: https://external-api.demo.kalshi.co/trade-api/v2
    description: >-
      Demo trading (POST, PUT, DELETE). For GET, use
      https://external-api-read.demo.kalshi.co/trade-api/v2
  - url: https://api.elections.kalshi.com/trade-api/v2
    description: Production reads and writes
  - url: https://demo-api.kalshi.co/trade-api/v2
    description: Demo reads and writes
security: []
tags:
  - name: account
    description: Account information endpoints
  - name: fcm
    description: FCM member specific endpoints
  - name: exchange
    description: Exchange status and information endpoints
  - name: market
    description: Market data endpoints
  - name: orders
    description: Order management endpoints
  - name: order-groups
    description: Order group management endpoints
  - name: portfolio
    description: Portfolio and balance information endpoints
  - name: risk
    description: Margin risk metrics, parameters, and limits
  - name: funding
    description: Funding rates and payment history
  - name: fees
    description: Margin fee schedule
  - name: exit-triggers
    description: Stop-loss, take-profit, and trailing-stop triggers on margin positions
paths:
  /margin/markets:
    get:
      tags:
        - market
      summary: Get Markets
      description: Endpoint for listing available margin markets.
      operationId: GetMarginMarkets
      parameters:
        - in: query
          name: status
          required: false
          schema:
            $ref: '#/components/schemas/MarginMarketStatus'
          x-go-type-skip-optional-pointer: true
          description: Filter by market status (e.g. active, inactive, finalized)
        - name: tickers
          in: query
          required: false
          description: >-
            Comma-separated list of margin market tickers to return (maximum
            100). Tickers that are not margin markets are ignored.
          schema:
            type: array
            items:
              type: string
              minLength: 1
              maxLength: 200
            maxItems: 100
          style: form
          explode: false
          x-go-type-skip-optional-pointer: true
          x-oapi-codegen-extra-tags:
            validate: omitempty,max=100,dive,required,max=200
      responses:
        '200':
          description: Markets retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetMarginMarketsResponse'
        '400':
          $ref: '#/components/responses/BadRequestError'
        '429':
          $ref: '#/components/responses/RateLimitError'
        '500':
          $ref: '#/components/responses/InternalServerError'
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
  schemas:
    MarginMarketStatus:
      type: string
      enum:
        - inactive
        - active
        - finalized
      description: The status of a margin market
    GetMarginMarketsResponse:
      type: object
      required:
        - markets
      properties:
        markets:
          type: array
          items:
            $ref: '#/components/schemas/MarginMarket'
    MarginMarket:
      type: object
      required:
        - ticker
        - status
        - title
        - underlying_ticker
        - contract_size
        - reporting_contract_size
        - underlying_multiplier
        - tick_size
        - fractional_trading_enabled
        - minimum_quantity
        - schedule
        - exchange_index
        - market_version
        - funding_deadband
        - funding_cap
        - funding_limit_unit
        - funding_invalid_premium_handling
        - halt_sources
      properties:
        market_id:
          type: string
          description: >-
            Stable market UUID. Remains unchanged when the market ticker is
            renamed.
        ticker:
          type: string
        title:
          type: string
        underlying_ticker:
          type: string
          description: >-
            Ticker of the market's underlying. For stock perps it is the stock's
            ticker, for example `AAPL`. For other markets it is the symbol of
            the index or price feed the market tracks, for example `BRTI`. Empty
            when the market has no underlying.
        expiration_ts:
          type: string
          format: date-time
          description: >-
            Scheduled expiration time in RFC 3339 format. Omitted for markets
            without an expiration.
        market_version:
          type: integer
          format: int32
          description: >-
            The market's current version. It starts at 1. It increases when a
            stock split is applied, and after a corporate action that halts the
            market it increases at the scheduled start of the market's pre-open
            session, or when the corporate action halt is released if no
            pre-open session is scheduled. Pass it as market_version when
            creating an order to have the order rejected if the version has
            changed since you read it.
        exchange_index:
          type: integer
          deprecated: true
          description: >-
            Deprecated: has no effect on order groups or rate limits. This field
            will be removed.
        contract_size:
          type: string
          description: >-
            Size of one contract in the market's underlying units, as a
            fixed-point number with 6 decimal places. Prices are per contract,
            and track the underlying asset's price × `underlying_multiplier` ×
            `contract_size`.
        reporting_contract_size:
          type: string
          description: >-
            Size of the contract in the market's filed product specification, in
            the same units as `contract_size`, as a fixed-point number with 6
            decimal places.
        underlying_multiplier:
          type: string
          description: >-
            How many of the underlying asset make up one underlying unit, as a
            fixed-point number with 6 decimal places. For example, `1000.000000`
            on a market whose unit is a thousand of the asset.
        tick_size:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Smallest price increment, in dollars, across the market's price
            ranges. A market can use a larger increment in some ranges, so not
            every multiple of `tick_size` is a valid order price.
        status:
          $ref: '#/components/schemas/MarginMarketStatus'
        fractional_trading_enabled:
          type: boolean
          description: >-
            Whether fractional trading is enabled for this market. When false,
            order counts must be whole numbers of contracts.
        minimum_quantity:
          $ref: '#/components/schemas/FixedPointCount'
          description: Minimum order quantity in contracts.
          example: '1.00'
        leverage_estimate:
          type: number
          format: double
          description: >
            Leverage estimate (1 / margin_rate) evaluated at a small
            retail-sized notional position. Actual leverage may be lower for
            larger positions as the liquidation margin rate grows with size.
            Null when margin config or price data is unavailable.
        leverage_estimates:
          type: object
          additionalProperties:
            type: number
            format: double
          description: >
            Leverage estimates (1 / margin_rate) keyed by notional position size
            in dollars ("1000", "10000", "100000", "1000000"). Leverage
            decreases at larger notionals as the liquidation margin rate grows
            with size. Null when margin config or price data is unavailable.
        long_leverage_estimates:
          type: object
          additionalProperties:
            type: number
            format: double
          description: >
            Leverage estimates for a long position, keyed by the same notional
            position sizes as leverage_estimates. 
        short_leverage_estimates:
          type: object
          additionalProperties:
            type: number
            format: double
          description: >
            Leverage estimates for a short position, keyed by the same notional
            position sizes as long_leverage_estimates.
        price:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Last trade price in dollars. Spread-leg executions do not update
            this price.
        volume:
          $ref: '#/components/schemas/FixedPointCount'
          description: One sided total trade volume.
        volume_notional_value_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Total notional value of one sided trade volume in dollars.
        open_interest:
          $ref: '#/components/schemas/FixedPointCount'
          description: One sided open interest.
        open_interest_notional_value_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Total notional value of one sided open interest in dollars.
        volume_24h:
          $ref: '#/components/schemas/FixedPointCount'
          description: One sided trade volume in the last 24 hours.
        taker_long_volume_24h:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            Number of contracts traded in the last 24 hours where the taker was
            the buyer.
        taker_short_volume_24h:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            Number of contracts traded in the last 24 hours where the taker was
            the seller.
        volume_24h_notional_value_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Total notional value of one sided trade volume in the last 24 hours
            in dollars.
        bid:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Best bid price in dollars. `0.0000` when there is no bid, so check
            `bid_size_fp` before using it.
        bid_size_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            Total number of contracts resting at the best bid price, as a
            fixed-point count string. Zero when there is no bid. Omitted when
            market stats are unavailable.
        ask:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Best ask price in dollars. When there is no ask this is a
            placeholder, not a price (`922337203685477.5807` or `0.0000`), so
            check `ask_size_fp` before using it.
        ask_size_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            Total number of contracts resting at the best ask price, as a
            fixed-point count string. Zero when there is no ask. Omitted when
            market stats are unavailable.
        settlement_mark_price:
          $ref: '#/components/schemas/TickerPrice'
          description: >
            Running estimate of the settlement mark price, refreshed every few
            seconds. The mark applied at each 12:00 PM and 4:00 PM ET settlement
            is computed separately at that time and can differ from this
            estimate. Clearing members can read the applied marks from [`GET
            /margin/settlement_prices`](/api-reference/get-settlement-prices).
        liquidation_mark_price:
          $ref: '#/components/schemas/TickerPrice'
          description: Mark price used for liquidation.
        reference_price:
          $ref: '#/components/schemas/TickerPrice'
          description: Underlying reference price, scaled per contract.
        asset_class:
          type: string
          description: >
            Asset class grouping for this market. New asset classes may be added
            over time. Omitted when the market has no assigned class.
        image_url:
          type: string
          x-omitempty: true
          x-go-type-skip-optional-pointer: true
          description: >
            URL of an image for this market, such as the logo of its underlying
            asset. Omitted when the market has no image.
          example: >-
            https://assets.kalshi.com/app_casual/margin_images/2026-09-24/KXBTCPERP.webp
        product_metadata:
          type: object
          additionalProperties: true
          x-omitempty: true
          x-go-type-skip-optional-pointer: true
          description: Public metadata for this market.
          example:
            important_info:
              markdown: >-
                **Important information:** Review this market's trading
                schedule.
        schedule:
          $ref: '#/components/schemas/MarginMarketSchedule'
        funding_deadband:
          type: number
          format: double
          minimum: 0
          description: >-
            Funding deadband configured at market creation, expressed in
            funding_limit_unit.
        funding_cap:
          type: number
          format: double
          minimum: 0
          description: >-
            Funding cap configured at market creation, expressed in
            funding_limit_unit.
        funding_limit_unit:
          type: string
          enum:
            - percentage
            - dollar
          x-go-type-skip-optional-pointer: true
          description: Unit for the funding limits configured at market creation.
        halt_sources:
          type: array
          items:
            type: string
          x-go-type-skip-optional-pointer: true
          description: >-
            Why the market is halted. A market that has never opened carries
            "initial_setup"; one halted for a corporate action carries
            "corporate_action". Empty means the market is not halted or its
            reason has not been observed, so do not read it as proof the market
            is live.
        funding_invalid_premium_handling:
          type: string
          enum:
            - dampen
            - exclude
          x-enum-varnames:
            - MarginMarketFundingInvalidPremiumHandlingDampen
            - MarginMarketFundingInvalidPremiumHandlingExclude
          x-go-type-skip-optional-pointer: true
          description: >-
            How funding averages a bar with no premium (no orderbook sample or
            no index price anywhere in the bar, or a trading halt during it),
            configured at market creation. dampen counts the bar as a premium of
            0; exclude leaves it out of the average.
    ErrorResponse:
      type: object
      properties:
        code:
          type: string
          description: Error code
        message:
          type: string
          description: Human-readable error message
        details:
          type: string
          description: Additional details about the error, if available
    FixedPointDollars:
      type: string
      description: >-
        Fixed-point US dollar string. Most request fields accept 2-4 decimal
        places (e.g., "0.56", "0.5600"); responses emit up to 6. Order prices
        for a given market must fall on that market's price grid. `tick_size` is
        the smallest increment on that grid; a market can use a larger increment
        in some price ranges, so a multiple of `tick_size` is not always a valid
        price.
      example: '0.5600'
    FixedPointCount:
      type: string
      description: >-
        Fixed-point contract count string (2 decimals, e.g., "10.00"; referred
        to as "fp" in field names). Requests accept 0-2 decimal places (e.g.,
        "10", "10.0", "10.00"); responses always emit 2 decimals. A market whose
        `fractional_trading_enabled` is false trades whole contracts only.
        There, an order for a fractional count (e.g., "2.50") is rejected with
        HTTP 400 and error code `invalid_order_size`, and an amend or decrease
        that would leave a fractional count is rejected with HTTP 400 and error
        code `invalid_amend_quantity_for_order`.
      example: '10.00'
    TickerPrice:
      type: object
      required:
        - price
        - ts_ms
      properties:
        price:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Price in dollars.
        ts_ms:
          type: integer
          format: int64
          description: Source timestamp in epoch milliseconds.
    MarginMarketSchedule:
      type: object
      nullable: true
      description: >-
        Current market trading schedule. Null for markets that trade 24/7,
        except while one is in a pre-open session, halted or waiting for its
        first open, and the pre-open data could be read.
      required:
        - is_open
        - next_close_ts
        - next_open_ts
        - is_pre_open
        - next_pre_open_ts
        - pre_open
      properties:
        is_open:
          type: boolean
          description: >-
            Whether the market is currently open for trading. False while its
            trading hours keep it closed, and while it is in a pre-open session,
            halted or waiting for its first open, when the pre-open data is
            available.
        next_close_ts:
          type: integer
          format: int64
          nullable: true
          description: >-
            Unix timestamp in seconds for the next scheduled close. Null while
            closed.
        next_open_ts:
          type: integer
          format: int64
          nullable: true
          description: >-
            Unix timestamp in seconds for the next scheduled open. For a market
            in a pre-open session, the session's end or the market's first open,
            whichever is later, or the end of a scheduled closure that overlaps
            that time or follows it without a gap. Null while open.
        is_pre_open:
          type: boolean
          description: >-
            Whether pre-open order rules apply to the market now. Under them
            non-crossing limit orders that can rest, with or without an
            expiration, can be placed, amended, and canceled but nothing
            executes. True while the market is in a pre-open session, even if
            its trading hours have opened. False once the market's close time
            has passed. False while the market is open, also when `pre_open`
            describes a scheduled session that has started and the market has
            not entered, and false when the pre-open data could not be read.
        next_pre_open_ts:
          type: integer
          format: int64
          nullable: true
          description: >-
            Unix timestamp in seconds for the start of the next pre-open
            session. Null once the session has started and when none is
            scheduled.
        pre_open:
          $ref: '#/components/schemas/MarginMarketPreOpen'
    MarginMarketPreOpen:
      type: object
      nullable: true
      description: >-
        The pre-open session the market has entered, otherwise the earliest
        session scheduled for the market or its asset class that has not ended,
        shown until that session's end. That session may already be running
        while the market trades. Sessions scheduled for the market itself
        replace its asset class's sessions that have the same origin. A market
        enters a session only while it is not trading, which can be after
        `start_ts`. A halt ends the current session early. The session continues
        if trading hours open before it ends. Trading still depends on the
        market's first open and its trading hours. `is_pre_open` says whether
        its order rules apply now. Null when none is scheduled or the pre-open
        data could not be read.
      required:
        - start_ts
        - end_ts
        - reference_width_bps
        - top_of_book_width_bps
      properties:
        start_ts:
          type: integer
          format: int64
          description: Unix timestamp in seconds for the start of the session.
        end_ts:
          type: integer
          format: int64
          description: Unix timestamp in seconds for the scheduled end of the session.
        reference_width_bps:
          type: integer
          format: int64
          description: >-
            The width of the pre-open session's price band around the reference
            price, in basis points of that reference price. How far above the
            reference price a bid may be priced during the session, and how far
            below it an ask. 5000 allows a bid up to one and a half times the
            reference price and an ask down to half of it. The exchange computes
            that reference price when the order arrives; it can differ from the
            market's `reference_price`. 0 when the market's asset class or
            current price grid has no such band. A non-zero width limits nothing
            while the market has no recent reference price.
        top_of_book_width_bps:
          type: integer
          format: int64
          description: >-
            The width of the pre-open session's price band around the top of
            book, in basis points of the opposite side's best price. At 5000 it
            caps a bid at one and a half times the best ask and floors an ask at
            half the best bid, each with at least 1,000 ticks of room. When the
            opposite side is empty the band is measured from the reference price
            instead. The width only limits the price, so an order inside it is
            still refused with `pre_open_cross` if it is at or through the best
            price on the other side. 0 when the market's asset class or current
            price grid has no such band.
  responses:
    BadRequestError:
      description: Bad request - invalid input
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    RateLimitError:
      description: >-
        Rate limit exceeded. The default cost is 10 tokens per request. Use GET
        /trade-api/v2/account/endpoint_costs to list non-default endpoint costs.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.