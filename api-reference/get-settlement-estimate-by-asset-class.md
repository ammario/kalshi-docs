---
url: https://docs.kalshi.com/api-reference/get-settlement-estimate-by-asset-class
lastmod: 2026-12-30T15:38:56.783Z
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

# Get Settlement Estimate By Asset Class

> Estimated next settlement amounts for the authenticated clearing member, keyed by asset class, including per-subtrader and per-group breakdowns. Asset classes where the member has no margin activity are omitted. `subtrader_breakdowns` and `group_breakdowns` together contain at most the 1,000 entries with the largest maintenance margin requirement; `omitted_subtrader_count` and `omitted_group_count` report how many entries of each type were left out. `user_breakdown` always aggregates across all subtraders. The two settlement balances are reported separately for futures and swaps.



## OpenAPI

````yaml /perps_scm_openapi.yaml get /margin/settlement_estimate_by_asset_class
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
  /margin/settlement_estimate_by_asset_class:
    get:
      summary: Get Settlement Estimate By Asset Class
      description: >-
        Estimated next settlement amounts for the authenticated clearing member,
        keyed by asset class, including per-subtrader and per-group breakdowns.
        Asset classes where the member has no margin activity are omitted.
        `subtrader_breakdowns` and `group_breakdowns` together contain at most
        the 1,000 entries with the largest maintenance margin requirement;
        `omitted_subtrader_count` and `omitted_group_count` report how many
        entries of each type were left out. `user_breakdown` always aggregates
        across all subtraders. The two settlement balances are reported
        separately for futures and swaps.
      operationId: GetSettlementEstimateByAssetClass
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetSettlementEstimateByAssetClassResponse'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
        '403':
          $ref: '#/components/responses/ForbiddenError'
        '500':
          $ref: '#/components/responses/InternalServerError'
components:
  schemas:
    GetSettlementEstimateByAssetClassResponse:
      type: object
      required:
        - estimates
        - settlement_balance_centicents
        - settlement_balance_fp
        - swaps_settlement_balance_centicents
        - swaps_settlement_balance_fp
        - collateral_balances
        - swaps_collateral_balances
      properties:
        swaps_collateral_balances:
          $ref: '#/components/schemas/SwapsSettlementCollateralBalances'
        collateral_balances:
          $ref: '#/components/schemas/SettlementCollateralBalances'
        estimates:
          type: object
          description: >-
            Map of asset class to the estimated next settlement for that asset
            class.
          additionalProperties:
            $ref: '#/components/schemas/AssetClassSettlementEstimate'
        settlement_balance_centicents:
          type: integer
          format: int64
          description: Available futures settlement balance in centicents.
        settlement_balance_fp:
          type: string
          description: >-
            Available futures settlement balance in dollars with 6 decimal
            places.
        swaps_settlement_balance_centicents:
          type: integer
          format: int64
          description: Available swaps settlement balance in centicents.
        swaps_settlement_balance_fp:
          type: string
          description: Available swaps settlement balance in dollars with 6 decimal places.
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
    AssetClassSettlementEstimate:
      type: object
      required:
        - next_runtime
      properties:
        user_breakdown:
          $ref: '#/components/schemas/SettlementEstimate'
          description: Estimated next settlement for this asset class.
        subtrader_breakdowns:
          type: object
          description: Map of subtrader ID to that portfolio's settlement estimate.
          additionalProperties:
            $ref: '#/components/schemas/SettlementEstimate'
        group_breakdowns:
          type: object
          description: >-
            Map of margin group ID to that portfolio's netted settlement
            estimate.
          additionalProperties:
            $ref: '#/components/schemas/SettlementEstimate'
        omitted_subtrader_count:
          type: integer
          format: int64
          description: >-
            Number of subtraders omitted from subtrader_breakdowns. Their
            amounts are still included in user_breakdown.
        omitted_group_count:
          type: integer
          format: int64
          description: >-
            Number of groups omitted from group_breakdowns. Their amounts are
            still included in user_breakdown.
        next_runtime:
          type: string
          format: date-time
          description: Next settlement time for this asset class.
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
    SettlementEstimate:
      type: object
      required:
        - variation_margin_centicents
        - variation_margin_fp
        - total_fees_centicents
        - maintenance_margin_delta_centicents
        - maintenance_margin_required_centicents
        - total_amount_centicents
        - total_amount_fp
      properties:
        variation_margin_centicents:
          type: integer
          format: int64
          description: Variation margin.
        variation_margin_fp:
          type: string
          description: >-
            variation_margin_centicents as a fixed-point dollar string with 6
            decimal places.
        total_fees_centicents:
          type: integer
          format: int64
          description: Total fees.
        maintenance_margin_delta_centicents:
          type: integer
          format: int64
          description: Change in maintenance margin requirement.
        maintenance_margin_required_centicents:
          type: integer
          format: int64
          description: Maintenance margin requirement.
        total_amount_centicents:
          type: integer
          format: int64
          description: Estimated total settlement amount.
        total_amount_fp:
          type: string
          description: >-
            total_amount_centicents as a fixed-point dollar string with 6
            decimal places.
        positions:
          type: object
          description: Map of market ticker to that market's settlement estimate.
          additionalProperties:
            $ref: '#/components/schemas/MarketSettlementEstimate'
    MarketSettlementEstimate:
      type: object
      required:
        - quantity_centicount
        - variation_margin_centicents
        - variation_margin_fp
        - notional_value_centicents
        - notional_value_fp
      properties:
        quantity_centicount:
          type: integer
          format: int64
          description: Position quantity in centicounts.
        variation_margin_centicents:
          type: integer
          format: int64
          description: Variation margin for this market.
        variation_margin_fp:
          type: string
          description: >-
            variation_margin_centicents as a fixed-point dollar string with 6
            decimal places.
        notional_value_centicents:
          type: integer
          format: int64
          description: Notional value for this market.
        notional_value_fp:
          type: string
          description: >-
            notional_value_centicents as a fixed-point dollar string with 6
            decimal places.
        session_avg_price_fp:
          type: string
          description: >-
            Average entry price for the current settlement session, as a
            fixed-point dollar string. Omitted when the position quantity is
            zero.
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