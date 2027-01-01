---
url: https://docs.kalshi.com/margin-ws/websockets/user-fills
lastmod: 2026-12-22T17:38:44.261Z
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

# User Fills

> Private fill notifications for the authenticated user on the margin exchange. `side` is `bid` when you bought and `ask` when you sold.

In an opening auction, your order gets one `fill` per opposing order it trades against. Both sides share a `trade_id` and have `is_taker` set to true.

Requirements:
- authenticated connection
- market specification optional via `market_ticker` or `market_tickers`
- supports `update_subscription` with `add_markets` and `delete_markets`
- an empty market filter means all markets, so adding markets to a subscription created without a filter narrows it: after `add_markets`, or a repeated `subscribe` naming markets, it receives only those markets. Removing the last market with `delete_markets` removes the filter, and the subscription receives all your fills again
- messages carry no `seq`




## AsyncAPI

````yaml perps_asyncapi.yaml fill
id: fill
title: User Fills
description: >
  Private fill notifications for the authenticated user on the margin exchange.
  `side` is `bid` when you bought and `ask` when you sold.


  In an opening auction, your order gets one `fill` per opposing order it trades
  against. Both sides share a `trade_id` and have `is_taker` set to true.


  Requirements:

  - authenticated connection

  - market specification optional via `market_ticker` or `market_tickers`

  - supports `update_subscription` with `add_markets` and `delete_markets`

  - an empty market filter means all markets, so adding markets to a
  subscription created without a filter narrows it: after `add_markets`, or a
  repeated `subscribe` naming markets, it receives only those markets. Removing
  the last market with `delete_markets` removes the filter, and the subscription
  receives all your fills again

  - messages carry no `seq`
servers:
  - id: production
    protocol: wss
    host: external-api-margin-ws.kalshi.com
    bindings: []
    variables: []
  - id: demo
    protocol: wss
    host: external-api-margin-ws.demo.kalshi.co
    bindings: []
    variables: []
address: fill
parameters: []
bindings: []
operations:
  - &ref_0
    id: receiveFill
    title: Fill Notification
    type: send
    messages:
      - &ref_1
        id: fill
        contentType: application/json
        payload:
          - name: Fill Update
            description: Private margin fill information for the authenticated user
            type: object
            properties:
              - name: type
                type: string
                description: fill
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
                  - name: trade_id
                    type: string
                    required: true
                  - name: order_id
                    type: string
                    required: true
                  - name: client_order_id
                    type: string
                    required: false
                  - name: market_ticker
                    type: string
                    description: Unique market identifier
                    required: true
                  - name: is_taker
                    type: boolean
                    required: true
                  - name: side
                    type: string
                    enumValues:
                      - bid
                      - ask
                    required: true
                  - name: ts_ms
                    type: integer
                    description: Unix timestamp in milliseconds.
                    required: true
                  - name: price
                    type: string
                    required: true
                  - name: count
                    type: string
                    required: true
                  - name: fee_cost
                    type: string
                    required: true
                  - name: post_position
                    type: string
                    required: true
                  - name: subaccount
                    type: integer
                    required: false
                  - name: subaccount_type
                    type: string
                    description: >-
                      How the subaccount is margined. `cross` for the primary
                      account and numbered subaccounts, `isolated` for a
                      market's isolated subaccount, and `managed_isolated` for a
                      managed isolated subaccount, whose number is the same as
                      the market's isolated subaccount number.
                    enumValues:
                      - cross
                      - isolated
                      - managed_isolated
                    required: false
                  - name: order_source
                    type: string
                    description: >
                      `system` for liquidations, margin exit or trailing-stop

                      triggers, and auto-rebalance orders. `user` for every
                      other

                      order.
                    enumValues:
                      - user
                      - system
                    required: true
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
              const: fill
              x-parser-schema-id: <anonymous-schema-119>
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
                - trade_id
                - order_id
                - market_ticker
                - is_taker
                - side
                - ts_ms
                - price
                - count
                - fee_cost
                - post_position
                - order_source
              properties:
                trade_id:
                  type: string
                  format: uuid
                  x-parser-schema-id: <anonymous-schema-121>
                order_id:
                  type: string
                  format: uuid
                  x-parser-schema-id: <anonymous-schema-122>
                client_order_id:
                  type: string
                  x-parser-schema-id: <anonymous-schema-123>
                market_ticker:
                  type: string
                  description: Unique market identifier
                  x-parser-schema-id: marketTicker
                is_taker:
                  type: boolean
                  x-parser-schema-id: <anonymous-schema-124>
                side:
                  type: string
                  enum:
                    - bid
                    - ask
                  x-parser-schema-id: bookSide
                ts_ms:
                  type: integer
                  format: int64
                  description: Unix timestamp in milliseconds.
                  x-parser-schema-id: <anonymous-schema-125>
                price:
                  type: string
                  x-rust-type: common::types::Price
                  x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                  x-parser-schema-id: <anonymous-schema-126>
                count:
                  type: string
                  x-rust-type: common::types::Amount
                  x-rust-serialize-with: ws::dto::serde_money::serialize_amount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-127>
                fee_cost:
                  type: string
                  x-rust-type: crate::wire::CenticentDollars
                  x-parser-schema-id: <anonymous-schema-128>
                post_position:
                  type: string
                  x-rust-type: i64
                  x-rust-serialize-with: ws::dto::serde_money::serialize_centicount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-129>
                subaccount:
                  type: integer
                  x-parser-schema-id: <anonymous-schema-130>
                subaccount_type:
                  type: string
                  enum:
                    - cross
                    - isolated
                    - managed_isolated
                  description: >-
                    How the subaccount is margined. `cross` for the primary
                    account and numbered subaccounts, `isolated` for a market's
                    isolated subaccount, and `managed_isolated` for a managed
                    isolated subaccount, whose number is the same as the
                    market's isolated subaccount number.
                  x-parser-schema-id: subaccountType
                order_source:
                  type: string
                  enum:
                    - user
                    - system
                  description: |
                    `system` for liquidations, margin exit or trailing-stop
                    triggers, and auto-rebalance orders. `user` for every other
                    order.
                  x-parser-schema-id: <anonymous-schema-131>
              x-parser-schema-id: <anonymous-schema-120>
            sending_ts_ms:
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: marginFillPayload
        title: Fill Update
        description: Private margin fill information for the authenticated user
        example: |-
          {
            "type": "<string>",
            "sid": 123,
            "msg": {
              "trade_id": "<string>",
              "order_id": "<string>",
              "client_order_id": "<string>",
              "market_ticker": "<string>",
              "is_taker": true,
              "side": "<string>",
              "ts_ms": 123,
              "price": "<string>",
              "count": "<string>",
              "fee_cost": "<string>",
              "post_position": "<string>",
              "subaccount": 123,
              "subaccount_type": "<string>",
              "order_source": "<string>"
            },
            "sending_ts_ms": 123
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: fill
    bindings: []
    extensions:
      - id: x-parser-unique-object-id
        value: fill
sendOperations: []
receiveOperations:
  - *ref_0
sendMessages: []
receiveMessages:
  - *ref_1
extensions:
  - id: x-parser-unique-object-id
    value: fill
securitySchemes:
  - id: apiKey
    name: apiKey
    type: apiKey
    description: |
      API key authentication required for margin WebSocket connections.
      The API key headers are provided during the WebSocket handshake.
    in: user
    extensions: []

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.