---
url: https://docs.kalshi.com/api-reference/incentive-programs/get-incentives
lastmod: 2026-12-31T09:45:22.634Z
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

# Get Incentives

>  List incentives with optional filters. Incentives are rewards programs for trading activity on specific markets.



## OpenAPI

````yaml /openapi.yaml get /incentive_programs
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
  /incentive_programs:
    get:
      tags:
        - incentive-programs
      summary: Get Incentives
      description: ' List incentives with optional filters. Incentives are rewards programs for trading activity on specific markets.'
      operationId: GetIncentivePrograms
      parameters:
        - name: status
          in: query
          required: false
          description: >-
            Status filter. Can be "all", "active", "upcoming", "closed", or
            "paid_out". Default is "all".
          schema:
            type: string
            enum:
              - all
              - active
              - upcoming
              - closed
              - paid_out
        - name: type
          in: query
          required: false
          description: >-
            Type filter. Can be "all", "liquidity", "volume",
            "margin_maker_volume", or "margin_taker_volume". Default is "all".
          schema:
            type: string
            enum:
              - all
              - liquidity
              - volume
              - margin_maker_volume
              - margin_taker_volume
        - name: incentive_description
          in: query
          required: false
          description: Filter by exact incentive description.
          schema:
            type: string
        - name: series_ticker
          in: query
          required: false
          description: Filter to one series' incentives.
          schema:
            type: string
        - name: event_ticker
          in: query
          required: false
          description: >-
            Filter to one event's incentives. A perpetual's incentives belong to
            no event.
          schema:
            type: string
        - name: limit
          in: query
          required: false
          description: Number of results per page. Defaults to 100. Maximum value is 10000.
          schema:
            type: integer
            minimum: 1
            maximum: 10000
        - name: cursor
          in: query
          required: false
          description: Cursor for pagination
          schema:
            type: string
      responses:
        '200':
          description: Incentive programs retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetIncentiveProgramsResponse'
        '400':
          description: Invalid request parameters
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '500':
          description: Internal server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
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
    GetIncentiveProgramsResponse:
      type: object
      required:
        - incentive_programs
      properties:
        incentive_programs:
          type: array
          items:
            $ref: '#/components/schemas/IncentiveProgram'
        next_cursor:
          type: string
          description: >-
            Cursor for pagination to get the next page of results. Pass it as
            `cursor`. Empty when there are no more results.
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
    IncentiveProgram:
      type: object
      required:
        - id
        - market_id
        - market_ticker
        - incentive_type
        - incentive_description
        - start_date
        - end_date
        - period_reward
        - paid_out
      properties:
        id:
          type: string
          description: Unique identifier for the incentive program
        market_id:
          type: string
          description: >-
            The unique identifier of the market associated with this incentive
            program
        market_ticker:
          type: string
          description: >-
            The ticker symbol of the market associated with this incentive
            program
        series_ticker:
          type: string
          description: The series of the market associated with this incentive program
        event_ticker:
          type: string
          description: >-
            The event of the market associated with this incentive program;
            empty for a perpetual
        incentive_type:
          type: string
          enum:
            - liquidity
            - volume
            - margin_maker_volume
            - margin_taker_volume
          description: Type of incentive program
        incentive_description:
          type: string
          description: Plain text description of the incentive program
        start_date:
          type: string
          format: date-time
          description: Start date of the incentive program
        end_date:
          type: string
          format: date-time
          description: End date of the incentive program
        period_reward:
          type: integer
          format: int64
          description: >-
            Total reward pool for the whole period in centi-cents. A liquidity
            program that starts at or after January 1, 2027, 12:00 AM ET splits
            it into equal daily pools, one for each 24 hours from `start_date`.
            What a day pays out depends on scores and on excluded snapshots
        paid_out:
          type: boolean
          description: Whether all payments for the incentive have been submitted
        discount_factor_bps:
          type: integer
          format: int32
          nullable: true
          description: Discount factor in basis points (optional)
        target_size_fp:
          $ref: '#/components/schemas/FixedPointCount'
          nullable: true
          description: >-
            String representation of the target size for the incentive program
            (optional)
        max_reward_per_account:
          type: integer
          format: int64
          nullable: true
          description: Maximum reward per account in centi-cents (optional)
    FixedPointCount:
      type: string
      description: >-
        Fixed-point contract count string (2 decimals, e.g., "10.00"; referred
        to as "fp" in field names). Requests accept 0-2 decimal places (e.g.,
        "10", "10.0", "10.00"); responses always emit 2 decimals. Fractional
        contract values (e.g., "2.50") are supported; the minimum granularity is
        0.01 contracts.
      example: '10.00'

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.