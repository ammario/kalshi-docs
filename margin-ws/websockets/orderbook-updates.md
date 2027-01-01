---
url: https://docs.kalshi.com/margin-ws/websockets/orderbook-updates
lastmod: 2026-12-31T15:17:44.076Z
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

# Orderbook Updates

> Real-time margin orderbook price-level changes.

Requirements:
- authenticated connection
- market specification required via `market_ticker` or `market_tickers`; a first `subscribe` that names no market returns error code 2. On an existing subscription, a repeated `subscribe` with the existing `update_interval_ms`, or an `update_subscription`, that names no market returns error code 14. These channel rules apply to commands that pass command validation; a command that fails validation returns that validation error instead (see the error code table)
- sends `orderbook_snapshot` first, then incremental `orderbook_delta` updates. A snapshot omits `bid` or `ask` when that side of the book is empty
- `delta` is the signed change in resting contracts at `price` on `side`. `client_order_id`, `subaccount`, `subaccount_type`, and `last_update_reason` are present only on deltas caused by your own orders
- supports `update_subscription` with `add_markets` and `delete_markets`
- supports `get_snapshot` on `update_subscription` to request a fresh snapshot without changing the subscribed markets. Apply every returned snapshot as a replacement for that market's local book
- each connection has one `orderbook_delta` subscription. A repeated `subscribe` adds new markets to its existing `sid` and sends no snapshot for markets already subscribed
- a repeated `subscribe` must use the existing `update_interval_ms` (omitting it means `0`); a different valid interval returns error code 11 without adding markets. Use `update_subscription` with `add_markets` to add markets without respecifying the interval. To change it, `unsubscribe`, wait for `unsubscribed`, then `subscribe` again
- optional conflated updates: set `update_interval_ms` to `100` or `1000` on the initial `subscribe` to receive one net
  `orderbook_delta` per changed price level per window. A window starts with its first held change; processing and transport can delay delivery. Updates to your own orders
  within any subaccount restriction and snapshots bypass the interval. A snapshot replaces any unsent held changes for its market, and `seq` stays contiguous.
  Omit it or set it to `0` for real-time updates, the default
- levels whose held changes cancel out are skipped. `ts` and `ts_ms` give the time of the latest change included in each delta.
  These timestamps can decrease between deltas. Follow the subscription's `seq` for delivery order
- changes to other participants' orders, including liquidity your trades consume, remain held. Between flushes,
  public levels can lag your own orders and the book can appear locked or crossed. A flush has separate delta messages and no end-of-flush message
- apply every delta in `seq` order within its subscription. Recover a gap with `get_snapshot` for all subscribed markets,
  or `unsubscribe`, wait for `unsubscribed`, then `subscribe` again. Replace each book with its new snapshot before applying later deltas;
  a repeated `subscribe` alone does not resynchronize existing markets
- conflation windows are independent across subscriptions. When switching connections, rebuild from that
  connection's snapshot and follow its own `seq`; do not combine deltas from different connections




## AsyncAPI

````yaml perps_asyncapi.yaml orderbook_delta
id: orderbook_delta
title: Orderbook Updates
description: >
  Real-time margin orderbook price-level changes.


  Requirements:

  - authenticated connection

  - market specification required via `market_ticker` or `market_tickers`; a
  first `subscribe` that names no market returns error code 2. On an existing
  subscription, a repeated `subscribe` with the existing `update_interval_ms`,
  or an `update_subscription`, that names no market returns error code 14. These
  channel rules apply to commands that pass command validation; a command that
  fails validation returns that validation error instead (see the error code
  table)

  - sends `orderbook_snapshot` first, then incremental `orderbook_delta`
  updates. A snapshot omits `bid` or `ask` when that side of the book is empty

  - `delta` is the signed change in resting contracts at `price` on `side`.
  `client_order_id`, `subaccount`, `subaccount_type`, and `last_update_reason`
  are present only on deltas caused by your own orders

  - supports `update_subscription` with `add_markets` and `delete_markets`

  - supports `get_snapshot` on `update_subscription` to request a fresh snapshot
  without changing the subscribed markets. Apply every returned snapshot as a
  replacement for that market's local book

  - each connection has one `orderbook_delta` subscription. A repeated
  `subscribe` adds new markets to its existing `sid` and sends no snapshot for
  markets already subscribed

  - a repeated `subscribe` must use the existing `update_interval_ms` (omitting
  it means `0`); a different valid interval returns error code 11 without adding
  markets. Use `update_subscription` with `add_markets` to add markets without
  respecifying the interval. To change it, `unsubscribe`, wait for
  `unsubscribed`, then `subscribe` again

  - optional conflated updates: set `update_interval_ms` to `100` or `1000` on
  the initial `subscribe` to receive one net
    `orderbook_delta` per changed price level per window. A window starts with its first held change; processing and transport can delay delivery. Updates to your own orders
    within any subaccount restriction and snapshots bypass the interval. A snapshot replaces any unsent held changes for its market, and `seq` stays contiguous.
    Omit it or set it to `0` for real-time updates, the default
  - levels whose held changes cancel out are skipped. `ts` and `ts_ms` give the
  time of the latest change included in each delta.
    These timestamps can decrease between deltas. Follow the subscription's `seq` for delivery order
  - changes to other participants' orders, including liquidity your trades
  consume, remain held. Between flushes,
    public levels can lag your own orders and the book can appear locked or crossed. A flush has separate delta messages and no end-of-flush message
  - apply every delta in `seq` order within its subscription. Recover a gap with
  `get_snapshot` for all subscribed markets,
    or `unsubscribe`, wait for `unsubscribed`, then `subscribe` again. Replace each book with its new snapshot before applying later deltas;
    a repeated `subscribe` alone does not resynchronize existing markets
  - conflation windows are independent across subscriptions. When switching
  connections, rebuild from that
    connection's snapshot and follow its own `seq`; do not combine deltas from different connections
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
address: orderbook_delta
parameters: []
bindings: []
operations:
  - &ref_6
    id: receiveOrderbookSnapshot
    title: Orderbook Snapshot
    type: send
    messages:
      - &ref_8
        id: orderbookSnapshot
        contentType: application/json
        payload:
          - name: Orderbook Snapshot
            description: Complete view of the margin order book's aggregated price levels
            type: object
            properties:
              - name: type
                type: string
                description: orderbook_snapshot
                required: true
              - name: id
                type: integer
                description: >
                  Unique ID of the command request. Generated by the client and
                  should be unique within a WS session.

                  The simplest way to use it would be to start from 1 and then
                  increment the value for every new command sent to the server.

                  If the id is set to 0, the server treats it the same way as if
                  there was no id.
                required: false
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
                  - name: bid
                    type: array
                    required: false
                    properties:
                      - name: item
                        type: array
                        description: '[price_in_dollars, contract_count_fp]'
                        required: false
                        properties:
                          - name: item
                            type: string
                            required: false
                  - name: ask
                    type: array
                    required: false
                    properties:
                      - name: item
                        type: array
                        description: '[price_in_dollars, contract_count_fp]'
                        required: false
                        properties:
                          - name: item
                            type: string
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
            - seq
            - msg
          properties:
            type:
              type: string
              const: orderbook_snapshot
              x-parser-schema-id: <anonymous-schema-44>
            id:
              type: integer
              description: >
                Unique ID of the command request. Generated by the client and
                should be unique within a WS session.

                The simplest way to use it would be to start from 1 and then
                increment the value for every new command sent to the server.

                If the id is set to 0, the server treats it the same way as if
                there was no id.
              minimum: 0
              x-parser-schema-id: commandId
            sid: &ref_1
              type: integer
              description: >-
                Server-generated subscription identifier (sid) used to identify
                the channel
              minimum: 1
              x-parser-schema-id: subscriptionId
            seq: &ref_2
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
              properties:
                market_ticker: &ref_3
                  type: string
                  description: Unique market identifier
                  x-parser-schema-id: marketTicker
                bid:
                  type: array
                  items: &ref_0
                    type: array
                    items:
                      type: string
                      x-parser-schema-id: <anonymous-schema-47>
                    minItems: 2
                    maxItems: 2
                    description: '[price_in_dollars, contract_count_fp]'
                    x-parser-schema-id: priceLevelDollarsCountFp
                  x-parser-schema-id: <anonymous-schema-46>
                ask:
                  type: array
                  items: *ref_0
                  x-parser-schema-id: <anonymous-schema-48>
              x-parser-schema-id: <anonymous-schema-45>
            sending_ts_ms: &ref_4
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: marginOrderbookSnapshotPayload
        title: Orderbook Snapshot
        description: Complete view of the margin order book's aggregated price levels
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: orderbookSnapshot
    bindings: []
    extensions: &ref_5
      - id: x-parser-unique-object-id
        value: orderbook_delta
  - &ref_7
    id: receiveOrderbookDelta
    title: Orderbook Delta
    type: send
    messages:
      - &ref_9
        id: orderbookDelta
        contentType: application/json
        payload:
          - name: Orderbook Delta
            description: Update to be applied to the current margin order book view
            type: object
            properties:
              - name: type
                type: string
                description: orderbook_delta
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
                    required: true
                  - name: delta
                    type: string
                    required: true
                  - name: side
                    type: string
                    enumValues:
                      - bid
                      - ask
                    required: true
                  - name: last_update_reason
                    type: string
                    description: >-
                      Margin order update reason. The value ReduceOnlyCancel
                      means reduce_only capped the order at placement, and
                      SettlementBoundsCancel means the overnight settlement band
                      canceled a resting order priced outside it. The field is
                      omitted when no reason applies.
                    enumValues:
                      - Decrease
                      - Amend
                      - MarginCancel
                      - SelfTradeCancel
                      - ExpiryCancel
                      - CloseCancel
                      - HaltCancel
                      - Trade
                      - PostOnlyCrossCancel
                      - ReduceOnlyCancel
                      - SettlementBoundsCancel
                    required: false
                  - name: client_order_id
                    type: string
                    required: false
                  - name: ts
                    type: string
                    description: Order book update time (RFC3339, microsecond precision).
                    required: false
                  - name: ts_ms
                    type: integer
                    description: >
                      Unix timestamp in milliseconds.

                      In conflated mode, this is the timestamp of the latest
                      change included at this price level.

                      It can decrease between deltas; follow the subscription's
                      seq for delivery order.
                    required: false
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
              const: orderbook_delta
              x-parser-schema-id: <anonymous-schema-49>
            sid: *ref_1
            seq: *ref_2
            msg:
              type: object
              required:
                - market_ticker
                - price
                - delta
                - side
              properties:
                market_ticker: *ref_3
                price:
                  type: string
                  x-rust-type: common::types::Price
                  x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                  x-parser-schema-id: <anonymous-schema-51>
                delta:
                  type: string
                  x-rust-type: i64
                  x-rust-serialize-with: ws::dto::serde_money::serialize_centicount_fixed_point_count
                  x-parser-schema-id: <anonymous-schema-52>
                side:
                  type: string
                  enum:
                    - bid
                    - ask
                  x-parser-schema-id: bookSide
                last_update_reason:
                  type: string
                  enum:
                    - Decrease
                    - Amend
                    - MarginCancel
                    - SelfTradeCancel
                    - ExpiryCancel
                    - CloseCancel
                    - HaltCancel
                    - Trade
                    - PostOnlyCrossCancel
                    - ReduceOnlyCancel
                    - SettlementBoundsCancel
                  description: >-
                    Margin order update reason. The value ReduceOnlyCancel means
                    reduce_only capped the order at placement, and
                    SettlementBoundsCancel means the overnight settlement band
                    canceled a resting order priced outside it. The field is
                    omitted when no reason applies.
                  x-parser-schema-id: lastUpdateReason
                client_order_id:
                  type: string
                  x-parser-schema-id: <anonymous-schema-53>
                ts:
                  type: string
                  x-rust-type: common::types::Timestamp
                  x-rust-serialize-with: crate::wire::serialize_optional_order_time
                  description: Order book update time (RFC3339, microsecond precision).
                  format: date-time
                  x-parser-schema-id: <anonymous-schema-54>
                ts_ms:
                  type: integer
                  format: int64
                  description: >
                    Unix timestamp in milliseconds.

                    In conflated mode, this is the timestamp of the latest
                    change included at this price level.

                    It can decrease between deltas; follow the subscription's
                    seq for delivery order.
                  x-parser-schema-id: <anonymous-schema-55>
                subaccount:
                  type: integer
                  x-parser-schema-id: <anonymous-schema-56>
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
              x-parser-schema-id: <anonymous-schema-50>
            sending_ts_ms: *ref_4
          x-parser-schema-id: marginOrderbookDeltaPayload
        title: Orderbook Delta
        description: Update to be applied to the current margin order book view
        example: |-
          {
            "type": "<string>",
            "sid": 123,
            "seq": 123,
            "msg": {
              "market_ticker": "<string>",
              "price": "<string>",
              "delta": "<string>",
              "side": "<string>",
              "last_update_reason": "<string>",
              "client_order_id": "<string>",
              "ts": "<string>",
              "ts_ms": 123,
              "subaccount": 123,
              "subaccount_type": "<string>"
            },
            "sending_ts_ms": 123
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: orderbookDelta
    bindings: []
    extensions: *ref_5
sendOperations: []
receiveOperations:
  - *ref_6
  - *ref_7
sendMessages: []
receiveMessages:
  - *ref_8
  - *ref_9
extensions:
  - id: x-parser-unique-object-id
    value: orderbook_delta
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