---
url: https://docs.kalshi.com/api-reference/milestone/get-milestones
lastmod: 2026-12-28T03:13:56.498Z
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

# Get Milestones

> Endpoint for listing milestones. A milestone's `details.status`, when present, is maintained by a periodic background job. It lags the game's live state and may be stale or inaccurate, for example remaining `live` after the game ends. For game status, prefer live data, which is updated far more often: `live_data.details.status` from `GET /live_data/milestone/{milestone_id}`, or each entry's `details.status` from `GET /live_data/batch`. Scores are in the sport-specific fields of that live data `details` object.



## OpenAPI

````yaml /openapi.yaml get /milestones
openapi: 3.0.0
info:
  title: Kalshi Trade API Manual Endpoints
  version: 3.42.0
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
  /milestones:
    get:
      tags:
        - milestone
      summary: Get Milestones
      description: >-
        Endpoint for listing milestones. A milestone's `details.status`, when
        present, is maintained by a periodic background job. It lags the game's
        live state and may be stale or inaccurate, for example remaining `live`
        after the game ends. For game status, prefer live data, which is updated
        far more often: `live_data.details.status` from `GET
        /live_data/milestone/{milestone_id}`, or each entry's `details.status`
        from `GET /live_data/batch`. Scores are in the sport-specific fields of
        that live data `details` object.
      operationId: GetMilestones
      parameters:
        - name: limit
          in: query
          description: >-
            Number of milestones to return per page. Values above 500 are
            treated as 500.
          required: true
          schema:
            type: integer
            minimum: 1
            maximum: 500
        - name: minimum_start_date
          in: query
          description: Minimum start date to filter milestones. Format RFC3339 timestamp
          required: false
          schema:
            type: string
            format: date-time
        - name: category
          in: query
          description: >-
            Filter by milestone category. E.g. Sports, Elections, Esports,
            Crypto.
          required: false
          schema:
            type: string
            example: Sports
        - name: competition
          in: query
          description: >-
            Filter by competition. E.g. Pro Football, Pro Basketball (M), Pro
            Baseball, Pro Hockey, College Football.
          required: false
          schema:
            type: string
            example: Pro Football
        - name: source_id
          in: query
          description: Filter by source id
          required: false
          schema:
            type: string
        - name: type
          in: query
          description: >-
            Filter by milestone type. E.g. football_game, basketball_game,
            soccer_tournament_multi_leg, baseball_game, hockey_match,
            political_race.
          required: false
          schema:
            type: string
            example: football_game
        - name: related_event_ticker
          in: query
          description: Filter by related event ticker
          required: false
          schema:
            type: string
        - name: cursor
          in: query
          description: >-
            Pagination cursor. Use the cursor value returned from the previous
            response to get the next page of results
          required: false
          schema:
            type: string
        - name: min_updated_ts
          in: query
          required: false
          description: >-
            Filter milestones with metadata updated after this Unix timestamp
            (in seconds). Use this to efficiently poll for changes.
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: Milestones retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetMilestonesResponse'
        '400':
          description: Bad Request
        '401':
          description: Unauthorized
        '500':
          description: Internal Server Error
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
    GetMilestonesResponse:
      type: object
      required:
        - milestones
      properties:
        milestones:
          type: array
          items:
            $ref: '#/components/schemas/Milestone'
          description: List of milestones.
        cursor:
          type: string
          description: >-
            Cursor for pagination. Pass it as `cursor` to get the next page.
            Empty when there are no more results.
    Milestone:
      type: object
      required:
        - id
        - category
        - type
        - start_date
        - related_event_tickers
        - title
        - notification_message
        - details
        - primary_event_tickers
        - last_updated_ts
      properties:
        id:
          type: string
          description: Unique identifier for the milestone.
        category:
          type: string
          description: Category of the milestone. E.g. Sports, Elections, Esports, Crypto.
          example: Sports
        type:
          type: string
          description: >-
            Type of the milestone. E.g. football_game, basketball_game,
            soccer_tournament_multi_leg, baseball_game, hockey_match,
            golf_tournament, political_race.
          example: football_game
        start_date:
          type: string
          format: date-time
          description: Start date of the milestone.
        end_date:
          type: string
          format: date-time
          nullable: true
          description: End date of the milestone, if any.
        related_event_tickers:
          type: array
          items:
            type: string
          description: List of event tickers related to this milestone.
        title:
          type: string
          description: Title of the milestone.
        notification_message:
          type: string
          description: Notification message for the milestone.
        source_id:
          type: string
          nullable: true
          description: Source id of milestone if available.
        source_ids:
          type: object
          additionalProperties:
            type: string
          description: Source ids of milestone if available.
        details:
          type: object
          additionalProperties: true
          x-go-type: json.RawMessage
          description: >-
            Additional details about the milestone. `details.status`, when
            present, is maintained by a periodic background job. It lags the
            game's live state and may be stale or inaccurate, for example
            remaining `live` after the game ends. For game status, prefer live
            data, which is updated far more often: `live_data.details.status`
            from `GET /live_data/milestone/{milestone_id}`, or each entry's
            `details.status` from `GET /live_data/batch`. Scores are in the
            sport-specific fields of that live data `details` object.
        primary_event_tickers:
          type: array
          items:
            type: string
          description: >-
            List of event tickers directly related to the outcome of this
            milestone.
        last_updated_ts:
          type: string
          format: date-time
          description: Last time this milestone was updated.

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.