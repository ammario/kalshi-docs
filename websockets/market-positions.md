---
url: https://docs.kalshi.com/websockets/market-positions
lastmod: 2026-12-08T20:32:04.607Z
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

# Market Positions

> Real-time updates of your positions in markets. Requires authentication.

**Requirements:**
- Authentication required
- Market specification optional (omit to receive all positions)
- Filters are by `market_ticker`/`market_tickers` only; `market_id`/`market_ids` are not supported
- Supports `update_subscription` with `add_markets` / `delete_markets`
- An empty market filter means all markets, so adding markets to a subscription created without a filter narrows it: after `add_markets`, or a repeated `subscribe` naming markets, it receives only those markets. Removing the last market with `delete_markets` removes the filter, and the subscription receives all positions again
- Updates sent when your position changes due to trades, settlements, etc.
- Messages carry no `seq` and are not ordered against the `fill` channel: the position update for a trade can arrive after its `fill` message. Do not assume your position is current when a fill arrives

**Monetary Values:**
All monetary values are returned as fixed-point dollar strings with 6 decimals (`_dollars` suffix).

**Use case:** Portfolio tracking, position monitoring, P&L calculations




## AsyncAPI

````yaml asyncapi.yaml market_positions
id: market_positions
title: Market Positions
description: >
  Real-time updates of your positions in markets. Requires authentication.


  **Requirements:**

  - Authentication required

  - Market specification optional (omit to receive all positions)

  - Filters are by `market_ticker`/`market_tickers` only;
  `market_id`/`market_ids` are not supported

  - Supports `update_subscription` with `add_markets` / `delete_markets`

  - An empty market filter means all markets, so adding markets to a
  subscription created without a filter narrows it: after `add_markets`, or a
  repeated `subscribe` naming markets, it receives only those markets. Removing
  the last market with `delete_markets` removes the filter, and the subscription
  receives all positions again

  - Updates sent when your position changes due to trades, settlements, etc.

  - Messages carry no `seq` and are not ordered against the `fill` channel: the
  position update for a trade can arrive after its `fill` message. Do not assume
  your position is current when a fill arrives


  **Monetary Values:**

  All monetary values are returned as fixed-point dollar strings with 6 decimals
  (`_dollars` suffix).


  **Use case:** Portfolio tracking, position monitoring, P&L calculations
servers:
  - id: production
    protocol: wss
    host: external-api-ws.kalshi.com
    bindings: []
    variables: []
address: market_positions
parameters: []
bindings: []
operations:
  - &ref_1
    id: receiveMarketPosition
    title: Market Position Update
    description: Receive updates for your market positions
    type: send
    messages:
      - &ref_2
        id: marketPosition
        contentType: application/json
        payload:
          - name: Market Position Update
            description: Real-time position updates for authenticated user
            type: object
            properties:
              - name: type
                type: string
                description: market_position
                required: true
              - name: sid
                type: integer
                description: >-
                  Server-generated subscription identifier (sid) used to
                  identify the channel
                required: true
              - name: msg
                type: object
                required: true
                properties:
                  - name: user_id
                    type: string
                    description: User ID for the position
                    required: true
                  - name: market_ticker
                    type: string
                    description: Unique market identifier
                    examples: &ref_0
                      - FED-23DEC-T3.00
                      - HIGHNY-22DEC23-B53.5
                    required: true
                  - name: position_fp
                    type: string
                    description: Fixed-point net position (2 decimals)
                    required: true
                  - name: position_cost_dollars
                    type: string
                    description: >-
                      Current cost basis of the position as a fixed-point dollar
                      string
                    required: true
                  - name: realized_pnl_dollars
                    type: string
                    description: Realized profit/loss as a fixed-point dollar string
                    required: true
                  - name: fees_paid_dollars
                    type: string
                    description: Total fees paid as a fixed-point dollar string
                    required: true
                  - name: position_fee_cost_dollars
                    type: string
                    description: Total position fee cost as a fixed-point dollar string
                    required: true
                  - name: volume_fp
                    type: string
                    description: Fixed-point total volume traded (2 decimals)
                    required: true
                  - name: subaccount
                    type: integer
                    description: Optional subaccount number for the position
                    required: false
              - name: sending_ts_ms
                type: integer
                description: >-
                  Unix timestamp in milliseconds when Kalshi queued this message
                  at the network layer.
                required: false
        headers: []
        jsonPayloadSchema:
          type: object
          required:
            - type
            - sid
            - msg
          properties:
            type:
              type: string
              const: market_position
              x-parser-schema-id: <anonymous-schema-142>
            sid:
              type: integer
              description: >-
                Server-generated subscription identifier (sid) used to identify
                the channel
              minimum: 1
              x-parser-schema-id: subscriptionId
            msg:
              type: object
              required:
                - user_id
                - market_ticker
                - position_fp
                - position_cost_dollars
                - realized_pnl_dollars
                - fees_paid_dollars
                - position_fee_cost_dollars
                - volume_fp
              properties:
                user_id:
                  type: string
                  description: User ID for the position
                  x-parser-schema-id: <anonymous-schema-144>
                market_ticker:
                  type: string
                  description: Unique market identifier
                  examples: *ref_0
                  x-parser-schema-id: marketTicker
                position_fp:
                  type: string
                  description: Fixed-point net position (2 decimals)
                  x-rust-type: i64
                  x-rust-serialize-with: ws::dto::serde_money::serialize_centicount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-145>
                position_cost_dollars:
                  type: string
                  description: >-
                    Current cost basis of the position as a fixed-point dollar
                    string
                  x-rust-type: common::types::Value
                  x-rust-serialize-with: ws::dto::serde_money::serialize_value_microcent_dollars
                  x-parser-schema-id: <anonymous-schema-146>
                realized_pnl_dollars:
                  type: string
                  description: Realized profit/loss as a fixed-point dollar string
                  x-rust-type: common::types::Value
                  x-rust-serialize-with: ws::dto::serde_money::serialize_value_microcent_dollars
                  x-parser-schema-id: <anonymous-schema-147>
                fees_paid_dollars:
                  type: string
                  description: Total fees paid as a fixed-point dollar string
                  x-rust-type: common::types::Value
                  x-rust-serialize-with: ws::dto::serde_money::serialize_value_microcent_dollars
                  x-parser-schema-id: <anonymous-schema-148>
                position_fee_cost_dollars:
                  type: string
                  description: Total position fee cost as a fixed-point dollar string
                  x-rust-type: common::types::Value
                  x-rust-serialize-with: ws::dto::serde_money::serialize_value_microcent_dollars
                  x-parser-schema-id: <anonymous-schema-149>
                volume_fp:
                  type: string
                  description: Fixed-point total volume traded (2 decimals)
                  x-rust-type: i64
                  x-rust-serialize-with: ws::dto::serde_money::serialize_centicount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-150>
                subaccount:
                  type: integer
                  description: Optional subaccount number for the position
                  x-parser-schema-id: <anonymous-schema-151>
              x-parser-schema-id: <anonymous-schema-143>
            sending_ts_ms:
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: marketPositionPayload
        title: Market Position Update
        description: Real-time position updates for authenticated user
        example: |-
          {
            "type": "market_position",
            "sending_ts_ms": 1669149841234,
            "sid": 14,
            "msg": {
              "user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
              "market_ticker": "FED-23DEC-T3.00",
              "position_fp": "100.00",
              "position_cost_dollars": "50.000000",
              "realized_pnl_dollars": "10.000000",
              "fees_paid_dollars": "1.000000",
              "position_fee_cost_dollars": "0.500000",
              "volume_fp": "15.00"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: marketPosition
    bindings: []
    extensions:
      - id: x-parser-unique-object-id
        value: market_positions
sendOperations: []
receiveOperations:
  - *ref_1
sendMessages: []
receiveMessages:
  - *ref_2
extensions:
  - id: x-parser-unique-object-id
    value: market_positions
securitySchemes:
  - id: apiKey
    name: apiKey
    type: apiKey
    description: |
      API key authentication required for WebSocket connections.
      The API key should be provided during the WebSocket handshake.
    in: user
    extensions: []

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.