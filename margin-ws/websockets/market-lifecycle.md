---
url: https://docs.kalshi.com/margin-ws/websockets/market-lifecycle
lastmod: 2026-12-21T22:39:41.027Z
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

# Market Lifecycle

> Market deactivation, pre-open, and activation notifications.

The channel sends nothing when a market is finally settled. Drop a market's
`is_deactivated` and `is_pre_open` when `corporate_actions` sends its `final_settlement`.

Requirements:
- no additional channel-level auth beyond the authenticated WebSocket connection
- receives every margin market; `market_ticker` filters are not supported
- no snapshot on subscribe; a market's state is sent only when it next changes
- takes no subscription updates: an `update_subscription` with any action, and a repeated `subscribe`, that pass command validation return `ok` and change nothing. A command that fails validation returns that validation error instead (see the error code table). This channel never returns error code 13




## AsyncAPI

````yaml perps_asyncapi.yaml market_lifecycle_v2
id: market_lifecycle_v2
title: Market Lifecycle
description: >
  Market deactivation, pre-open, and activation notifications.


  The channel sends nothing when a market is finally settled. Drop a market's

  `is_deactivated` and `is_pre_open` when `corporate_actions` sends its
  `final_settlement`.


  Requirements:

  - no additional channel-level auth beyond the authenticated WebSocket
  connection

  - receives every margin market; `market_ticker` filters are not supported

  - no snapshot on subscribe; a market's state is sent only when it next changes

  - takes no subscription updates: an `update_subscription` with any action, and
  a repeated `subscribe`, that pass command validation return `ok` and change
  nothing. A command that fails validation returns that validation error instead
  (see the error code table). This channel never returns error code 13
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
address: market_lifecycle_v2
parameters: []
bindings: []
operations:
  - &ref_0
    id: receiveMarketLifecycleV2
    title: Market Lifecycle Event
    description: Receive market deactivation, pre-open and activation notifications
    type: send
    messages:
      - &ref_1
        id: marketLifecycleV2
        contentType: application/json
        payload:
          - name: Market Lifecycle V2
            description: Market deactivated, entered a pre-open session, or activated
            type: object
            properties:
              - name: type
                type: string
                description: market_lifecycle_v2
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
                  - name: market_ticker
                    type: string
                    description: Unique market identifier
                    required: true
                  - name: event_type
                    type: string
                    enumValues:
                      - activated
                      - deactivated
                    required: true
                  - name: is_deactivated
                    type: boolean
                    description: >-
                      Whether trading on the market is paused, because it is
                      halted, outside its trading hours, waiting for its first
                      open, in a pre-open session, or past its close time.
                    required: true
                  - name: is_pre_open
                    type: boolean
                    description: >-
                      Whether the market is in a pre-open session. During the
                      session, non-crossing limit orders that can rest, with or
                      without an expiration, can be placed, amended, and
                      canceled but nothing executes. The session continues if
                      trading hours open before it ends. `is_deactivated` is
                      true throughout. False once the market's close time has
                      passed.
                    required: true
                  - name: pre_open
                    type: object
                    description: >-
                      The pre-open session the market is in. Present while
                      `is_pre_open` is true and omitted otherwise.
                    required: false
                    properties:
                      - name: start_ts_ms
                        type: integer
                        description: >-
                          Unix timestamp in milliseconds for the start of the
                          session.
                        required: true
                      - name: end_ts_ms
                        type: integer
                        description: >-
                          Unix timestamp in milliseconds for the scheduled end
                          of the session.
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
              const: market_lifecycle_v2
              x-parser-schema-id: <anonymous-schema-71>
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
                - market_ticker
                - event_type
                - is_deactivated
                - is_pre_open
              properties:
                market_ticker:
                  type: string
                  description: Unique market identifier
                  x-parser-schema-id: marketTicker
                event_type:
                  type: string
                  enum:
                    - activated
                    - deactivated
                  x-parser-schema-id: <anonymous-schema-73>
                is_deactivated:
                  type: boolean
                  description: >-
                    Whether trading on the market is paused, because it is
                    halted, outside its trading hours, waiting for its first
                    open, in a pre-open session, or past its close time.
                  x-parser-schema-id: <anonymous-schema-74>
                is_pre_open:
                  type: boolean
                  description: >-
                    Whether the market is in a pre-open session. During the
                    session, non-crossing limit orders that can rest, with or
                    without an expiration, can be placed, amended, and canceled
                    but nothing executes. The session continues if trading hours
                    open before it ends. `is_deactivated` is true throughout.
                    False once the market's close time has passed.
                  x-parser-schema-id: <anonymous-schema-75>
                pre_open:
                  type: object
                  description: >-
                    The pre-open session the market is in. Present while
                    `is_pre_open` is true and omitted otherwise.
                  required:
                    - start_ts_ms
                    - end_ts_ms
                  properties:
                    start_ts_ms:
                      type: integer
                      format: int64
                      description: >-
                        Unix timestamp in milliseconds for the start of the
                        session.
                      x-parser-schema-id: <anonymous-schema-76>
                    end_ts_ms:
                      type: integer
                      format: int64
                      description: >-
                        Unix timestamp in milliseconds for the scheduled end of
                        the session.
                      x-parser-schema-id: <anonymous-schema-77>
                  x-parser-schema-id: marginMarketPreOpen
              x-parser-schema-id: <anonymous-schema-72>
            sending_ts_ms:
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: marginMarketLifecycleV2Payload
        title: Market Lifecycle V2
        description: Market deactivated, entered a pre-open session, or activated
        example: |-
          {
            "type": "market_lifecycle_v2",
            "sending_ts_ms": 1792000000150,
            "sid": 13,
            "seq": 4,
            "msg": {
              "market_ticker": "KXBTCPERP",
              "event_type": "deactivated",
              "is_deactivated": true,
              "is_pre_open": false
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: marketLifecycleV2
    bindings: []
    extensions:
      - id: x-parser-unique-object-id
        value: market_lifecycle_v2
sendOperations: []
receiveOperations:
  - *ref_0
sendMessages: []
receiveMessages:
  - *ref_1
extensions:
  - id: x-parser-unique-object-id
    value: market_lifecycle_v2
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