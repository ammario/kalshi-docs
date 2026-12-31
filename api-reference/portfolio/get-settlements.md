---
url: https://docs.kalshi.com/api-reference/portfolio/get-settlements
lastmod: 2026-12-30T15:38:58.162Z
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

# Get Settlements

> Returns settlement records still in the live data set. Archived positions are available via `GET /historical/positions`, which has different fields; this endpoint does not return archived settlement records.
Resource-bound MCP OAuth tokens may read the owner's settlements with read::mcp_portfolio.
Available to direct member accounts. FCM member accounts receive 403 with code `permission_denied`.




## OpenAPI

````yaml /openapi.yaml get /portfolio/settlements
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
  /portfolio/settlements:
    get:
      tags:
        - portfolio
      summary: Get Settlements
      description: >
        Returns settlement records still in the live data set. Archived
        positions are available via `GET /historical/positions`, which has
        different fields; this endpoint does not return archived settlement
        records.

        Resource-bound MCP OAuth tokens may read the owner's settlements with
        read::mcp_portfolio.

        Available to direct member accounts. FCM member accounts receive 403
        with code `permission_denied`.
      operationId: GetSettlements
      parameters:
        - $ref: '#/components/parameters/LimitQuery'
        - $ref: '#/components/parameters/CursorQuery'
        - $ref: '#/components/parameters/TickerQuery'
        - $ref: '#/components/parameters/SingleEventTickerQuery'
        - $ref: '#/components/parameters/MinTsQuery'
        - $ref: '#/components/parameters/MaxTsQuery'
        - $ref: '#/components/parameters/SubaccountQuery'
      responses:
        '200':
          description: Settlements retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetSettlementsResponse'
        '400':
          $ref: '#/components/responses/BadRequestError'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
        '500':
          $ref: '#/components/responses/InternalServerError'
      security:
        - kalshiAccessKey: []
          kalshiAccessSignature: []
          kalshiAccessTimestamp: []
        - kalshiOauthAccessToken: []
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
    LimitQuery:
      name: limit
      in: query
      description: Number of results per page. Defaults to 100.
      schema:
        type: integer
        format: int64
        minimum: 1
        maximum: 1000
        default: 100
        x-oapi-codegen-extra-tags:
          validate: omitempty,min=1,max=1000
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
    TickerQuery:
      name: ticker
      in: query
      description: Filter by market ticker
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
    MinTsQuery:
      name: min_ts
      in: query
      description: Filter items at or after this Unix timestamp
      schema:
        type: integer
        format: int64
    MaxTsQuery:
      name: max_ts
      in: query
      description: >-
        Filter items at or before this Unix timestamp. Get Credit History is the
        exception; it returns only items before this timestamp.
      schema:
        type: integer
        format: int64
    SubaccountQuery:
      name: subaccount
      in: query
      required: false
      description: >-
        Subaccount number (0 for primary, 1-63 for subaccounts). If omitted,
        defaults to all subaccounts. Subaccount-restricted API keys can pass
        only their locked subaccount; on portfolio and historical endpoints,
        omitting it scopes the request to that subaccount.
      schema:
        type: integer
        minimum: 0
  schemas:
    GetSettlementsResponse:
      type: object
      required:
        - settlements
      properties:
        settlements:
          type: array
          items:
            $ref: '#/components/schemas/Settlement'
        cursor:
          type: string
    Settlement:
      type: object
      required:
        - ticker
        - exchange_index
        - event_ticker
        - market_result
        - yes_count_fp
        - yes_total_cost_dollars
        - no_count_fp
        - no_total_cost_dollars
        - revenue
        - settled_time
        - fee_cost
      properties:
        ticker:
          type: string
          description: The ticker symbol of the market that was settled.
        exchange_index:
          $ref: '#/components/schemas/ExchangeIndex'
        event_ticker:
          type: string
          description: The event ticker symbol of the market that was settled.
        market_result:
          type: string
          enum:
            - 'yes'
            - 'no'
            - scalar
            - ''
          description: >-
            The outcome of the market settlement. 'yes' = market resolved to
            YES, 'no' = market resolved to NO, 'scalar' = scalar market settled
            at a specific value.
        yes_count_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            String representation of the number of YES contracts owned at the
            time of settlement.
        yes_total_cost_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Total cost basis of all YES contracts in fixed-point dollars.
        no_count_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            String representation of the number of NO contracts owned at the
            time of settlement.
        no_total_cost_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Total cost basis of all NO contracts in fixed-point dollars.
        revenue:
          type: integer
          deprecated: true
          description: >-
            DEPRECATED: Total revenue earned from this settlement in cents,
            rounded down to a whole cent. Use `revenue_dollars` instead.
        revenue_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Total payout for this position after any settlement rounding fee, in
            fixed-point dollars. Exact where `revenue` drops a fraction of a
            cent. Always returned; not listed as required so that a client
            generated from this spec still reads responses from a server that
            predates the field.
        settled_time:
          type: string
          format: date-time
          description: Timestamp when the market was settled and payouts were processed.
        fee_cost:
          $ref: '#/components/schemas/FixedPointDollars'
          example: '0.3400'
          description: Total fees paid in fixed point dollars.
        value:
          type: integer
          nullable: true
          deprecated: true
          description: >-
            DEPRECATED: Payout of a single yes contract in cents, rounded down
            to a whole cent. Use `value_dollars` instead.
        value_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          nullable: true
          x-omitempty: true
          description: >-
            Exact payout of a single yes contract in fixed-point dollars. A
            scalar market can pay a fraction of a cent, which `value` drops.
            Omitted, like `value`, when the market has no recorded settlement
            value, which is not the same as a payout of `"0.0000"`.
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
    ExchangeIndex:
      type: integer
      description: Identifier for an exchange shard.
      example: 0
    FixedPointCount:
      type: string
      description: >-
        Fixed-point contract count string (2 decimals, e.g., "10.00"; referred
        to as "fp" in field names). Requests accept 0-2 decimal places (e.g.,
        "10", "10.0", "10.00"); responses always emit 2 decimals. Fractional
        contract values (e.g., "2.50") are supported; the minimum granularity is
        0.01 contracts.
      example: '10.00'
    FixedPointDollars:
      type: string
      description: >-
        Fixed-point US dollar string. Most request fields accept 2-4 decimal
        places (e.g., "0.56", "0.5600"); responses emit up to 6. Valid quote
        intervals for a given market are constrained by that market's price
        level structure.
      example: '0.5600'
  responses:
    BadRequestError:
      description: Bad request - invalid input
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    UnauthorizedError:
      description: Unauthorized - authentication required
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
  securitySchemes:
    kalshiAccessKey:
      type: apiKey
      in: header
      name: KALSHI-ACCESS-KEY
      description: Your API key ID
    kalshiAccessSignature:
      type: apiKey
      in: header
      name: KALSHI-ACCESS-SIGNATURE
      description: >-
        Base64 signature of the pre-sign text (timestamp + method + path) made
        with the API key's algorithm - RSA-PSS with SHA-256 for RSA keys,
        Ed25519 for Ed25519 keys
    kalshiAccessTimestamp:
      type: apiKey
      in: header
      name: KALSHI-ACCESS-TIMESTAMP
      description: Request timestamp in milliseconds
    kalshiOauthAccessToken:
      type: http
      scheme: bearer
      description: >-
        User OAuth access token with read::compliance_partner, issued to an
        explicitly authorized partner. Accepted only on current and historical
        fills and current portfolio positions endpoints; generic read and
        partner client-credentials tokens do not grant access.

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.