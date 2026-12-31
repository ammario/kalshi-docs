---
url: https://docs.kalshi.com/api-reference/get-guaranty-fund-balance
lastmod: 2026-12-30T15:38:56.879Z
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

# Get Guaranty Fund Balance

> Guaranty fund contribution balance for the authenticated clearing member, in total and for each guaranty fund pool.



## OpenAPI

````yaml /perps_scm_openapi.yaml get /margin/guaranty_fund_balance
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
  /margin/guaranty_fund_balance:
    get:
      summary: Get Guaranty Fund Balance
      description: >-
        Guaranty fund contribution balance for the authenticated clearing
        member, in total and for each guaranty fund pool.
      operationId: GetGuarantyFundBalance
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetGuarantyFundBalanceResponse'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
        '403':
          $ref: '#/components/responses/ForbiddenError'
        '500':
          $ref: '#/components/responses/InternalServerError'
components:
  schemas:
    GetGuarantyFundBalanceResponse:
      type: object
      required:
        - user_id
        - amount_centicents
        - updated_ts
        - pools
      properties:
        user_id:
          type: string
        amount_centicents:
          type: integer
          format: int64
          description: >-
            Guaranty fund contribution balance across every pool. Zero when no
            contribution has been made yet.
        updated_ts:
          type: string
          format: date-time
          description: Timestamp of the most recent contribution entry.
        pools:
          type: array
          description: >-
            The balance split by guaranty fund pool, with one entry for every
            pool. Their amounts add up to amount_centicents.
          items:
            $ref: '#/components/schemas/GuarantyFundPoolBalance'
    GuarantyFundPoolBalance:
      type: object
      required:
        - instrument_type
        - amount_centicents
        - updated_ts
      properties:
        instrument_type:
          type: string
          enum:
            - future
            - swap
          description: 'The pool: future for the futures pool, swap for the swaps pool.'
        amount_centicents:
          type: integer
          format: int64
          description: >-
            Contribution balance held in this pool. Zero for a pool you have not
            funded.
        updated_ts:
          type: string
          format: date-time
          nullable: true
          description: >-
            Timestamp of the pool's most recent contribution entry; null for a
            pool you have not funded.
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