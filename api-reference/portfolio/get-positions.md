---
url: https://docs.kalshi.com/api-reference/portfolio/get-positions
lastmod: 2026-12-28T23:41:27.397Z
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

# Get Positions

> Returns unsettled positions by default, including closed markets awaiting determination or settlement. These may retain non-zero quantities and cost basis. Check the market's `status` via `GET /markets/{ticker}` for trading status.

Set `settlement_status=settled` for unarchived settled positions or `all` for both states. These results paginate by event ticker; cursors are specific to settlement status. Archived positions are available via `GET /historical/positions`.

Use `count_filter=position` for non-zero net holdings, including closed, unsettled markets. Without a count filter, results may include fully exited positions with trading history, realized P&L, or fees.

Pages are counted in events: `limit` caps the number of `event_positions` entries, and every market position of those events that matches the other filters is returned, so `market_positions` can hold more than `limit` entries. Each `event_positions` entry aggregates the event's market positions that match the other filters, such as `count_filter` and `settlement_status`, rather than everything ever traded in the event. `ticker` then narrows `market_positions` to that market without changing the `event_positions` entry: with `count_filter=position`, for example, the event totals leave out the fees and realized P&L of markets in the event that have been fully exited.

When both `ticker` and `event_ticker` are supplied, `ticker` takes precedence and `event_ticker` is ignored: `ticker` selects the event the market belongs to, even when `event_ticker` names a different event. The returned rows still depend on matching positions. The `event_positions` entry is present only when at least one market position in that event matches the other filters, and `market_positions` holds the requested market's row only when that market's own position matches them. With `count_filter=position`, for example, a fully exited market with a sibling market still held returns the event entry and an empty `market_positions`; when nothing in the event matches, both lists are empty.

Registered partners may also use a user OAuth access token with the explicitly granted read::compliance_partner scope.

Available to direct member accounts. FCM member accounts receive 403 with code `permission_denied` here and use `GET /fcm/positions` instead.




## OpenAPI

````yaml /openapi.yaml get /portfolio/positions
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
  /portfolio/positions:
    get:
      tags:
        - portfolio
      summary: Get Positions
      description: >
        Returns unsettled positions by default, including closed markets
        awaiting determination or settlement. These may retain non-zero
        quantities and cost basis. Check the market's `status` via `GET
        /markets/{ticker}` for trading status.


        Set `settlement_status=settled` for unarchived settled positions or
        `all` for both states. These results paginate by event ticker; cursors
        are specific to settlement status. Archived positions are available via
        `GET /historical/positions`.


        Use `count_filter=position` for non-zero net holdings, including closed,
        unsettled markets. Without a count filter, results may include fully
        exited positions with trading history, realized P&L, or fees.


        Pages are counted in events: `limit` caps the number of
        `event_positions` entries, and every market position of those events
        that matches the other filters is returned, so `market_positions` can
        hold more than `limit` entries. Each `event_positions` entry aggregates
        the event's market positions that match the other filters, such as
        `count_filter` and `settlement_status`, rather than everything ever
        traded in the event. `ticker` then narrows `market_positions` to that
        market without changing the `event_positions` entry: with
        `count_filter=position`, for example, the event totals leave out the
        fees and realized P&L of markets in the event that have been fully
        exited.


        When both `ticker` and `event_ticker` are supplied, `ticker` takes
        precedence and `event_ticker` is ignored: `ticker` selects the event the
        market belongs to, even when `event_ticker` names a different event. The
        returned rows still depend on matching positions. The `event_positions`
        entry is present only when at least one market position in that event
        matches the other filters, and `market_positions` holds the requested
        market's row only when that market's own position matches them. With
        `count_filter=position`, for example, a fully exited market with a
        sibling market still held returns the event entry and an empty
        `market_positions`; when nothing in the event matches, both lists are
        empty.


        Registered partners may also use a user OAuth access token with the
        explicitly granted read::compliance_partner scope.


        Available to direct member accounts. FCM member accounts receive 403
        with code `permission_denied` here and use `GET /fcm/positions` instead.
      operationId: GetPositions
      parameters:
        - $ref: '#/components/parameters/PositionsCursorQuery'
        - $ref: '#/components/parameters/PositionsLimitQuery'
        - $ref: '#/components/parameters/CountFilterQuery'
        - $ref: '#/components/parameters/PositionSettlementStatusQuery'
        - name: sort_by
          in: query
          required: false
          description: >-
            Order event groups by ticker ascending. Omit to use the default
            ordering: most recently updated event first for unsettled positions;
            `settlement_status=settled` and `all` are always ordered by event
            ticker.
          schema:
            type: string
            enum:
              - event_ticker
        - $ref: '#/components/parameters/TickerQuery'
        - $ref: '#/components/parameters/SingleEventTickerQuery'
        - $ref: '#/components/parameters/SubaccountQueryDefaultPrimary'
        - $ref: '#/components/parameters/ExchangeIndexFilterQuery'
      responses:
        '200':
          description: Positions retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetPositionsResponse'
        '400':
          $ref: '#/components/responses/BadRequestError'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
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
  parameters:
    PositionsCursorQuery:
      name: cursor
      in: query
      description: >-
        Cursor returned by the previous page. Keep filters and sort_by unchanged
        while paginating.
      schema:
        type: string
    PositionsLimitQuery:
      name: limit
      in: query
      description: Number of events (`event_positions` entries) per page. Defaults to 100.
      schema:
        type: integer
        format: int32
        minimum: 1
        maximum: 1000
        default: 100
    CountFilterQuery:
      name: count_filter
      in: query
      description: >
        Comma-separated filters combined with OR: `position` (non-zero net
        contracts), `total_traded` (any contracts traded, including fully exited
        positions). Omit for no count filter.
      schema:
        type: string
    PositionSettlementStatusQuery:
      name: settlement_status
      in: query
      description: >-
        Filters settlement state, not trading status: `unsettled` (default),
        `settled` (not yet archived), or `all` (both live states).
      schema:
        type: string
        enum:
          - unsettled
          - settled
          - all
        default: unsettled
    TickerQuery:
      name: ticker
      in: query
      description: Filter by market ticker
      schema:
        type: string
        x-go-type-skip-optional-pointer: true
    SingleEventTickerQuery:
      name: event_ticker
      in: query
      description: Event ticker to filter by. Only a single event ticker is supported.
      schema:
        type: string
        x-go-type-skip-optional-pointer: true
    SubaccountQueryDefaultPrimary:
      name: subaccount
      in: query
      required: false
      description: >-
        Subaccount number (0 for primary, 1-63 for subaccounts). Defaults to 0.
        Subaccount-restricted API keys default to their locked subaccount and
        must omit this parameter or pass their locked subaccount.
      schema:
        type: integer
        minimum: 0
    ExchangeIndexFilterQuery:
      name: exchange_index
      in: query
      description: >-
        Filter results by exchange shard. Omit to return results from all
        exchange shards.
      schema:
        type: integer
        format: int32
        minimum: 0
        x-oapi-codegen-extra-tags:
          validate: omitempty,gte=0
  schemas:
    GetPositionsResponse:
      type: object
      required:
        - market_positions
        - event_positions
      properties:
        cursor:
          type: string
          description: >-
            The Cursor represents a pointer to the next page of records in the
            pagination. Use the value returned here in the cursor query
            parameter for this end-point to get the next page containing limit
            records. An empty value of this field indicates there is no next
            page.
        market_positions:
          type: array
          items:
            $ref: '#/components/schemas/MarketPosition'
          description: List of market positions
        event_positions:
          type: array
          items:
            $ref: '#/components/schemas/EventPosition'
          description: List of event positions
    MarketPosition:
      type: object
      required:
        - ticker
        - exchange_index
        - total_traded_dollars
        - position_fp
        - market_exposure_dollars
        - realized_pnl_dollars
        - fees_paid_dollars
        - last_updated_ts
        - netting_enabled
      properties:
        ticker:
          type: string
          description: Unique identifier for the market
          x-go-type-skip-optional-pointer: true
        exchange_index:
          $ref: '#/components/schemas/ExchangeIndex'
        total_traded_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Total spent trading this market in dollars, including past trades;
            not the remaining position's cost or value.
        position_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            Signed net contracts as a fixed-point string: positive for YES,
            negative for NO, zero for no net position.
        market_exposure_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Cost basis of the remaining position in dollars, excluding fees; not
            current market value or realized loss.
        realized_pnl_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Locked in profit and loss, in dollars, before fees. Fees are
            reported separately in `fees_paid_dollars`.
        fees_paid_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Fees paid on fill orders, in dollars
        last_updated_ts:
          type: string
          format: date-time
          description: Last time the position is updated
        netting_enabled:
          type: boolean
          description: >-
            Whether netting applies to this position's event. Set at the
            subaccount's first order in the event.
    EventPosition:
      type: object
      required:
        - event_ticker
        - total_cost_dollars
        - total_cost_shares_fp
        - event_exposure_dollars
        - realized_pnl_dollars
        - fees_paid_dollars
      properties:
        event_ticker:
          type: string
          description: Unique identifier for events
        total_cost_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Total spent on this event in dollars
        total_cost_shares_fp:
          $ref: '#/components/schemas/FixedPointCount'
          description: >-
            String representation of the total number of shares traded on this
            event (including both YES and NO contracts)
        event_exposure_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Cost of the aggregate event position in dollars
        realized_pnl_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: >-
            Locked in profit and loss, in dollars, before fees. Fees are
            reported separately in `fees_paid_dollars`.
        fees_paid_dollars:
          $ref: '#/components/schemas/FixedPointDollars'
          description: Fees paid on fill orders, in dollars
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
    ExchangeIndex:
      type: integer
      description: Identifier for an exchange shard.
      example: 0
    FixedPointDollars:
      type: string
      description: >-
        Fixed-point US dollar string. Most request fields accept 2-4 decimal
        places (e.g., "0.56", "0.5600"); responses emit up to 6. Valid quote
        intervals for a given market are constrained by that market's price
        level structure.
      example: '0.5600'
    FixedPointCount:
      type: string
      description: >-
        Fixed-point contract count string (2 decimals, e.g., "10.00"; referred
        to as "fp" in field names). Requests accept 0-2 decimal places (e.g.,
        "10", "10.0", "10.00"); responses always emit 2 decimals. Fractional
        contract values (e.g., "2.50") are supported; the minimum granularity is
        0.01 contracts.
      example: '10.00'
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
        User OAuth access token with read::compliance_partner, issued to an
        explicitly authorized partner. Accepted only on current and historical
        fills and current portfolio positions endpoints; generic read and
        partner client-credentials tokens do not grant access.

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.