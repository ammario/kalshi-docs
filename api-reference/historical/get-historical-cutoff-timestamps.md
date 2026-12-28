---
url: https://docs.kalshi.com/api-reference/historical/get-historical-cutoff-timestamps
lastmod: 2026-12-28T03:13:57.048Z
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

# Get Historical Cutoff Timestamps

> Returns the archive's cutoff timestamps. For positions, the cutoff is the backfill horizon; visibility in the historical API waits for a buffered, whole-event handoff.

Markets, trades, fills, and orders are copied to the archive before they are removed from the live endpoints, so a record older than its cutoff can be returned by both for a time. Deduplicate when combining live and historical results.

## Cutoff fields
- `market_settled_ts` : Markets that **settled** before this timestamp, and their candlesticks, must be accessed via `GET /historical/markets` and `GET /historical/markets/{ticker}/candlesticks`.
- `trades_created_ts` : Trades that were **filled** before this timestamp must be accessed via `GET /historical/trades` (public trades) and `GET /historical/fills` (your fills).
- `orders_updated_ts` : Orders that were **canceled or fully executed** before this timestamp must be accessed via `GET /historical/orders`. Resting (active) orders are always available in `GET /portfolio/orders`.
- `market_positions_last_updated_ts` : Backfill horizon for settled positions, not a guaranteed archive-visibility boundary. An event moves to `GET /historical/positions` only after its buffered handoff completes. Until then, its settled positions remain available via `GET /portfolio/positions?settlement_status=settled`. Unsettled positions remain available in `GET /portfolio/positions`.




## OpenAPI

````yaml /openapi.yaml get /historical/cutoff
openapi: 3.0.0
info:
  title: Kalshi Trade API Manual Endpoints
  version: 3.42.0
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
  /historical/cutoff:
    get:
      tags:
        - historical
      summary: Get Historical Cutoff Timestamps
      description: >
        Returns the archive's cutoff timestamps. For positions, the cutoff is
        the backfill horizon; visibility in the historical API waits for a
        buffered, whole-event handoff.


        Markets, trades, fills, and orders are copied to the archive before they
        are removed from the live endpoints, so a record older than its cutoff
        can be returned by both for a time. Deduplicate when combining live and
        historical results.


        ## Cutoff fields

        - `market_settled_ts` : Markets that **settled** before this timestamp,
        and their candlesticks, must be accessed via `GET /historical/markets`
        and `GET /historical/markets/{ticker}/candlesticks`.

        - `trades_created_ts` : Trades that were **filled** before this
        timestamp must be accessed via `GET /historical/trades` (public trades)
        and `GET /historical/fills` (your fills).

        - `orders_updated_ts` : Orders that were **canceled or fully executed**
        before this timestamp must be accessed via `GET /historical/orders`.
        Resting (active) orders are always available in `GET /portfolio/orders`.

        - `market_positions_last_updated_ts` : Backfill horizon for settled
        positions, not a guaranteed archive-visibility boundary. An event moves
        to `GET /historical/positions` only after its buffered handoff
        completes. Until then, its settled positions remain available via `GET
        /portfolio/positions?settlement_status=settled`. Unsettled positions
        remain available in `GET /portfolio/positions`.
      operationId: GetHistoricalCutoff
      responses:
        '200':
          description: Historical cutoff timestamps retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetHistoricalCutoffResponse'
        '429':
          $ref: '#/components/responses/RateLimitError'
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
  schemas:
    GetHistoricalCutoffResponse:
      type: object
      required:
        - market_settled_ts
        - trades_created_ts
        - orders_updated_ts
      properties:
        market_settled_ts:
          type: string
          format: date-time
          description: >
            Cutoff based on **market settlement time**. Markets and their
            candlesticks that settled before this timestamp must be accessed via
            `GET /historical/markets` and `GET
            /historical/markets/{ticker}/candlesticks`.
        trades_created_ts:
          type: string
          format: date-time
          description: >
            Cutoff based on **trade fill time**. Trades that occurred before
            this timestamp must be accessed via `GET /historical/trades`, and
            your fills via `GET /historical/fills`.
        orders_updated_ts:
          type: string
          format: date-time
          description: >
            Cutoff based on **order cancellation or execution time**. Orders
            canceled or fully executed before this timestamp must be accessed
            via `GET /historical/orders`. Resting (active) orders are always
            available in `GET /portfolio/orders`.
        market_positions_last_updated_ts:
          type: string
          format: date-time
          description: >
            Backfill horizon based on **position last-update time**, not a
            guaranteed archive-visibility boundary. A settled position appears
            in `GET /historical/positions` only after its event completes the
            live-to-historical handoff; until then it remains available via `GET
            /portfolio/positions?settlement_status=settled`.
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
    RateLimitError:
      description: >-
        Rate limit exceeded. The default cost is 10 tokens per request. Use GET
        /trade-api/v2/account/endpoint_costs to list non-default endpoint costs.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.