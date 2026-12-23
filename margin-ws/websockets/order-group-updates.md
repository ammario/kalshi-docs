---
url: https://docs.kalshi.com/margin-ws/websockets/order-group-updates
lastmod: 2026-05-31T16:40:04.239Z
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

# Order Group Updates

> Real-time order group lifecycle and limit updates. Requires authentication.

**Requirements:**
- Authentication required
- Market specification ignored
- Updates sent when order groups are created, triggered, reset, deleted, or have limits updated

**Use case:** Tracking order group lifecycle and limits




## AsyncAPI

````yaml perps_asyncapi.yaml order_group_updates
id: order_group_updates
title: Order Group Updates
description: >
  Real-time order group lifecycle and limit updates. Requires authentication.


  **Requirements:**

  - Authentication required

  - Market specification ignored

  - Updates sent when order groups are created, triggered, reset, deleted, or
  have limits updated


  **Use case:** Tracking order group lifecycle and limits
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
address: order_group_updates
parameters: []
bindings: []
operations:
  - &ref_0
    id: receiveOrderGroupUpdates
    title: Order Group Updates
    description: Receive order group lifecycle and limit updates
    type: send
    messages:
      - &ref_1
        id: orderGroupUpdates
        contentType: application/json
        payload:
          - name: Order Group Updates
            description: Order group lifecycle and limit updates for authenticated user
            type: object
            properties:
              - name: type
                type: string
                description: order_group_updates
                required: true
              - name: sid
                type: integer
                description: >-
                  Server-generated subscription identifier (sid) used to
                  identify the channel
                required: true
              - name: seq
                type: integer
                description: >
                  Sequential number that should be checked if you want to
                  guarantee you received all the messages. Used for
                  snapshot/delta consistency.

                  Each subscription (`sid`) has its own sequence, starting at 1
                  and increasing by 1 with every message that carries `seq`.

                  On channels whose data messages carry `seq`, `ok` and `error`
                  responses sent on that `sid` also take a sequence number.

                  `ticker`, `fill`, and `user_orders` data messages carry no
                  `seq`; on every channel the final `unsubscribed` does.
                required: true
              - name: msg
                type: object
                required: true
                properties:
                  - name: event_type
                    type: string
                    description: Order group event type
                    enumValues:
                      - created
                      - triggered
                      - reset
                      - deleted
                      - limit_updated
                    required: true
                  - name: order_group_id
                    type: string
                    description: Order group identifier
                    required: true
                  - name: contracts_limit_fp
                    type: string
                    description: >-
                      Updated contracts limit in fixed-point (2 decimals).
                      Present for "created" and "limit_updated" events only.
                    required: false
                  - name: ts_ms
                    type: integer
                    description: >-
                      Matching engine timestamp at which the event was
                      processed, as Unix epoch milliseconds.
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
            - seq
            - msg
          properties:
            type:
              type: string
              const: order_group_updates
              x-parser-schema-id: <anonymous-schema-144>
            sid:
              type: integer
              description: >-
                Server-generated subscription identifier (sid) used to identify
                the channel
              minimum: 1
              x-parser-schema-id: subscriptionId
            seq:
              type: integer
              description: >
                Sequential number that should be checked if you want to
                guarantee you received all the messages. Used for snapshot/delta
                consistency.

                Each subscription (`sid`) has its own sequence, starting at 1
                and increasing by 1 with every message that carries `seq`.

                On channels whose data messages carry `seq`, `ok` and `error`
                responses sent on that `sid` also take a sequence number.

                `ticker`, `fill`, and `user_orders` data messages carry no
                `seq`; on every channel the final `unsubscribed` does.
              minimum: 1
              x-parser-schema-id: sequenceNumber
            msg:
              type: object
              required:
                - event_type
                - order_group_id
                - ts_ms
              properties:
                event_type:
                  type: string
                  description: Order group event type
                  enum:
                    - created
                    - triggered
                    - reset
                    - deleted
                    - limit_updated
                  x-parser-schema-id: <anonymous-schema-146>
                order_group_id:
                  type: string
                  description: Order group identifier
                  x-parser-schema-id: <anonymous-schema-147>
                contracts_limit_fp:
                  type: string
                  description: >-
                    Updated contracts limit in fixed-point (2 decimals). Present
                    for "created" and "limit_updated" events only.
                  x-rust-type: common::types::Amount
                  x-rust-serialize-with: >-
                    ws::dto::serde_money::serialize_option_amount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-148>
                ts_ms:
                  type: integer
                  format: int64
                  description: >-
                    Matching engine timestamp at which the event was processed,
                    as Unix epoch milliseconds.
                  x-parser-schema-id: <anonymous-schema-149>
              x-parser-schema-id: <anonymous-schema-145>
            sending_ts_ms:
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: orderGroupUpdatesPayload
        title: Order Group Updates
        description: Order group lifecycle and limit updates for authenticated user
        example: |-
          {
            "type": "order_group_updates",
            "sending_ts_ms": 1733047200123,
            "sid": 21,
            "seq": 7,
            "msg": {
              "event_type": "limit_updated",
              "order_group_id": "og_123",
              "contracts_limit_fp": "150.00",
              "ts_ms": 1733047200000
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: orderGroupUpdates
    bindings: []
    extensions:
      - id: x-parser-unique-object-id
        value: order_group_updates
sendOperations: []
receiveOperations:
  - *ref_0
sendMessages: []
receiveMessages:
  - *ref_1
extensions:
  - id: x-parser-unique-object-id
    value: order_group_updates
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