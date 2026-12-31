---
url: https://docs.kalshi.com/api-reference/communications/propose-block-trade
lastmod: 2026-12-30T15:38:58.546Z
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

# Propose Block Trade

>  Endpoint for creating a block trade proposal. The size must be at least 25,000 contracts, or 50,000 contracts on a market whose event is in the Sports category. The price must be on the market's price grid, the expiration must be in the future, and the buyer and seller must be different accounts; a proposal that breaks one of these returns 400. A caller that is not enabled to propose block trades gets 403.



## OpenAPI

````yaml /openapi.yaml post /communications/block-trade-proposals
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
  /communications/block-trade-proposals:
    post:
      tags:
        - communications
      summary: Propose Block Trade
      description: ' Endpoint for creating a block trade proposal. The size must be at least 25,000 contracts, or 50,000 contracts on a market whose event is in the Sports category. The price must be on the market''s price grid, the expiration must be in the future, and the buyer and seller must be different accounts; a proposal that breaks one of these returns 400. A caller that is not enabled to propose block trades gets 403.'
      operationId: ProposeBlockTrade
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProposeBlockTradeRequest'
      responses:
        '201':
          description: Block trade proposal created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProposeBlockTradeResponse'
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
    ProposeBlockTradeRequest:
      type: object
      required:
        - buyer_user_id
        - seller_user_id
        - market_ticker
        - price_centi_cents
        - centicount
        - maker_side
        - expiration_ts
      properties:
        buyer_user_id:
          type: string
          description: User ID of the buyer
          x-oapi-codegen-extra-tags:
            validate: required
        buyer_subtrader_id:
          type: string
          description: >-
            Subtrader ID of the buyer. Provide either this or buyer_subaccount,
            not both.
          x-go-type-skip-optional-pointer: true
        buyer_subaccount:
          type: integer
          minimum: 0
          maximum: 63
          description: >-
            User-managed subaccount number of the buyer (0 for primary, 1-63 for
            numbered subaccounts). Provide either this or buyer_subtrader_id,
            not both.
        seller_user_id:
          type: string
          description: User ID of the seller
          x-oapi-codegen-extra-tags:
            validate: required
        seller_subtrader_id:
          type: string
          description: >-
            Subtrader ID of the seller. Provide either this or
            seller_subaccount, not both.
          x-go-type-skip-optional-pointer: true
        seller_subaccount:
          type: integer
          minimum: 0
          maximum: 63
          description: >-
            User-managed subaccount number of the seller (0 for primary, 1-63
            for numbered subaccounts). Provide either this or
            seller_subtrader_id, not both.
        market_ticker:
          type: string
          description: The ticker of the market for this block trade
          x-oapi-codegen-extra-tags:
            validate: required
        price_centi_cents:
          type: integer
          format: int64
          minimum: 1
          description: >-
            Price per contract in centi-cents, hundredths of a cent (5000 is
            $0.50). Must be on the market's price grid.
          x-oapi-codegen-extra-tags:
            validate: required,gt=0
        centicount:
          type: integer
          format: int64
          minimum: 1
          description: >-
            Number of contracts in centicounts, hundredths of a contract
            (2500000 is 25,000 contracts)
          x-oapi-codegen-extra-tags:
            validate: required,gt=0
        maker_side:
          type: string
          description: The maker side of the trade
          enum:
            - 'yes'
            - 'no'
          x-oapi-codegen-extra-tags:
            validate: required,oneof=yes no
        expiration_ts:
          type: string
          format: date-time
          description: Expiration time of the proposal
          x-oapi-codegen-extra-tags:
            validate: required
    ProposeBlockTradeResponse:
      type: object
      required:
        - block_trade_proposal_id
      properties:
        block_trade_proposal_id:
          type: string
          description: The ID of the newly created block trade proposal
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