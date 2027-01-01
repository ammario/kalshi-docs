---
url: https://docs.kalshi.com/api-reference/get-settlement-balance
lastmod: 2026-12-31T09:45:20.152Z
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

# Get Settlement Balance

> Available and locked settlement balances for the authenticated clearing member, reported separately for futures and swaps.



## OpenAPI

````yaml /perps_scm_openapi.yaml get /margin/settlement_balance
openapi: 3.0.0
info:
  title: Kalshi Clearing Member API
  version: 0.0.1
  description: >
    Klear API endpoints available to clearing members —

    institutional users who clear margin activity directly with

    Kalshi.


    ## Authentication


    All endpoints require an admin access token passed in the `Authorization`
    header:


    `Authorization: Bearer <admin_user_id>:<access_token>`


    To generate an access token and obtain your admin user id, sign in at

    https://klearing.kalshi.com, and navigate to the "Security" page.


    If you are in the process of onboarding to be a clearing member,

    please contact your contact at Kalshi for credentials. Otherwise,

    please contact institutional@kalshi.com.
servers:
  - url: https://api.klear.kalshi.com/klear-api/v1
    description: Production
  - url: https://demo-api.kalshi.co/klear-api/v1
    description: Demo
security:
  - kalshiBearer: []
paths:
  /margin/settlement_balance:
    get:
      summary: Get Settlement Balance
      description: >-
        Available and locked settlement balances for the authenticated clearing
        member, reported separately for futures and swaps.
      operationId: GetSettlementBalance
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetSettlementBalanceResponse'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
        '403':
          $ref: '#/components/responses/ForbiddenError'
        '500':
          $ref: '#/components/responses/InternalServerError'
components:
  schemas:
    GetSettlementBalanceResponse:
      type: object
      required:
        - user_id
        - balance_available_centicents
        - balance_available_fp
        - locked_balance_centicents
        - locked_balance_fp
        - swaps_balance_available_centicents
        - swaps_balance_available_fp
        - swaps_locked_balance_centicents
        - swaps_locked_balance_fp
        - collateral_balances
        - swaps_collateral_balances
      properties:
        swaps_collateral_balances:
          $ref: '#/components/schemas/SwapsSettlementCollateralBalances'
        collateral_balances:
          $ref: '#/components/schemas/SettlementCollateralBalances'
        user_id:
          type: string
        balance_available_centicents:
          type: integer
          format: int64
          description: Available futures settlement balance in centicents.
        balance_available_fp:
          type: string
          description: >-
            Available futures settlement balance in dollars with 6 decimal
            places.
        locked_balance_centicents:
          type: integer
          format: int64
          description: Locked futures settlement balance in centicents.
        locked_balance_fp:
          type: string
          description: Locked futures settlement balance in dollars with 6 decimal places.
        swaps_balance_available_centicents:
          type: integer
          format: int64
          description: Available swaps settlement balance in centicents.
        swaps_balance_available_fp:
          type: string
          description: Available swaps settlement balance in dollars with 6 decimal places.
        swaps_locked_balance_centicents:
          type: integer
          format: int64
          description: Locked swaps settlement balance in centicents.
        swaps_locked_balance_fp:
          type: string
          description: Locked swaps settlement balance in dollars with 6 decimal places.
    SwapsSettlementCollateralBalances:
      type: object
      description: >-
        Swaps collateral by instrument ID, including USD. Quantities are in
        native units with 6 decimal places, before valuation or haircuts.
        Instruments with zero available and locked balances are omitted. The USD
        entry includes the swaps cash shown in the top-level fields. Count it
        only once.
      additionalProperties:
        type: object
        required:
          - balance_available_fp
          - locked_balance_fp
        properties:
          balance_available_fp:
            type: string
          locked_balance_fp:
            type: string
    SettlementCollateralBalances:
      type: object
      description: >-
        Futures collateral by instrument ID, including USD. Quantities are in
        native units with 6 decimal places, before valuation or haircuts.
        Instruments with zero available and locked balances are omitted. The USD
        entry includes the futures cash shown in the top-level fields. Count it
        only once.
      additionalProperties:
        type: object
        required:
          - balance_available_fp
          - locked_balance_fp
        properties:
          balance_available_fp:
            type: string
          locked_balance_fp:
            type: string
    Error:
      type: object
      required:
        - code
        - message
      properties:
        code:
          type: string
          description: Machine-readable error code.
        message:
          type: string
          description: Human-readable error message.
        details:
          type: string
        service:
          type: string
  responses:
    UnauthorizedError:
      description: Missing or invalid authentication
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    ForbiddenError:
      description: Caller is not permitted to access this resource
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
  securitySchemes:
    kalshiBearer:
      type: http
      scheme: bearer
      bearerFormat: admin_user_id:access_token
      description: >
        Pass `Authorization: Bearer <admin_user_id>:<access_token>` on each
        request.

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.