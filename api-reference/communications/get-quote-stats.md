---
url: https://docs.kalshi.com/api-reference/communications/get-quote-stats
lastmod: 2026-12-30T15:38:58.785Z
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

# Get Quote Stats

> How many of your latest 10,000 accepted quotes you confirmed, and how many count toward the [quote timeout](/getting_started/rfqs#post-only-quotes).

**Quote burst:** once an hour, if you would be timed out, you get a three-minute burst instead, during which a lower confirmation rate is allowed.

**Rate limit:** one request per second, in its own bucket.




## OpenAPI

````yaml /openapi.yaml get /communications/quotes/stats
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
  /communications/quotes/stats:
    get:
      tags:
        - communications
      summary: Get Quote Stats
      description: >
        How many of your latest 10,000 accepted quotes you confirmed, and how
        many count toward the [quote
        timeout](/getting_started/rfqs#post-only-quotes).


        **Quote burst:** once an hour, if you would be timed out, you get a
        three-minute burst instead, during which a lower confirmation rate is
        allowed.


        **Rate limit:** one request per second, in its own bucket.
      operationId: GetQuoteStats
      responses:
        '200':
          description: Quote stats retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetQuoteStatsResponse'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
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
  schemas:
    GetQuoteStatsResponse:
      type: object
      required:
        - single
        - batch
      properties:
        single:
          allOf:
            - $ref: '#/components/schemas/QuoteCounts'
          description: Your accepted quotes on single RFQs.
        batch:
          allOf:
            - $ref: '#/components/schemas/QuoteCounts'
          description: >-
            Your accepted quotes on RFQ batches. An accepted batch quote counts
            once.
        last_burst_started_ts:
          type: string
          format: date-time
          description: When your latest burst began. Omitted if you have had none.
    QuoteCounts:
      type: object
      required:
        - accepted_count
        - confirmed_count
        - penalized_count
      properties:
        accepted_count:
          type: integer
          description: Accepted quotes.
        confirmed_count:
          type: integer
          description: >-
            Of those, the quotes you confirmed, apart from any in
            `penalized_count`.
        penalized_count:
          type: integer
          description: >-
            Of those, the quotes cancelled in a way that counts toward your
            quote timeout.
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
    UnauthorizedError:
      description: Unauthorized - authentication required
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