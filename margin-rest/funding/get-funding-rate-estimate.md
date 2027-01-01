---
url: https://docs.kalshi.com/margin-rest/funding/get-funding-rate-estimate
lastmod: 2026-12-31T09:45:23.873Z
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

# Get Funding Rate Estimate

> Returns the estimated funding rate for the current, in-progress funding period. The value is a time-weighted average of the premium index computed over `[last_funding_time, now)`, so it continues to move as new data accumulates through the window and is only finalized at `next_funding_time`.
For markets with dollar-denominated funding limits, the estimate uses the weighted average of signed premiums in dollars per contract, truncates that average to 16 decimal places, applies the deadband and cap, and divides by the mark price.

Funding measures the premium over clock-aligned bars of one second or longer, depending on the market. The returned `premium_index` is the premium of the final bar evaluated by this estimate, captured from the same calculation inputs. Its observation timestamp can lag the computation time when input feeds are delayed. It is omitted when that bar has no available premium. The estimate remains provisional until funding is finalized.

`market_ticker`, `computed_time`, `funding_rate` and `mark_price` are omitted when no estimate is available for the market.

A `ticker` that is not a margin market returns `200` with none of the estimate fields and `next_funding_time` set to the placeholder `0001-01-01T00:00:00Z`, not `404`. A margin market that has no funding data yet returns the same response, so the placeholder means only that no funding time is available and does not identify an unknown ticker. Use Get Market, which returns `404` for an unknown ticker, to check that a ticker is a margin market.




## OpenAPI

````yaml /perps_openapi.yaml get /margin/funding_rates/estimate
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
  /margin/funding_rates/estimate:
    get:
      tags:
        - funding
      summary: Get Funding Rate Estimate
      description: >
        Returns the estimated funding rate for the current, in-progress funding
        period. The value is a time-weighted average of the premium index
        computed over `[last_funding_time, now)`, so it continues to move as new
        data accumulates through the window and is only finalized at
        `next_funding_time`.

        For markets with dollar-denominated funding limits, the estimate uses
        the weighted average of signed premiums in dollars per contract,
        truncates that average to 16 decimal places, applies the deadband and
        cap, and divides by the mark price.


        Funding measures the premium over clock-aligned bars of one second or
        longer, depending on the market. The returned `premium_index` is the
        premium of the final bar evaluated by this estimate, captured from the
        same calculation inputs. Its observation timestamp can lag the
        computation time when input feeds are delayed. It is omitted when that
        bar has no available premium. The estimate remains provisional until
        funding is finalized.


        `market_ticker`, `computed_time`, `funding_rate` and `mark_price` are
        omitted when no estimate is available for the market.


        A `ticker` that is not a margin market returns `200` with none of the
        estimate fields and `next_funding_time` set to the placeholder
        `0001-01-01T00:00:00Z`, not `404`. A margin market that has no funding
        data yet returns the same response, so the placeholder means only that
        no funding time is available and does not identify an unknown ticker.
        Use Get Market, which returns `404` for an unknown ticker, to check that
        a ticker is a margin market.
      operationId: GetMarginFundingRateEstimate
      parameters:
        - name: ticker
          in: query
          required: true
          description: Market ticker
          schema:
            type: string
            x-go-type-skip-optional-pointer: true
            x-oapi-codegen-extra-tags:
              validate: required
      responses:
        '200':
          description: Funding rate estimate retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetMarginFundingRateEstimateResponse'
        '400':
          $ref: '#/components/responses/BadRequestError'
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
    GetMarginFundingRateEstimateResponse:
      type: object
      required:
        - next_funding_time
      properties:
        market_ticker:
          type: string
          description: Ticker of the margin market
        computed_time:
          type: string
          format: date-time
          description: Timestamp when this estimate was computed
        funding_rate:
          type: number
          format: double
          description: Estimated funding rate for the in-progress period
        mark_price:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Mark price at the time the estimate was computed
        next_funding_time:
          type: string
          format: date-time
          description: Timestamp of the next scheduled funding event
        premium_index:
          type: string
          description: >-
            Premium index of the final bar evaluated by this funding estimate,
            as a signed decimal fraction before time weighting. Captured with
            the estimate from the same calculation inputs. Omitted when that bar
            has no available premium.
        premium_index_ts:
          type: string
          format: date-time
          description: >-
            Timestamp of the last second of the final bar evaluated by the
            funding estimate. Can precede computed_time when input feeds are
            delayed.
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
  responses:
    BadRequestError:
      description: Bad request - invalid input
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