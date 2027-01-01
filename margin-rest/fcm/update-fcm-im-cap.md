---
url: https://docs.kalshi.com/margin-rest/fcm/update-fcm-im-cap
lastmod: 2026-12-31T09:45:23.297Z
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

# Update FCM IM Cap

> Sets the calling FCM member's account-level initial margin cap on the margined exchange. An
order that adds risk is rejected with `FCM_ACCOUNT_IM_CAP_EXCEEDED` when it would take the
account's `current_im` (see `GET /margin/fcm/im_cap`) above the cap. Orders that only reduce
risk are still accepted, liquidations are never blocked, and setting or lowering the cap
cancels no order. A cap of zero refuses all new risk. A 500 or a timeout does not say
whether the cap was set, and Kalshi does not resend the request: read the cap back, and send
it again only if you still want to replace the value it returns.




## OpenAPI

````yaml /perps_openapi.yaml put /margin/fcm/im_cap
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
  /margin/fcm/im_cap:
    put:
      tags:
        - fcm
      summary: Update FCM IM Cap
      description: >
        Sets the calling FCM member's account-level initial margin cap on the
        margined exchange. An

        order that adds risk is rejected with `FCM_ACCOUNT_IM_CAP_EXCEEDED` when
        it would take the

        account's `current_im` (see `GET /margin/fcm/im_cap`) above the cap.
        Orders that only reduce

        risk are still accepted, liquidations are never blocked, and setting or
        lowering the cap

        cancels no order. A cap of zero refuses all new risk. A 500 or a timeout
        does not say

        whether the cap was set, and Kalshi does not resend the request: read
        the cap back, and send

        it again only if you still want to replace the value it returns.
      operationId: UpdateFCMIMCap
      parameters:
        - $ref: '#/components/parameters/MarginAccountInstrument'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateFCMIMCapRequest'
      responses:
        '200':
          description: Initial margin cap updated successfully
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
        '404':
          $ref: '#/components/responses/NotFoundError'
        '409':
          $ref: '#/components/responses/ConflictError'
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
    MarginAccountInstrument:
      name: instrument_type
      in: query
      required: false
      description: Select the futures account (default) or the swaps account.
      schema:
        $ref: '#/components/schemas/InstrumentType'
      x-go-type-skip-optional-pointer: true
  schemas:
    UpdateFCMIMCapRequest:
      type: object
      required:
        - im_cap
      properties:
        im_cap:
          allOf:
            - $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            A non-negative fixed-point US dollar amount with up to 4 decimal
            places, at most 92233720368.5477. Zero is allowed and freezes new
            risk.
          pattern: ^[0-9]+(\.[0-9]{1,4})?$
          maxLength: 20
          example: '10000000.0000'
    EmptyResponse:
      type: object
      description: An empty response body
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
    NotFoundError:
      description: Resource not found
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    ConflictError:
      description: Conflict - resource already exists or cannot be modified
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