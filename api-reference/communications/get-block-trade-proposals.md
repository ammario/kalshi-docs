---
url: https://docs.kalshi.com/api-reference/communications/get-block-trade-proposals
lastmod: 2026-12-29T22:52:58.953Z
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

# Get Block Trade Proposals

>  Endpoint for getting block trade proposals visible to the authenticated user.



## OpenAPI

````yaml /openapi.yaml get /communications/block-trade-proposals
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
    get:
      tags:
        - communications
      summary: Get Block Trade Proposals
      description: ' Endpoint for getting block trade proposals visible to the authenticated user.'
      operationId: GetBlockTradeProposals
      parameters:
        - $ref: '#/components/parameters/CursorQuery'
        - $ref: '#/components/parameters/MarketTickerQuery'
        - name: limit
          in: query
          description: >-
            Parameter to specify the number of results per page. Defaults to
            100.
          schema:
            type: integer
            format: int32
            minimum: 1
            maximum: 100
            default: 100
        - name: status
          in: query
          description: >-
            Filter block trade proposals by status: pending, executed,
            cancelled, or rejected
          schema:
            type: string
      responses:
        '200':
          description: Block trade proposals retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetBlockTradeProposalsResponse'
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
    MarketTickerQuery:
      name: market_ticker
      in: query
      description: Filter by market ticker
      schema:
        type: string
        x-go-type-skip-optional-pointer: true
  schemas:
    GetBlockTradeProposalsResponse:
      type: object
      required:
        - block_trade_proposals
      properties:
        block_trade_proposals:
          type: array
          items:
            $ref: '#/components/schemas/BlockTradeProposal'
          description: List of block trade proposals
        cursor:
          type: string
          description: Cursor for pagination to get the next page of results
          x-go-type-skip-optional-pointer: true
    BlockTradeProposal:
      type: object
      required:
        - id
        - proposer_user_id
        - buyer_user_id
        - seller_user_id
        - market_ticker
        - price_centi_cents
        - centicount
        - maker_side
        - expiration_ts
        - status
        - created_ts
        - updated_ts
        - buyer_accepted
        - seller_accepted
      properties:
        id:
          type: string
          description: Unique identifier for the block trade proposal
        proposer_user_id:
          type: string
          description: User ID of the proposal creator
        buyer_user_id:
          type: string
          description: >-
            User ID of the buyer. Empty when the authenticated user is not the
            buyer.
        buyer_subtrader_id:
          type: string
          description: >-
            Subtrader ID of the buyer. Empty when the authenticated user is not
            the buyer.
          x-go-type-skip-optional-pointer: true
        seller_user_id:
          type: string
          description: >-
            User ID of the seller. Empty when the authenticated user is not the
            seller.
        seller_subtrader_id:
          type: string
          description: >-
            Subtrader ID of the seller. Empty when the authenticated user is not
            the seller.
          x-go-type-skip-optional-pointer: true
        market_ticker:
          type: string
          description: The ticker of the market for this block trade
        price_centi_cents:
          type: integer
          format: int64
          description: >-
            Price per contract in centi-cents, hundredths of a cent (5000 is
            $0.50)
        centicount:
          type: integer
          format: int64
          description: >-
            Number of contracts in centicounts, hundredths of a contract (100 is
            one contract)
        maker_side:
          type: string
          description: The maker side of the trade
          enum:
            - 'yes'
            - 'no'
        expiration_ts:
          type: string
          format: date-time
          description: Expiration time of the proposal
        status:
          type: string
          description: >-
            Current status of the proposal: pending, executed, cancelled (by the
            proposer, or on expiry) or rejected (by a counterparty)
        created_ts:
          type: string
          format: date-time
          description: Timestamp when the proposal was created
        updated_ts:
          type: string
          format: date-time
          description: Timestamp when the proposal was last updated
        buyer_accepted:
          type: boolean
          description: Whether the buyer has accepted the proposal
        seller_accepted:
          type: boolean
          description: Whether the seller has accepted the proposal
        buyer_accepted_ts:
          type: string
          format: date-time
          description: Timestamp when the buyer accepted
        seller_accepted_ts:
          type: string
          format: date-time
          description: Timestamp when the seller accepted
        executed_ts:
          type: string
          format: date-time
          description: Timestamp when the proposal was executed
        buyer_order_id:
          type: string
          description: Order ID for the buyer after the proposal is executed
          x-go-type-skip-optional-pointer: true
        seller_order_id:
          type: string
          description: Order ID for the seller after the proposal is executed
          x-go-type-skip-optional-pointer: true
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