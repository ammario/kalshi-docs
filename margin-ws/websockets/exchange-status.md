---
url: https://docs.kalshi.com/margin-ws/websockets/exchange-status
lastmod: 2026-12-31T03:09:52.481Z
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

# Exchange Status

> Track `trading_active` and `exchange_active` by `instrument_type`. Both must be true for trading
to be open. See `market_lifecycle_v2` for per-market halts and trading hours.




## AsyncAPI

````yaml perps_asyncapi.yaml exchange_status
id: exchange_status
title: Exchange Status
description: >
  Track `trading_active` and `exchange_active` by `instrument_type`. Both must
  be true for trading

  to be open. See `market_lifecycle_v2` for per-market halts and trading hours.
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
address: exchange_status
parameters: []
bindings: []
operations:
  - &ref_0
    id: receiveExchangeStatus
    title: Receive Exchange Status
    type: send
    messages:
      - &ref_1
        id: exchangeStatus
        contentType: application/json
        payload:
          - name: Exchange Status
            description: Exchange-wide trading and exchange status changes
            type: object
            properties:
              - name: type
                type: string
                description: exchange_status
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
                  - name: instrument_type
                    type: string
                    enumValues:
                      - future
                      - swap
                    required: true
                  - name: exchange_active
                    type: boolean
                    description: >-
                      False while the exchange for this instrument type is
                      paused. Present on exchange status messages.
                    required: false
                  - name: trading_active
                    type: boolean
                    description: >-
                      False while trading is paused for this instrument type.
                      Present on trading messages.
                    required: false
                  - name: ts_ms
                    type: integer
                    description: >-
                      Unix timestamp in milliseconds when the exchange published
                      the change.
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
              const: exchange_status
              x-parser-schema-id: <anonymous-schema-155>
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
                - instrument_type
                - ts_ms
              properties:
                instrument_type:
                  type: string
                  enum:
                    - future
                    - swap
                  x-parser-schema-id: instrumentType
                exchange_active:
                  type: boolean
                  description: >-
                    False while the exchange for this instrument type is paused.
                    Present on exchange status messages.
                  x-parser-schema-id: <anonymous-schema-157>
                trading_active:
                  type: boolean
                  description: >-
                    False while trading is paused for this instrument type.
                    Present on trading messages.
                  x-parser-schema-id: <anonymous-schema-158>
                ts_ms:
                  type: integer
                  format: int64
                  description: >-
                    Unix timestamp in milliseconds when the exchange published
                    the change.
                  x-parser-schema-id: <anonymous-schema-159>
              x-parser-schema-id: <anonymous-schema-156>
            sending_ts_ms:
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: marginExchangeStatusPayload
        title: Exchange Status
        description: Exchange-wide trading and exchange status changes
        example: |-
          {
            "type": "exchange_status",
            "sending_ts_ms": 1733047200123,
            "sid": 3,
            "seq": 1,
            "msg": {
              "instrument_type": "future",
              "trading_active": false,
              "ts_ms": 1733047200000
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: exchangeStatus
    bindings: []
    extensions:
      - id: x-parser-unique-object-id
        value: exchange_status
sendOperations: []
receiveOperations:
  - *ref_0
sendMessages: []
receiveMessages:
  - *ref_1
extensions:
  - id: x-parser-unique-object-id
    value: exchange_status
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