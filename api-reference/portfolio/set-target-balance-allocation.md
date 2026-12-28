---
url: https://docs.kalshi.com/api-reference/portfolio/set-target-balance-allocation
lastmod: 2026-12-28T03:13:56.976Z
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

# Set Target Balance Allocation

> Replaces the caller's target balance allocation across exchange indexes.
Percentages must total 100. Passing an empty allocations array disables automatic rebalancing.




## OpenAPI

````yaml /openapi.yaml post /portfolio/target_balance_allocation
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
  /portfolio/target_balance_allocation:
    post:
      tags:
        - portfolio
      summary: Set Target Balance Allocation
      description: >
        Replaces the caller's target balance allocation across exchange indexes.

        Percentages must total 100. Passing an empty allocations array disables
        automatic rebalancing.
      operationId: SetTargetBalanceAllocation
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SetTargetBalanceAllocationRequest'
      responses:
        '200':
          description: Target balance allocation updated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EmptyResponse'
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
    SetTargetBalanceAllocationRequest:
      type: object
      required:
        - allocations
      properties:
        allocations:
          type: array
          maxItems: 101
          x-oapi-codegen-extra-tags:
            validate: max=101,dive
          items:
            $ref: '#/components/schemas/TargetBalanceAllocationInput'
        resting_margin_reservation:
          allOf:
            - $ref: '#/components/schemas/RestingMarginReservation'
          description: Defaults to `sum` when omitted.
          x-oapi-codegen-extra-tags:
            validate: omitempty,oneof=none max sum
          x-go-type-skip-optional-pointer: true
    EmptyResponse:
      type: object
      description: An empty response body
    TargetBalanceAllocationInput:
      type: object
      required:
        - exchange_index
        - percent
      properties:
        exchange_index:
          type: integer
          minimum: 0
          description: Exchange index that receives this percentage of sweepable balance
          x-go-type: '*int'
          x-oapi-codegen-extra-tags:
            validate: required,gte=0
        percent:
          type: integer
          minimum: 0
          maximum: 100
          description: Target percentage of sweepable balance for the exchange index
          x-go-type: '*int'
          x-oapi-codegen-extra-tags:
            validate: required,gte=0,lte=100
    RestingMarginReservation:
      type: string
      enum:
        - none
        - max
        - sum
      x-enum-varnames:
        - RestingMarginReservationNone
        - RestingMarginReservationMax
        - RestingMarginReservationSum
      description: >
        Collateral an automatic rebalance leaves behind for resting orders.
        `none` reserves no

        collateral for resting orders. `max` reserves the

        largest single market-side commitment. `sum` reserves the summed margin
        of every resting order.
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