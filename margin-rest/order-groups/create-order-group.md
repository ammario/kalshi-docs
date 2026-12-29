---
url: https://docs.kalshi.com/margin-rest/order-groups/create-order-group
lastmod: 2026-12-28T23:41:30.171Z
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

# Create Order Group

> Creates a new order group on the margin exchange with a contracts limit measured over a rolling 3-second window. When the contracts matched in the window exceed the limit, the group is triggered: all orders in the group are cancelled and no new orders can be placed in it until it is reset.



## OpenAPI

````yaml /perps_openapi.yaml post /margin/order_groups/create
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
  /margin/order_groups/create:
    post:
      tags:
        - order-groups
      summary: Create Order Group
      description: >-
        Creates a new order group on the margin exchange with a contracts limit
        measured over a rolling 3-second window. When the contracts matched in
        the window exceed the limit, the group is triggered: all orders in the
        group are cancelled and no new orders can be placed in it until it is
        reset.
      operationId: CreateMarginOrderGroup
      parameters:
        - $ref: '#/components/parameters/InstrumentTypeQuery'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOrderGroupRequest'
      responses:
        '201':
          description: Order group created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/CreateOrderGroupResponse'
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
  parameters:
    InstrumentTypeQuery:
      name: instrument_type
      in: query
      required: false
      description: >-
        Product of the order or of the order group's orders, `future` (default)
        or `swap`. Send the same value on every request for that order or group.
      schema:
        $ref: '#/components/schemas/InstrumentType'
      x-go-type-skip-optional-pointer: true
  schemas:
    CreateOrderGroupRequest:
      type: object
      properties:
        subaccount:
          type: integer
          minimum: 0
          description: >-
            Optional subaccount number to use for this order group (0 for
            primary, 1-63 for subaccounts). Subaccount-restricted API keys must
            omit this field or pass their locked subaccount.
        contracts_limit:
          type: integer
          format: int64
          minimum: 1
          description: >-
            Specifies the contracts limit for this group over a rolling window.
            The group triggers when the contracts matched in the window exceed
            this number. Whole contracts only. Provide contracts_limit or
            contracts_limit_fp; if both provided they must match.
          x-go-type-skip-optional-pointer: true
          x-oapi-codegen-extra-tags:
            validate: omitempty,gte=1
        contracts_limit_fp:
          $ref: '#/components/schemas/FixedPointCount'
          nullable: true
          description: >-
            String representation of the contracts limit for this group over a
            rolling window. The group triggers when the contracts matched in the
            window exceed this number. Must be a whole number of contracts (e.g.
            "100.00"). Provide contracts_limit or contracts_limit_fp; if both
            provided they must match.
        exchange_index:
          allOf:
            - $ref: '#/components/schemas/ExchangeIndex'
          default: 0
          deprecated: true
          description: Deprecated. This field will be removed.
          x-go-type-skip-optional-pointer: true
    CreateOrderGroupResponse:
      type: object
      required:
        - order_group_id
        - subaccount
      properties:
        order_group_id:
          type: string
          description: The unique identifier for the created order group
        subaccount:
          type: integer
          minimum: 0
          description: >-
            Subaccount number that owns the created order group (0 for primary,
            1-63 for subaccounts).
          x-go-type-skip-optional-pointer: true
        exchange_index:
          allOf:
            - $ref: '#/components/schemas/ExchangeIndex'
          deprecated: true
          description: >-
            Deprecated: has no effect on Perps order groups. This field will be
            removed.
          x-go-type-skip-optional-pointer: true
          x-omitempty: false
    InstrumentType:
      type: string
      enum:
        - future
        - swap
      x-enum-varnames:
        - InstrumentTypeFuture
        - InstrumentTypeSwap
      description: >-
        Product of the market, `future` (default) for perpetual futures or
        `swap` for margin event contracts. Requests for margin event contracts
        must set it.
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
    ExchangeIndex:
      type: integer
      description: >-
        Identifier for a Predictions exchange shard. Deprecated on Perps, which
        runs on one matching engine. Defaults to 0 if unspecified.
      example: 0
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