---
url: https://docs.kalshi.com/margin-ws/websockets/market-ticker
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

# Market Ticker

> Margin market updates are delivered on a single channel. `ticker` messages include
price, top-of-book size, volume, open-interest, and optional reference/mark prices.

Messages are coalesced to at most one per market per second (latest value wins
within the window). Funding rate and `settlement_mark_price` refreshes do not send a
message on their own; the market's next message carries them.

Set `send_initial_snapshot` on `subscribe`, or on `update_subscription` with `add_markets`,
to get the current values, when available, of each market in that command's `market_ticker`
or `market_tickers`. A subscription that names no markets covers every market but gets no
initial snapshot. Seed it from `GET /margin/markets`, which has every ticker value except
`funding_rate` and `last_trade_size_fp`.

Requirements:
- no additional channel-level auth beyond the authenticated WebSocket connection
- market specification optional
- supports `market_ticker`/`market_tickers`
- supports `update_subscription` with `add_markets` and `delete_markets` on a subscription that names markets. A subscription that names no markets cannot be updated; `update_subscription` and a repeated `subscribe` return error code 13
- on a subscription that names markets, removing its last market with `delete_markets` removes the filter: it then receives every market and still accepts `update_subscription`
- messages carry no `seq`




## AsyncAPI

````yaml perps_asyncapi.yaml ticker
id: ticker
title: Market Ticker
description: >
  Margin market updates are delivered on a single channel. `ticker` messages
  include

  price, top-of-book size, volume, open-interest, and optional reference/mark
  prices.


  Messages are coalesced to at most one per market per second (latest value wins

  within the window). Funding rate and `settlement_mark_price` refreshes do not
  send a

  message on their own; the market's next message carries them.


  Set `send_initial_snapshot` on `subscribe`, or on `update_subscription` with
  `add_markets`,

  to get the current values, when available, of each market in that command's
  `market_ticker`

  or `market_tickers`. A subscription that names no markets covers every market
  but gets no

  initial snapshot. Seed it from `GET /margin/markets`, which has every ticker
  value except

  `funding_rate` and `last_trade_size_fp`.


  Requirements:

  - no additional channel-level auth beyond the authenticated WebSocket
  connection

  - market specification optional

  - supports `market_ticker`/`market_tickers`

  - supports `update_subscription` with `add_markets` and `delete_markets` on a
  subscription that names markets. A subscription that names no markets cannot
  be updated; `update_subscription` and a repeated `subscribe` return error code
  13

  - on a subscription that names markets, removing its last market with
  `delete_markets` removes the filter: it then receives every market and still
  accepts `update_subscription`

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
address: ticker
parameters: []
bindings: []
operations:
  - &ref_1
    id: receiveTicker
    title: Ticker Update
    type: send
    messages:
      - &ref_2
        id: ticker
        contentType: application/json
        payload:
          - name: Ticker Update
            description: Margin market ticker information
            type: object
            properties:
              - name: type
                type: string
                description: ticker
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
                  - name: market_ticker
                    type: string
                    description: Unique market identifier
                    required: true
                  - name: price
                    type: string
                    description: >-
                      Last traded price in USD as a fixed-point decimal string
                      (4 decimals). Spread-leg executions do not update this
                      price.
                    required: true
                  - name: bid
                    type: string
                    description: USD price as a fixed-point decimal string (4 decimals).
                    required: true
                  - name: ask
                    type: string
                    description: USD price as a fixed-point decimal string (4 decimals).
                    required: true
                  - name: bid_size_fp
                    type: string
                    required: true
                  - name: ask_size_fp
                    type: string
                    required: true
                  - name: last_trade_size_fp
                    type: string
                    required: true
                  - name: volume
                    type: string
                    description: One sided total trade volume in contracts.
                    required: true
                  - name: volume_notional_value_dollars
                    type: string
                    description: Total notional value of one sided trade volume in dollars.
                    required: true
                  - name: volume_24h
                    type: string
                    description: One sided trade volume in the last 24 hours in contracts.
                    required: true
                  - name: volume_24h_notional_value_dollars
                    type: string
                    description: >-
                      Total notional value of one sided trade volume in the last
                      24 hours in dollars.
                    required: true
                  - name: open_interest
                    type: string
                    description: One sided open interest in contracts.
                    required: true
                  - name: open_interest_notional_value_dollars
                    type: string
                    description: >-
                      Total notional value of one sided open interest in
                      dollars.
                    required: true
                  - name: reference_price
                    type: object
                    description: >-
                      Underlying reference price scaled to one contract, from
                      the market's underlying price source, when available.
                      ts_ms is the source timestamp.
                    required: false
                    properties:
                      - name: price
                        type: string
                        description: USD price as a fixed-point decimal string (4 decimals)
                        required: true
                      - name: ts_ms
                        type: integer
                        description: Unix timestamp in milliseconds.
                        required: true
                  - name: settlement_mark_price
                    type: object
                    description: >
                      Running estimate of the settlement mark price, refreshed
                      every few seconds.

                      The mark applied at each 12:00 PM and 4:00 PM ET
                      settlement is computed separately at that time and can
                      differ from this estimate.

                      Clearing members can read the applied marks from [`GET
                      /margin/settlement_prices`](/api-reference/get-settlement-prices).
                    required: false
                    properties:
                      - name: price
                        type: string
                        description: USD price as a fixed-point decimal string (4 decimals)
                        required: true
                      - name: ts_ms
                        type: integer
                        description: Unix timestamp in milliseconds.
                        required: true
                  - name: liquidation_mark_price
                    type: object
                    description: >-
                      Last published mark price used for margin and liquidation.
                      ts_ms is when it was published.
                    required: false
                    properties:
                      - name: price
                        type: string
                        description: USD price as a fixed-point decimal string (4 decimals)
                        required: true
                      - name: ts_ms
                        type: integer
                        description: Unix timestamp in milliseconds.
                        required: true
                  - name: funding_rate
                    type: object
                    required: false
                    properties:
                      - name: rate
                        type: number
                        description: Funding rate as a decimal value.
                        required: true
                      - name: next_funding_time_ms
                        type: integer
                        description: >-
                          Unix timestamp in milliseconds for the next funding
                          time.
                        required: true
                      - name: ts_ms
                        type: integer
                        description: >-
                          Unix timestamp in milliseconds for the funding
                          snapshot.
                        required: true
                  - name: ts_ms
                    type: integer
                    description: Unix timestamp in milliseconds.
                    required: true
                  - name: time
                    type: string
                    description: Market summary time (RFC3339, microsecond precision).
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
              const: ticker
              x-parser-schema-id: <anonymous-schema-78>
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
                - market_ticker
                - price
                - bid
                - ask
                - bid_size_fp
                - ask_size_fp
                - last_trade_size_fp
                - volume
                - volume_notional_value_dollars
                - volume_24h
                - volume_24h_notional_value_dollars
                - open_interest
                - open_interest_notional_value_dollars
                - ts_ms
                - time
              properties:
                market_ticker:
                  type: string
                  description: Unique market identifier
                  x-parser-schema-id: marketTicker
                price:
                  type: string
                  description: >-
                    Last traded price in USD as a fixed-point decimal string (4
                    decimals). Spread-leg executions do not update this price.
                  x-rust-type: common::types::Price
                  x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                  x-parser-schema-id: <anonymous-schema-80>
                bid:
                  type: string
                  description: USD price as a fixed-point decimal string (4 decimals).
                  x-rust-type: common::types::Price
                  x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                  x-parser-schema-id: <anonymous-schema-81>
                ask:
                  type: string
                  description: USD price as a fixed-point decimal string (4 decimals).
                  x-rust-type: common::types::Price
                  x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                  x-parser-schema-id: <anonymous-schema-82>
                bid_size_fp:
                  type: string
                  x-rust-type: i64
                  x-rust-serialize-with: ws::dto::serde_money::serialize_centicount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-83>
                ask_size_fp:
                  type: string
                  x-rust-type: i64
                  x-rust-serialize-with: ws::dto::serde_money::serialize_centicount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-84>
                last_trade_size_fp:
                  type: string
                  x-rust-type: common::types::Amount
                  x-rust-serialize-with: ws::dto::serde_money::serialize_amount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-85>
                volume:
                  type: string
                  description: One sided total trade volume in contracts.
                  x-rust-type: i64
                  x-rust-serialize-with: ws::dto::serde_money::serialize_centicount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-86>
                volume_notional_value_dollars:
                  type: string
                  description: Total notional value of one sided trade volume in dollars.
                  x-parser-schema-id: <anonymous-schema-87>
                volume_24h:
                  type: string
                  description: One sided trade volume in the last 24 hours in contracts.
                  x-rust-type: i64
                  x-rust-serialize-with: ws::dto::serde_money::serialize_centicount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-88>
                volume_24h_notional_value_dollars:
                  type: string
                  description: >-
                    Total notional value of one sided trade volume in the last
                    24 hours in dollars.
                  x-parser-schema-id: <anonymous-schema-89>
                open_interest:
                  type: string
                  description: One sided open interest in contracts.
                  x-rust-type: i64
                  x-rust-serialize-with: ws::dto::serde_money::serialize_centicount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-90>
                open_interest_notional_value_dollars:
                  type: string
                  description: Total notional value of one sided open interest in dollars.
                  x-parser-schema-id: <anonymous-schema-91>
                reference_price:
                  description: >-
                    Underlying reference price scaled to one contract, from the
                    market's underlying price source, when available. ts_ms is
                    the source timestamp.
                  allOf:
                    - &ref_0
                      type: object
                      required:
                        - price
                        - ts_ms
                      properties:
                        price:
                          type: string
                          description: >-
                            USD price as a fixed-point decimal string (4
                            decimals)
                          x-rust-type: common::types::Price
                          x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                          x-parser-schema-id: <anonymous-schema-93>
                        ts_ms:
                          type: integer
                          format: int64
                          description: Unix timestamp in milliseconds.
                          x-parser-schema-id: <anonymous-schema-94>
                      x-parser-schema-id: tickerPrice
                  x-parser-schema-id: <anonymous-schema-92>
                settlement_mark_price:
                  description: >
                    Running estimate of the settlement mark price, refreshed
                    every few seconds.

                    The mark applied at each 12:00 PM and 4:00 PM ET settlement
                    is computed separately at that time and can differ from this
                    estimate.

                    Clearing members can read the applied marks from [`GET
                    /margin/settlement_prices`](/api-reference/get-settlement-prices).
                  allOf:
                    - *ref_0
                  x-parser-schema-id: <anonymous-schema-95>
                liquidation_mark_price:
                  description: >-
                    Last published mark price used for margin and liquidation.
                    ts_ms is when it was published.
                  allOf:
                    - *ref_0
                  x-parser-schema-id: <anonymous-schema-96>
                funding_rate:
                  type: object
                  required:
                    - rate
                    - next_funding_time_ms
                    - ts_ms
                  properties:
                    rate:
                      type: number
                      format: double
                      description: Funding rate as a decimal value.
                      x-rust-type: f64
                      x-parser-schema-id: <anonymous-schema-97>
                    next_funding_time_ms:
                      type: integer
                      format: int64
                      description: >-
                        Unix timestamp in milliseconds for the next funding
                        time.
                      x-parser-schema-id: <anonymous-schema-98>
                    ts_ms:
                      type: integer
                      format: int64
                      description: Unix timestamp in milliseconds for the funding snapshot.
                      x-parser-schema-id: <anonymous-schema-99>
                  x-parser-schema-id: fundingRate
                ts_ms:
                  type: integer
                  format: int64
                  description: Unix timestamp in milliseconds.
                  x-parser-schema-id: <anonymous-schema-100>
                time:
                  type: string
                  description: Market summary time (RFC3339, microsecond precision).
                  format: date-time
                  x-parser-schema-id: <anonymous-schema-101>
              x-parser-schema-id: <anonymous-schema-79>
            sending_ts_ms:
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: marginTickerPayload
        title: Ticker Update
        description: Margin market ticker information
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: ticker
    bindings: []
    extensions:
      - id: x-parser-unique-object-id
        value: ticker
sendOperations: []
receiveOperations:
  - *ref_1
sendMessages: []
receiveMessages:
  - *ref_2
extensions:
  - id: x-parser-unique-object-id
    value: ticker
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