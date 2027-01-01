---
url: https://docs.kalshi.com/api-reference/orders/batch-create-orders-v2
lastmod: 2026-12-31T09:45:21.034Z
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

# Batch Create Orders (V2)

> Endpoint for submitting a batch of event-market orders using the V2 request/response shape. The maximum batch size scales with your tier's write budget — see [Rate Limits and Tiers](/getting_started/rate_limits). Orders are processed one at a time in request order and the batch is not atomic: a `201` response carries one entry per order, and an order that failed has an `error` object (`code`, `message`, `details`) in place of `order_id`. An entry error with a timeout or unavailable code does not prove the order was not placed. Some checks reject the whole batch before any order is sent. See [Order Errors](/getting_started/order_errors#batch-requests) for those cases and for the error body.

> [!NOTE]
>
> **Rate limit:** 10 tokens per order in the batch — billed per item, so total cost for a batch of N orders is N × 10. See `GET /trade-api/v2/account/endpoint_costs` for current non-default endpoint costs.


## OpenAPI

````yaml /openapi.yaml post /portfolio/events/orders/batched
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
    post:
      tags:
        - orders
      summary: Batch Create Orders (V2)
      description: >-
        Endpoint for submitting a batch of event-market orders using the V2
        request/response shape. The maximum batch size scales with your tier's
        write budget — see [Rate Limits and
        Tiers](/getting_started/rate_limits). Orders are processed one at a time
        in request order and the batch is not atomic: a `201` response carries
        one entry per order, and an order that failed has an `error` object
        (`code`, `message`, `details`) in place of `order_id`. An entry error
        with a timeout or unavailable code does not prove the order was not
        placed. Some checks reject the whole batch before any order is sent. See
        [Order Errors](/getting_started/order_errors#batch-requests) for those
        cases and for the error body.
      operationId: BatchCreateOrdersV2
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BatchCreateOrdersV2Request'
      responses:
        '201':
          description: Batch order creation completed
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BatchCreateOrdersV2Response'
        '400':
          $ref: '#/components/responses/BadRequestError'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
        '403':
          $ref: '#/components/responses/ForbiddenError'
        '500':
          $ref: '#/components/responses/InternalServerError'
      security:
        - kalshiAccessKey: []
          kalshiAccessSignature: []
          kalshiAccessTimestamp: []
components:
  schemas:
    BatchCreateOrdersV2Request:
      type: object
      required:
        - orders
      example:
        orders:
          - ticker: HIGHNY-24JAN01-T60
            client_order_id: 8c35ecb3-328f-4f52-8c7c-0f4b9862f8d1
            side: bid
            count: '10.00'
            price: '0.5600'
            time_in_force: good_till_canceled
            self_trade_prevention_type: taker_at_cross
            exchange_index: 0
          - ticker: HIGHNY-24JAN01-T60
            client_order_id: 2a0e3fc9-b593-4aa3-96e5-82f7f7566c2a
            side: ask
            count: '5.00'
            price: '0.5800'
            time_in_force: immediate_or_cancel
            self_trade_prevention_type: maker
            exchange_index: 0
      properties:
        orders:
          type: array
          x-oapi-codegen-extra-tags:
            validate: required,dive
          items:
            $ref: '#/components/schemas/CreateOrderV2Request'
    BatchCreateOrdersV2Response:
      type: object
      required:
        - orders
      example:
        orders:
          - order_id: 3b23c1c7-f4ef-4f0d-8b9a-9e53c61f1a0d
            client_order_id: 8c35ecb3-328f-4f52-8c7c-0f4b9862f8d1
            fill_count: '0.00'
            remaining_count: '10.00'
            ts_ms: 1715793600123
          - order_id: a6d6010d-6d5f-40a1-a7e7-5501386bb621
            client_order_id: 2a0e3fc9-b593-4aa3-96e5-82f7f7566c2a
            fill_count: '5.00'
            remaining_count: '0.00'
            average_fill_price: '0.5800'
            average_fee_paid: '0.0012'
            ts_ms: 1715793600456
      properties:
        orders:
          type: array
          items:
            type: object
            properties:
              order_id:
                type: string
              client_order_id:
                type: string
                nullable: true
              fill_count:
                $ref: '#/components/schemas/FixedPointCount'
                nullable: true
                x-omitempty: false
                description: Number of contracts filled immediately upon placement.
              remaining_count:
                $ref: '#/components/schemas/FixedPointCount'
                nullable: true
                x-omitempty: false
                description: Number of contracts remaining after placement.
              average_fill_price:
                $ref: '#/components/schemas/FixedPointDollars'
                nullable: true
                x-omitempty: false
                description: >-
                  Volume-weighted average fill price. Only present when
                  fill_count > 0.
              average_fee_paid:
                $ref: '#/components/schemas/FixedPointDollars'
                nullable: true
                x-omitempty: false
                description: >-
                  Volume-weighted average fee paid per contract. Only present
                  when fill_count > 0.
              ts_ms:
                type: integer
                format: int64
                nullable: true
                x-omitempty: false
                description: >-
                  Matching engine timestamp at which the order was processed, as
                  Unix epoch milliseconds. `null` when the order errored.
              error:
                allOf:
                  - $ref: '#/components/schemas/ErrorResponse'
                nullable: true
    CreateOrderV2Request:
      type: object
      required:
        - ticker
        - side
        - count
        - price
        - time_in_force
        - self_trade_prevention_type
      example:
        ticker: HIGHNY-24JAN01-T60
        client_order_id: 8c35ecb3-328f-4f52-8c7c-0f4b9862f8d1
        side: bid
        count: '10.00'
        price: '0.5600'
        time_in_force: good_till_canceled
        self_trade_prevention_type: taker_at_cross
        post_only: false
        cancel_order_on_pause: false
        reduce_only: false
        subaccount: 0
        exchange_index: 0
      properties:
        ticker:
          type: string
          x-oapi-codegen-extra-tags:
            validate: required,min=1
        client_order_id:
          type: string
          description: >-
            Optional client-assigned ID, up to 64 characters from letters,
            digits and `_ - : + = /`. It must be unique per subaccount on the
            market's exchange shard while the order is open. See [Order
            Errors](/getting_started/order_errors#client-order-ids).
          x-go-type-skip-optional-pointer: true
        side:
          $ref: '#/components/schemas/BookSide'
          x-oapi-codegen-extra-tags:
            validate: required,oneof=bid ask
        count:
          $ref: '#/components/schemas/FixedPointCount'
          description: String representation of the order quantity in contracts.
        price:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Price for the order in fixed-point dollars. This is the YES price
            for both sides, so an `ask` at "0.5600" sells YES at $0.56.
          x-go-type-skip-optional-pointer: true
        expiration_time:
          type: integer
          format: int64
          description: >
            Optional Unix timestamp in seconds for when the order expires. To
            place

            an expiring order, set `time_in_force` to `good_till_canceled` and

            provide this `expiration_time`. `GTT` is an internal execution type
            and

            is not a valid API value for `time_in_force`. The

            `immediate_or_cancel` time-in-force value cannot be combined with

            `expiration_time`.
        time_in_force:
          type: string
          description: >
            Specifies how long the order remains active. Use
            `good_till_canceled`

            with `expiration_time` for an order that should rest until a
            specific

            expiration time; without `expiration_time`, `good_till_canceled` is
            a

            true good-till-canceled order. `GTT` is not a valid API value.
          enum:
            - fill_or_kill
            - good_till_canceled
            - immediate_or_cancel
          x-oapi-codegen-extra-tags:
            validate: required,oneof=fill_or_kill good_till_canceled immediate_or_cancel
          x-go-type-skip-optional-pointer: true
        post_only:
          type: boolean
          description: >-
            If true, the order is rejected instead of trading when it would
            cross the book. A single order create returns `400`; in a batch
            create the batch still returns `201` and that order's entry carries
            the `error` object. Only valid with `good_till_canceled`; combining
            it with `immediate_or_cancel` or `fill_or_kill` is rejected.
        self_trade_prevention_type:
          allOf:
            - $ref: '#/components/schemas/SelfTradePreventionType'
          x-oapi-codegen-extra-tags:
            validate: required,oneof=taker_at_cross maker
          x-go-type-skip-optional-pointer: true
        cancel_order_on_pause:
          type: boolean
          description: >-
            If this flag is set to true, the order will be canceled if the order
            is open and trading on the exchange is paused for any reason.
        reduce_only:
          type: boolean
          description: >-
            Specifies whether the order place count should be capped by the
            member's current position. Orders with reduce_only set to true will
            be rejected unless time_in_force is immediate_or_cancel.
        subaccount:
          type: integer
          minimum: 0
          description: >-
            The subaccount number to use for this order. 0 is the primary
            subaccount. Subaccount-restricted API keys must omit this field or
            pass their locked subaccount.
        order_group_id:
          type: string
          description: The order group this order is part of
          x-go-type-skip-optional-pointer: true
        exchange_index:
          allOf:
            - $ref: '#/components/schemas/ExchangeIndex'
          description: >-
            Exchange shard index. If omitted, auto-routes when ticker is
            provided; otherwise defaults to 0. Use -1 to require auto-routing by
            ticker.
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
    BookSide:
      type: string
      enum:
        - bid
        - ask
      description: >-
        Side of the book for an order or trade. For event markets, this refers
        to the YES leg only: `bid` means buy YES, `ask` means sell YES. (Selling
        YES is economically equivalent to buying NO at `1 - price`, but this
        endpoint quotes everything from the YES side.)
    SelfTradePreventionType:
      type: string
      enum:
        - taker_at_cross
        - maker
      description: >
        The self-trade prevention type for orders. `taker_at_cross` cancels the
        taker order when it would trade against another order from the same
        user; execution stops and any partial fills already matched are
        executed. `maker` cancels the resting maker order and continues
        matching.
    ExchangeIndex:
      type: integer
      description: Identifier for an exchange shard.
      example: 0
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