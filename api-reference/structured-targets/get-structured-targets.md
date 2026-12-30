---
url: https://docs.kalshi.com/api-reference/structured-targets/get-structured-targets
lastmod: 2026-12-29T22:52:59.848Z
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

# Get Structured Targets

> Endpoint for listing structured targets, with optional filters by ID, type and competition. Without `ids`, results are paginated: `page_size` sets the page size (max 2000, default 100), and the response `cursor` is passed back as `cursor` to get the next page. With `ids`, every matching target is returned in one response with no `cursor`, and `type`, `competition`, `page_size`, and `cursor` are not applied.



## OpenAPI

````yaml /openapi.yaml get /structured_targets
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
  /structured_targets:
    get:
      tags:
        - structured-targets
      summary: Get Structured Targets
      description: >-
        Endpoint for listing structured targets, with optional filters by ID,
        type and competition. Without `ids`, results are paginated: `page_size`
        sets the page size (max 2000, default 100), and the response `cursor` is
        passed back as `cursor` to get the next page. With `ids`, every matching
        target is returned in one response with no `cursor`, and `type`,
        `competition`, `page_size`, and `cursor` are not applied.
      operationId: GetStructuredTargets
      parameters:
        - name: ids
          in: query
          description: >-
            Filter by specific structured target IDs. Pass multiple IDs by
            repeating the parameter (e.g. `?ids=uuid1&ids=uuid2`).
          required: false
          schema:
            type: array
            maxItems: 2000
            items:
              type: string
          style: form
          explode: true
        - name: type
          in: query
          description: Filter by structured target type
          required: false
          schema:
            type: string
            example: basketball_player
        - name: competition
          in: query
          description: >-
            Filter by competition. Matches against the league, conference,
            division, or tour in the structured target details, or any entry in
            the details leagues array.
          required: false
          schema:
            type: string
            example: NBA
        - name: page_size
          in: query
          description: Number of items per page (min 1, max 2000, default 100)
          required: false
          schema:
            type: integer
            format: int32
            minimum: 1
            maximum: 2000
            default: 100
        - name: cursor
          in: query
          description: Pagination cursor
          required: false
          schema:
            type: string
      responses:
        '200':
          description: Structured targets retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetStructuredTargetsResponse'
        '401':
          description: Unauthorized
        '500':
          description: Internal server error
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
    GetStructuredTargetsResponse:
      type: object
      properties:
        structured_targets:
          type: array
          items:
            $ref: '#/components/schemas/StructuredTarget'
        cursor:
          type: string
          description: >-
            Pagination cursor for the next page. Omitted when there are no more
            results.
    StructuredTarget:
      type: object
      properties:
        id:
          type: string
          description: Unique identifier for the structured target.
        name:
          type: string
          description: Name of the structured target.
        type:
          type: string
          description: Type of the structured target.
        details:
          type: object
          description: >-
            Additional details about the structured target. Contains flexible
            JSON data specific to the target type.
        source_id:
          type: string
          description: >-
            External source identifier for the structured target, if available
            (e.g., third-party data provider ID).
        source_ids:
          type: object
          additionalProperties:
            type: string
          description: Source ids of structured target if available.
        last_updated_ts:
          type: string
          format: date-time
          description: Timestamp when this structured target was last updated.

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.