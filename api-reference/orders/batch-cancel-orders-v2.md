---
url: https://docs.kalshi.com/api-reference/orders/batch-cancel-orders-v2
lastmod: 2026-12-31T09:45:21.054Z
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

# Batch Cancel Orders (V2)

> Endpoint for cancelling a batch of event-market orders using the V2 response shape. To auto-route a cancellation, provide its `market_ticker` and omit `exchange_index` or set it to `-1`. The maximum batch size scales with your tier's write budget — see [Rate Limits and Tiers](/getting_started/rate_limits). The batch is not atomic: the `200` response carries one entry per order, and a cancellation that failed has an `error` object and `reduced_by` of `0.00`. An entry error with a timeout or unavailable code does not prove the order was not cancelled. Some checks reject the whole batch before any cancellation is sent. See [Order Errors](/getting_started/order_errors#batch-requests).

> [!WARNING]
>
> For auto-routing, each order must include `market_ticker`. An `order_id` alone cannot identify the exchange shard.

> [!NOTE]
>
> **Rate limit:** 2 tokens per order in the batch — billed per item, so total cost for a batch of N cancels is N × 2. See `GET /trade-api/v2/account/endpoint_costs` for current non-default endpoint costs.


## OpenAPI

````yaml /openapi.yaml delete /portfolio/events/orders/batched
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
  /portfolio/events/orders/batched:
    delete:
      tags:
        - orders
      summary: Batch Cancel Orders (V2)
      description: >-
        Endpoint for cancelling a batch of event-market orders using the V2
        response shape. To auto-route a cancellation, provide its
        `market_ticker` and omit `exchange_index` or set it to `-1`. The maximum
        batch size scales with your tier's write budget — see [Rate Limits and
        Tiers](/getting_started/rate_limits). The batch is not atomic: the `200`
        response carries one entry per order, and a cancellation that failed has
        an `error` object and `reduced_by` of `0.00`. An entry error with a
        timeout or unavailable code does not prove the order was not cancelled.
        Some checks reject the whole batch before any cancellation is sent. See
        [Order Errors](/getting_started/order_errors#batch-requests).
      operationId: BatchCancelOrdersV2
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BatchCancelOrdersV2Request'
      responses:
        '200':
          description: Batch order cancellation completed
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BatchCancelOrdersV2Response'
        '400':
          $ref: '#/components/responses/BadRequestError'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
        '403':
          $ref: '#/components/responses/ForbiddenError'
        '429':
          $ref: '#/components/responses/RateLimitError'
        '500':
          $ref: '#/components/responses/InternalServerError'
      security:
        - kalshiAccessKey: []
          kalshiAccessSignature: []
          kalshiAccessTimestamp: []
components:
  schemas:
    BatchCancelOrdersV2Request:
      type: object
      required:
        - orders
      example:
        orders:
          - order_id: 3b23c1c7-f4ef-4f0d-8b9a-9e53c61f1a0d
            subaccount: 0
            exchange_index: 0
          - order_id: a6d6010d-6d5f-40a1-a7e7-5501386bb621
            subaccount: 0
            exchange_index: 0
      properties:
        orders:
          type: array
          x-oapi-codegen-extra-tags:
            validate: required,dive
          description: >-
            An array of orders to cancel, each optionally specifying a
            subaccount.
          items:
            type: object
            required:
              - order_id
            properties:
              order_id:
                type: string
                description: Order ID to cancel.
              subaccount:
                type: integer
                minimum: 0
                description: >-
                  Optional subaccount number to use for this cancellation (0 for
                  primary, 1-63 for subaccounts). Subaccount-restricted API keys
                  must omit this field or pass their locked subaccount.
              exchange_index:
                allOf:
                  - $ref: '#/components/schemas/ExchangeIndex'
                description: >-
                  Exchange shard index. If omitted, auto-routes when
                  market_ticker is provided; otherwise defaults to 0. Use -1 to
                  require auto-routing. The market_ticker field is required for
                  auto-routing.
              market_ticker:
                type: string
                description: >-
                  Market ticker. Required for auto-routing when exchange_index
                  is omitted or -1.
                x-go-type-skip-optional-pointer: true
    BatchCancelOrdersV2Response:
      type: object
      required:
        - orders
      example:
        orders:
          - order_id: 3b23c1c7-f4ef-4f0d-8b9a-9e53c61f1a0d
            client_order_id: 8c35ecb3-328f-4f52-8c7c-0f4b9862f8d1
            reduced_by: '10.00'
            ts_ms: 1715793660456
          - order_id: a6d6010d-6d5f-40a1-a7e7-5501386bb621
            client_order_id: 2a0e3fc9-b593-4aa3-96e5-82f7f7566c2a
            reduced_by: '5.00'
            ts_ms: 1715793660789
      properties:
        orders:
          type: array
          items:
            type: object
            required:
              - order_id
              - reduced_by
            properties:
              order_id:
                type: string
                description: >-
                  The order ID identifying which order this entry corresponds
                  to.
              client_order_id:
                type: string
                nullable: true
              reduced_by:
                $ref: '#/components/schemas/FixedPointCount'
                description: >-
                  Number of contracts that were canceled (i.e. the remaining
                  count at time of cancellation). Zero if the cancel errored.
              ts_ms:
                type: integer
                format: int64
                nullable: true
                x-omitempty: false
                description: >-
                  Matching engine timestamp at which the cancellation was
                  processed, as Unix epoch milliseconds. `null` when the cancel
                  errored.
              error:
                allOf:
                  - $ref: '#/components/schemas/ErrorResponse'
                nullable: true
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
    UnauthorizedError:
      description: Unauthorized - authentication required
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    ForbiddenError:
      description: Forbidden - insufficient permissions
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

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.