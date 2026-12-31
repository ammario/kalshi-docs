---
url: https://docs.kalshi.com/margin-rest/portfolio/get-balance
lastmod: 2026-12-30T15:39:00.296Z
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

# Get Balance

> Endpoint for retrieving the balance breakdown for the authenticated user. Open to direct members and FCM members; a user who is not enabled for margin trading gets 403. Returns the account-wide settled funds and, for each subaccount, position value, account equity, maintenance and initial margin requirements, margin locked by resting orders, and available balance.
Subaccount-restricted API keys read only their locked subaccount's balance, and the response omits the account-wide `settled_funds` total.
Resource-bound MCP OAuth tokens may read the owner's balance with read::mcp_portfolio.


> [!NOTE]
>
> **Rate limit:** 5 tokens per request, or 50 tokens when `compute_available_balance=true` (the available-balance computation scans all resting orders). See `GET /trade-api/v2/account/endpoint_costs` for current non-default endpoint costs.


## OpenAPI

````yaml /perps_openapi.yaml get /margin/balance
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
  /margin/balance:
    get:
      tags:
        - portfolio
      summary: Get Balance
      description: >
        Endpoint for retrieving the balance breakdown for the authenticated
        user. Open to direct members and FCM members; a user who is not enabled
        for margin trading gets 403. Returns the account-wide settled funds and,
        for each subaccount, position value, account equity, maintenance and
        initial margin requirements, margin locked by resting orders, and
        available balance.

        Subaccount-restricted API keys read only their locked subaccount's
        balance, and the response omits the account-wide `settled_funds` total.

        Resource-bound MCP OAuth tokens may read the owner's balance with
        read::mcp_portfolio.
      operationId: GetMarginBalance
      parameters:
        - name: instrument_type
          in: query
          required: false
          description: Instrument for cash, positions, and margin. Defaults to futures.
          schema:
            $ref: '#/components/schemas/InstrumentType'
          x-go-type-skip-optional-pointer: true
        - name: compute_available_balance
          in: query
          required: false
          schema:
            type: boolean
            default: false
          x-go-type-skip-optional-pointer: true
          description: >-
            When true, computes available_balance per subaccount at an increased
            rate limit cost. Available balance is 0 when the flag is false or
            omitted.
      responses:
        '200':
          description: Margin balance retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetMarginBalanceResponse'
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
  schemas:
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
    GetMarginBalanceResponse:
      type: object
      required:
        - subaccount_balances
      properties:
        subaccount_balances:
          type: array
          items:
            $ref: '#/components/schemas/MarginSubaccountBalance'
          description: >-
            Per-subaccount balance breakdown. Subaccount-restricted API keys
            receive only their locked subaccount.
        settled_funds:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Total settled funds across all subaccounts in fixed-point dollars.
            Omitted when access is restricted to a subaccount.
    MarginSubaccountBalance:
      type: object
      required:
        - subaccount
        - subaccount_type
        - position_value
        - account_equity
        - maintenance_margin
        - initial_margin
        - resting_orders_margin
        - available_balance
      properties:
        subaccount:
          type: integer
          description: >-
            The subaccount number (0 for primary, 1-63 for subaccounts, 64-4095
            for a market's isolated subaccount)
        subaccount_type:
          $ref: '#/components/schemas/SubaccountType'
        position_value:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Mark-to-market value of open positions for this subaccount in
            fixed-point dollars
        account_equity:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Account equity for this subaccount in fixed-point dollars. 0 for
            self clearing members.
        maintenance_margin:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Maintenance margin requirement for this subaccount in fixed-point
            dollars
        initial_margin:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Initial margin requirement for this subaccount in fixed-point
            dollars. 0 for self clearing members.
        resting_orders_margin:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Margin locked by resting orders for this subaccount in fixed-point
            dollars. 0 unless compute_available_balance is passed.
        available_balance:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Available balance for this subaccount in fixed-point dollars. 0 for
            institutional users or if compute_available_balance was not passed.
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
    SubaccountType:
      type: string
      enum:
        - cross
        - isolated
        - auto_rebalance
        - managed_isolated
        - swaps
      x-enum-varnames:
        - SubaccountTypeCross
        - SubaccountTypeIsolated
        - SubaccountTypeAutoRebalance
        - SubaccountTypeManagedIsolated
        - SubaccountTypeSwaps
      description: >-
        How the subaccount is margined. `cross` for the primary account and
        numbered subaccounts, `isolated` for a market's isolated subaccount,
        `auto_rebalance` for an auto-rebalanced isolated position, which shares
        its market's isolated subaccount number, `managed_isolated` for a
        managed isolated position, whose subaccount number is the same as the
        market's isolated subaccount number, and `swaps` for a cross-margined
        swaps wallet, whose subaccount number is its swaps code.
  responses:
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
    kalshiOauthAccessToken:
      type: http
      scheme: bearer
      description: >-
        User OAuth access token. A token a user grants to a connected app is
        accepted with read::portfolio on margin balance, positions, orders (the
        list and a single order), fills, funding history, corporate action
        payment history, and risk, and with write::trade on creating, amending,
        decreasing, and canceling a single margin order. A token with
        read::compliance_partner, issued to an explicitly authorized partner, is
        accepted only on margin fills and margin positions in this lane. A
        resource-bound MCP token with read::mcp_portfolio is accepted on margin
        balance, positions, orders, fills, and risk. Generic read and partner
        client-credentials tokens do not grant access.

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.