---
url: https://docs.kalshi.com/margin-ws/websockets/opening-auction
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

# Opening Auction

> The indicative opening price of a market in a pre-open session that accepts crossing orders,
and the result of its opening auction.

`indicative_opening_price` is sent when the price or quantity at which the resting orders
would trade if the auction ran now changes. A `count` of "0.00" with no price means there is
no indicative opening price. `auction` is sent once when an opening auction trades: every
order it fills trades at `price`, and `count` is the total quantity traded.
Auction trades are not sent on `trade`.

Requirements:
- no additional channel-level auth beyond the authenticated WebSocket connection
- market specification optional via `market_ticker` or `market_tickers`
- no snapshot on subscribe
- supports `update_subscription` with `add_markets` and `delete_markets`
- a repeated `subscribe` or an `update_subscription` without `market_ticker`/`market_tickers` returns error code 14
- an empty market filter means all markets, so adding markets to a subscription created without a filter narrows it: after `add_markets`, or a repeated `subscribe` naming markets, it receives only those markets. Removing the last market with `delete_markets` removes the filter, and the subscription receives every market again




## AsyncAPI

````yaml perps_asyncapi.yaml auction
id: auction
title: Opening Auction
description: >
  The indicative opening price of a market in a pre-open session that accepts
  crossing orders,

  and the result of its opening auction.


  `indicative_opening_price` is sent when the price or quantity at which the
  resting orders

  would trade if the auction ran now changes. A `count` of "0.00" with no price
  means there is

  no indicative opening price. `auction` is sent once when an opening auction
  trades: every

  order it fills trades at `price`, and `count` is the total quantity traded.

  Auction trades are not sent on `trade`.


  Requirements:

  - no additional channel-level auth beyond the authenticated WebSocket
  connection

  - market specification optional via `market_ticker` or `market_tickers`

  - no snapshot on subscribe

  - supports `update_subscription` with `add_markets` and `delete_markets`

  - a repeated `subscribe` or an `update_subscription` without
  `market_ticker`/`market_tickers` returns error code 14

  - an empty market filter means all markets, so adding markets to a
  subscription created without a filter narrows it: after `add_markets`, or a
  repeated `subscribe` naming markets, it receives only those markets. Removing
  the last market with `delete_markets` removes the filter, and the subscription
  receives every market again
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
address: auction
parameters: []
bindings: []
operations:
  - &ref_5
    id: receiveIndicativeOpeningPrice
    title: Indicative Opening Price
    type: send
    messages:
      - &ref_7
        id: indicativeOpeningPrice
        contentType: application/json
        payload:
          - name: Indicative Opening Price
            description: >-
              Price and quantity at which the opening auction would trade if it
              ran now
            type: object
            properties:
              - name: type
                type: string
                description: indicative_opening_price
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
                  - name: indicative_opening_price
                    type: string
                    description: >-
                      Price in US dollars at which the resting orders would
                      trade. Omitted when there is none.
                    required: false
                  - name: count
                    type: string
                    description: >-
                      Quantity that would trade at that price. "0.00" when there
                      is no indicative opening price.
                    required: true
                  - name: ts_ms
                    type: integer
                    description: Unix timestamp in milliseconds.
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
              const: indicative_opening_price
              x-parser-schema-id: <anonymous-schema-107>
            sid: &ref_0
              type: integer
              description: >-
                Server-generated subscription identifier (sid) used to identify
                the channel
              minimum: 1
              x-parser-schema-id: subscriptionId
            seq: &ref_1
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
                - count
                - ts_ms
              properties:
                market_ticker: &ref_2
                  type: string
                  description: Unique market identifier
                  x-parser-schema-id: marketTicker
                indicative_opening_price:
                  type: string
                  description: >-
                    Price in US dollars at which the resting orders would trade.
                    Omitted when there is none.
                  x-rust-type: common::types::Price
                  x-rust-serialize-with: ws::dto::serde_money::serialize_option_price_dollars
                  x-parser-schema-id: <anonymous-schema-109>
                count:
                  type: string
                  description: >-
                    Quantity that would trade at that price. "0.00" when there
                    is no indicative opening price.
                  x-rust-type: common::types::Amount
                  x-rust-serialize-with: ws::dto::serde_money::serialize_amount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-110>
                ts_ms:
                  type: integer
                  format: int64
                  description: Unix timestamp in milliseconds.
                  x-parser-schema-id: <anonymous-schema-111>
              x-parser-schema-id: <anonymous-schema-108>
            sending_ts_ms: &ref_3
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: marginIndicativeOpeningPricePayload
        title: Indicative Opening Price
        description: >-
          Price and quantity at which the opening auction would trade if it ran
          now
        example: |-
          {
            "type": "indicative_opening_price",
            "sending_ts_ms": 1792000860150,
            "sid": 14,
            "seq": 2,
            "msg": {
              "market_ticker": "KXNVDAPERP",
              "indicative_opening_price": "101.0000",
              "count": "10.00",
              "ts_ms": 1792000860123
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: indicativeOpeningPrice
    bindings: []
    extensions: &ref_4
      - id: x-parser-unique-object-id
        value: auction
  - &ref_6
    id: receiveAuction
    title: Opening Auction Result
    type: send
    messages:
      - &ref_8
        id: auction
        contentType: application/json
        payload:
          - name: Opening Auction Result
            description: Price and total quantity traded in an opening auction
            type: object
            properties:
              - name: type
                type: string
                description: auction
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
                  - name: price
                    type: string
                    description: >-
                      Price in US dollars at which every order filled by the
                      auction traded.
                    required: true
                  - name: count
                    type: string
                    description: Total quantity traded in the auction.
                    required: true
                  - name: ts_ms
                    type: integer
                    description: Unix timestamp in milliseconds.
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
              const: auction
              x-parser-schema-id: <anonymous-schema-112>
            sid: *ref_0
            seq: *ref_1
            msg:
              type: object
              required:
                - market_ticker
                - price
                - count
                - ts_ms
              properties:
                market_ticker: *ref_2
                price:
                  type: string
                  description: >-
                    Price in US dollars at which every order filled by the
                    auction traded.
                  x-rust-type: common::types::Price
                  x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                  x-parser-schema-id: <anonymous-schema-114>
                count:
                  type: string
                  description: Total quantity traded in the auction.
                  x-rust-type: common::types::Amount
                  x-rust-serialize-with: ws::dto::serde_money::serialize_amount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-115>
                ts_ms:
                  type: integer
                  format: int64
                  description: Unix timestamp in milliseconds.
                  x-parser-schema-id: <anonymous-schema-116>
              x-parser-schema-id: <anonymous-schema-113>
            sending_ts_ms: *ref_3
          x-parser-schema-id: marginAuctionPayload
        title: Opening Auction Result
        description: Price and total quantity traded in an opening auction
        example: |-
          {
            "type": "auction",
            "sending_ts_ms": 1792000900150,
            "sid": 14,
            "seq": 3,
            "msg": {
              "market_ticker": "KXNVDAPERP",
              "price": "101.0000",
              "count": "10.00",
              "ts_ms": 1792000900123
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: auction
    bindings: []
    extensions: *ref_4
sendOperations: []
receiveOperations:
  - *ref_5
  - *ref_6
sendMessages: []
receiveMessages:
  - *ref_7
  - *ref_8
extensions:
  - id: x-parser-unique-object-id
    value: auction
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