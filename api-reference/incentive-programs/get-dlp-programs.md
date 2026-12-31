---
url: https://docs.kalshi.com/api-reference/incentive-programs/get-dlp-programs
lastmod: 2026-12-30T15:38:59.386Z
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

# Get DLP Programs

>  The public listing of the Designated Liquidity Provider (DLP) program, the one behind the DLP Rewards page: the programs taking bids, with their incentive period, the number of DLPs sought and when bidding closes; and the programs whose DLPs are selected and whose incentive period has not ended, with how many were selected. It carries no rates, makers, or quoting requirements. It lists every program, in every category: the DLP Rewards page also leaves out the categories a visitor's website restriction blocks, and this endpoint does not, as `GET /incentive_programs` does not.



## OpenAPI

````yaml /openapi.yaml get /dlp_programs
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
  /dlp_programs:
    get:
      tags:
        - incentive-programs
      summary: Get DLP Programs
      description: ' The public listing of the Designated Liquidity Provider (DLP) program, the one behind the DLP Rewards page: the programs taking bids, with their incentive period, the number of DLPs sought and when bidding closes; and the programs whose DLPs are selected and whose incentive period has not ended, with how many were selected. It carries no rates, makers, or quoting requirements. It lists every program, in every category: the DLP Rewards page also leaves out the categories a visitor''s website restriction blocks, and this endpoint does not, as `GET /incentive_programs` does not.'
      operationId: GetDlpPrograms
      responses:
        '200':
          description: DLP programs retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetDlpProgramsResponse'
        '500':
          $ref: '#/components/responses/InternalServerError'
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
    GetDlpProgramsResponse:
      type: object
      required:
        - bidding_periods
        - incentivized_series
      properties:
        bidding_periods:
          type: array
          description: Programs whose round is taking bids now.
          items:
            $ref: '#/components/schemas/DlpBiddingProgram'
        incentivized_series:
          type: array
          description: >-
            Programs whose DLPs are selected and whose incentive period has not
            ended.
          items:
            $ref: '#/components/schemas/DlpIncentivizedProgram'
    DlpBiddingProgram:
      type: object
      required:
        - id
        - category
        - title
        - series_tickers
        - period_start
        - period_end
        - target_dlps
        - closes_ts
      properties:
        id:
          type: string
          description: The program's id.
        category:
          type: string
          description: The program's category, as the DLP program's caps table names it.
        title:
          type: string
        series_tickers:
          type: array
          description: The series the program covers.
          items:
            type: string
        period_start:
          type: string
          format: date-time
          description: When the incentive period starts.
        period_end:
          type: string
          format: date-time
          description: When the incentive period ends.
        target_dlps:
          type: integer
          format: int32
          description: How many DLPs the program seeks.
        closes_ts:
          type: string
          format: date-time
          description: When bidding closes.
    DlpIncentivizedProgram:
      type: object
      required:
        - id
        - category
        - title
        - series_tickers
        - period_start
        - period_end
        - selected_dlps
      properties:
        id:
          type: string
          description: The program's id.
        category:
          type: string
          description: The program's category, as the DLP program's caps table names it.
        title:
          type: string
        series_tickers:
          type: array
          description: The series the program covers.
          items:
            type: string
        period_start:
          type: string
          format: date-time
          description: When the incentive period starts.
        period_end:
          type: string
          format: date-time
          description: When the incentive period ends.
        selected_dlps:
          type: integer
          format: int32
          description: How many DLPs were selected.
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
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.