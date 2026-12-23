---
url: https://docs.kalshi.com/margin-ws/websockets/websocket-connection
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

# WebSocket Connection

> Main WebSocket connection endpoint.
Authentication is required during the WebSocket handshake: send the `KALSHI-ACCESS-KEY`,
`KALSHI-ACCESS-SIGNATURE`, and `KALSHI-ACCESS-TIMESTAMP` headers, signing the timestamp followed by
`GET` and the path `/trade-api/ws/v2/margin`. Clients requesting binary data
should verify the HTTP 101 response echoes `Sec-WebSocket-Protocol: kalshi.margin.sbe.v1`.

**One subscription per channel:** a connection holds at most one subscription to each channel. A `subscribe` naming a channel
you are already subscribed to does not create a second subscription or return `subscribed`. It is applied to the existing `sid`:
on channels with a market filter it adds the listed markets and returns `ok`, or returns an `error`. An empty filter means all
markets, so on a `trade`, `auction`, `fill`, `user_orders`, or `corporate_actions` subscription created without a market filter the listed markets
become its filter and it stops receiving the others. A `ticker` subscription created without a market filter cannot be narrowed
this way: the repeated `subscribe`, like `update_subscription`, returns error code 13, so `unsubscribe`, wait for `unsubscribed`, then `subscribe` again
naming the markets. `orderbook_delta` always has a market filter. To change other parameters, `unsubscribe`, wait for `unsubscribed`, then `subscribe` again.

**Singular and plural market parameters:** `market_ticker` names one market and `market_tickers` names several; send one of them, not both.
If a command gives both, the `subscribe` that creates a subscription uses `market_tickers` and ignores `market_ticker`, while a repeated
`subscribe` or an `update_subscription` uses `market_ticker` and ignores `market_tickers`. `user_orders` is the exception on those later
commands: it reads only `market_tickers`.

**Market IDs:** commands also accept `market_id` (one market UUID) and `market_ids` (several), with the same singular and plural rule.
A non-empty market ID that is not a valid UUID returns error code 11. Only `ticker` filters by them: the `subscribe` that creates a
subscription applies tickers and IDs together, and later commands that give a ticker ignore the IDs. On every other channel they select no market.




## AsyncAPI

````yaml perps_asyncapi.yaml root
id: root
title: WebSocket Connection
description: >
  Main WebSocket connection endpoint.

  Authentication is required during the WebSocket handshake: send the
  `KALSHI-ACCESS-KEY`,

  `KALSHI-ACCESS-SIGNATURE`, and `KALSHI-ACCESS-TIMESTAMP` headers, signing the
  timestamp followed by

  `GET` and the path `/trade-api/ws/v2/margin`. Clients requesting binary data

  should verify the HTTP 101 response echoes `Sec-WebSocket-Protocol:
  kalshi.margin.sbe.v1`.


  **One subscription per channel:** a connection holds at most one subscription
  to each channel. A `subscribe` naming a channel

  you are already subscribed to does not create a second subscription or return
  `subscribed`. It is applied to the existing `sid`:

  on channels with a market filter it adds the listed markets and returns `ok`,
  or returns an `error`. An empty filter means all

  markets, so on a `trade`, `auction`, `fill`, `user_orders`, or
  `corporate_actions` subscription created without a market filter the listed
  markets

  become its filter and it stops receiving the others. A `ticker` subscription
  created without a market filter cannot be narrowed

  this way: the repeated `subscribe`, like `update_subscription`, returns error
  code 13, so `unsubscribe`, wait for `unsubscribed`, then `subscribe` again

  naming the markets. `orderbook_delta` always has a market filter. To change
  other parameters, `unsubscribe`, wait for `unsubscribed`, then `subscribe`
  again.


  **Singular and plural market parameters:** `market_ticker` names one market
  and `market_tickers` names several; send one of them, not both.

  If a command gives both, the `subscribe` that creates a subscription uses
  `market_tickers` and ignores `market_ticker`, while a repeated

  `subscribe` or an `update_subscription` uses `market_ticker` and ignores
  `market_tickers`. `user_orders` is the exception on those later

  commands: it reads only `market_tickers`.


  **Market IDs:** commands also accept `market_id` (one market UUID) and
  `market_ids` (several), with the same singular and plural rule.

  A non-empty market ID that is not a valid UUID returns error code 11. Only
  `ticker` filters by them: the `subscribe` that creates a

  subscription applies tickers and IDs together, and later commands that give a
  ticker ignore the IDs. On every other channel they select no market.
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
address: /
parameters: []
bindings:
  - protocol: ws
    version: latest
    value:
      method: GET
    schemaProperties:
      - name: method
        type: string
        description: GET
        required: false
operations:
  - &ref_7
    id: sendSubscribe
    title: Subscribe to Channels
    type: receive
    messages:
      - &ref_18
        id: subscribeCommand
        contentType: application/json
        payload:
          - name: Subscribe Command
            description: Subscribe to one or more margin channels
            type: object
            properties:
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
              - name: cmd
                type: string
                description: subscribe
                required: true
              - name: params
                type: object
                required: true
                properties:
                  - name: channels
                    type: array
                    required: true
                    properties:
                      - name: item
                        type: string
                        enumValues:
                          - orderbook_delta
                          - ticker
                          - trade
                          - auction
                          - fill
                          - user_orders
                          - order_group_updates
                          - corporate_actions
                          - market_lifecycle_v2
                          - exchange_status
                        required: false
                  - name: market_ticker
                    type: string
                    required: false
                  - name: market_tickers
                    type: array
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market identifier
                        required: false
                  - name: send_initial_snapshot
                    type: boolean
                    description: >-
                      Sends an initial snapshot, when available, for each market
                      named in `market_ticker` or `market_tickers` on ticker
                      subscriptions. A ticker subscription that names no markets
                      gets none.
                    required: false
                  - name: skip_ticker_ack
                    type: boolean
                    description: >-
                      If true, `ok` responses on `orderbook_delta`, `ticker`,
                      `trade`, `fill`, and `user_orders` subscriptions omit the
                      `market_tickers` list.
                    required: false
                  - name: update_interval_ms
                    type: integer
                    description: >
                      Orderbook channel only. Opts in to conflated
                      `orderbook_delta` updates: one net delta per

                      changed price level in each 100 or 1000 millisecond
                      window. A window starts with its first

                      held change; processing and transport can delay delivery.
                      Your own orders within any subaccount restriction and
                      snapshots bypass the interval;

                      changes to other participants' orders, including liquidity
                      you consume, remain held.

                      Omit or set to 0 for real-time updates, the default. Use
                      JSON integer literals: other signed

                      64-bit integer literals return error code 29. Values that
                      fail integer decoding, including

                      floating-point notation and strings, return code 1 for the
                      whole command.

                      A repeated subscribe adds markets to the existing sid and
                      must specify the same interval

                      (omission means 0); a mismatch returns error code 11.
                      Change intervals by unsubscribing first.

                      Follow seq within this subscription. Recover gaps with
                      fresh snapshots for all subscribed markets

                      or unsubscribe then subscribe again. Independently
                      conflated streams cannot be combined.
                    enumValues:
                      - 0
                      - 100
                      - 1000
                    required: false
        headers: []
        jsonPayloadSchema:
          type: object
          required:
            - cmd
            - params
          properties:
            id: &ref_0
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
            cmd:
              type: string
              const: subscribe
              x-parser-schema-id: <anonymous-schema-1>
            params:
              type: object
              required:
                - channels
              properties:
                channels:
                  type: array
                  minItems: 1
                  items:
                    type: string
                    enum:
                      - orderbook_delta
                      - ticker
                      - trade
                      - auction
                      - fill
                      - user_orders
                      - order_group_updates
                      - corporate_actions
                      - market_lifecycle_v2
                      - exchange_status
                    x-parser-schema-id: <anonymous-schema-4>
                  x-parser-schema-id: <anonymous-schema-3>
                market_ticker:
                  type: string
                  x-parser-schema-id: <anonymous-schema-5>
                market_tickers:
                  type: array
                  items: &ref_3
                    type: string
                    description: Unique market identifier
                    x-parser-schema-id: marketTicker
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-6>
                send_initial_snapshot:
                  type: boolean
                  description: >-
                    Sends an initial snapshot, when available, for each market
                    named in `market_ticker` or `market_tickers` on ticker
                    subscriptions. A ticker subscription that names no markets
                    gets none.
                  default: false
                  x-parser-schema-id: <anonymous-schema-7>
                skip_ticker_ack:
                  type: boolean
                  description: >-
                    If true, `ok` responses on `orderbook_delta`, `ticker`,
                    `trade`, `fill`, and `user_orders` subscriptions omit the
                    `market_tickers` list.
                  default: false
                  x-parser-schema-id: <anonymous-schema-8>
                update_interval_ms:
                  type: integer
                  enum:
                    - 0
                    - 100
                    - 1000
                  default: 0
                  description: >
                    Orderbook channel only. Opts in to conflated
                    `orderbook_delta` updates: one net delta per

                    changed price level in each 100 or 1000 millisecond window.
                    A window starts with its first

                    held change; processing and transport can delay delivery.
                    Your own orders within any subaccount restriction and
                    snapshots bypass the interval;

                    changes to other participants' orders, including liquidity
                    you consume, remain held.

                    Omit or set to 0 for real-time updates, the default. Use
                    JSON integer literals: other signed

                    64-bit integer literals return error code 29. Values that
                    fail integer decoding, including

                    floating-point notation and strings, return code 1 for the
                    whole command.

                    A repeated subscribe adds markets to the existing sid and
                    must specify the same interval

                    (omission means 0); a mismatch returns error code 11. Change
                    intervals by unsubscribing first.

                    Follow seq within this subscription. Recover gaps with fresh
                    snapshots for all subscribed markets

                    or unsubscribe then subscribe again. Independently conflated
                    streams cannot be combined.
                  x-parser-schema-id: <anonymous-schema-9>
              x-parser-schema-id: <anonymous-schema-2>
          x-parser-schema-id: subscribeCommandPayload
        title: Subscribe Command
        description: Subscribe to one or more margin channels
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: subscribeCommand
    bindings: []
    extensions: &ref_1
      - id: x-parser-unique-object-id
        value: root
  - &ref_8
    id: sendUnsubscribe
    title: Unsubscribe from Channels
    type: receive
    messages:
      - &ref_19
        id: unsubscribeCommand
        contentType: application/json
        payload:
          - name: Unsubscribe Command
            description: Cancel one or more subscriptions
            type: object
            properties:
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
              - name: cmd
                type: string
                description: unsubscribe
                required: true
              - name: params
                type: object
                required: true
                properties:
                  - name: sids
                    type: array
                    description: List of subscription IDs to cancel
                    required: true
                    properties:
                      - name: item
                        type: integer
                        description: >-
                          Server-generated subscription identifier (sid) used to
                          identify the channel
                        required: false
        headers: []
        jsonPayloadSchema:
          type: object
          required:
            - cmd
            - params
          properties:
            id: *ref_0
            cmd:
              type: string
              const: unsubscribe
              x-parser-schema-id: <anonymous-schema-10>
            params:
              type: object
              required:
                - sids
              properties:
                sids:
                  type: array
                  description: List of subscription IDs to cancel
                  items: &ref_2
                    type: integer
                    description: >-
                      Server-generated subscription identifier (sid) used to
                      identify the channel
                    minimum: 1
                    x-parser-schema-id: subscriptionId
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-12>
              x-parser-schema-id: <anonymous-schema-11>
          x-parser-schema-id: unsubscribeCommandPayload
        title: Unsubscribe Command
        description: Cancel one or more subscriptions
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: unsubscribeCommand
    bindings: []
    extensions: *ref_1
  - &ref_9
    id: sendListSubscriptions
    title: List Subscriptions
    type: receive
    messages:
      - &ref_20
        id: listSubscriptionsCommand
        contentType: application/json
        payload:
          - name: List Subscriptions Command
            description: List all active subscriptions
            type: object
            properties:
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
              - name: cmd
                type: string
                description: list_subscriptions
                required: true
        headers: []
        jsonPayloadSchema:
          type: object
          required:
            - cmd
          properties:
            id: *ref_0
            cmd:
              type: string
              const: list_subscriptions
              x-parser-schema-id: <anonymous-schema-20>
          x-parser-schema-id: listSubscriptionsCommandPayload
        title: List Subscriptions Command
        description: List all active subscriptions
        example: |-
          {
            "id": 123,
            "cmd": "<string>"
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: listSubscriptionsCommand
    bindings: []
    extensions: *ref_1
  - &ref_10
    id: sendUpdateSubscription
    title: Update Subscription - Add Markets
    type: receive
    messages:
      - &ref_21
        id: updateSubscriptionCommand
        contentType: application/json
        payload:
          - name: Update Subscription - Add Markets
            description: Add markets to an existing subscription
            type: object
            properties:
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
              - name: cmd
                type: string
                description: update_subscription
                required: true
              - name: params
                type: object
                required: true
                properties:
                  - name: sid
                    type: integer
                    description: >-
                      Server-generated subscription identifier (sid) used to
                      identify the channel
                    required: false
                  - name: sids
                    type: array
                    required: false
                    properties:
                      - name: item
                        type: integer
                        description: >-
                          Server-generated subscription identifier (sid) used to
                          identify the channel
                        required: false
                  - name: market_ticker
                    type: string
                    required: false
                  - name: market_tickers
                    type: array
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market identifier
                        required: false
                  - name: send_initial_snapshot
                    type: boolean
                    description: >-
                      Sends an initial snapshot for newly added ticker
                      subscriptions.
                    required: false
                  - name: action
                    type: string
                    enumValues:
                      - add_markets
                      - delete_markets
                      - get_snapshot
                    required: true
        headers: []
        jsonPayloadSchema: &ref_4
          type: object
          required:
            - cmd
            - params
          properties:
            id: *ref_0
            cmd:
              type: string
              const: update_subscription
              x-parser-schema-id: <anonymous-schema-13>
            params:
              type: object
              required:
                - action
              properties:
                sid: *ref_2
                sids:
                  type: array
                  items: *ref_2
                  minItems: 1
                  maxItems: 1
                  x-parser-schema-id: <anonymous-schema-15>
                market_ticker:
                  type: string
                  x-parser-schema-id: <anonymous-schema-16>
                market_tickers:
                  type: array
                  items: *ref_3
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-17>
                send_initial_snapshot:
                  type: boolean
                  description: >-
                    Sends an initial snapshot for newly added ticker
                    subscriptions.
                  default: false
                  x-parser-schema-id: <anonymous-schema-18>
                action:
                  type: string
                  enum:
                    - add_markets
                    - delete_markets
                    - get_snapshot
                  x-parser-schema-id: <anonymous-schema-19>
              x-parser-schema-id: <anonymous-schema-14>
          x-parser-schema-id: updateSubscriptionCommandPayload
        title: Update Subscription - Add Markets
        description: Add markets to an existing subscription
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: updateSubscriptionCommand
    bindings: []
    extensions: *ref_1
  - &ref_11
    id: sendUpdateSubscriptionDelete
    title: Update Subscription - Delete Markets
    type: receive
    messages:
      - &ref_22
        id: updateSubscriptionDeleteCommand
        contentType: application/json
        payload:
          - name: Update Subscription - Delete Markets
            description: Remove markets from an existing subscription
            type: object
            properties:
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
              - name: cmd
                type: string
                description: update_subscription
                required: true
              - name: params
                type: object
                required: true
                properties:
                  - name: sid
                    type: integer
                    description: >-
                      Server-generated subscription identifier (sid) used to
                      identify the channel
                    required: false
                  - name: sids
                    type: array
                    required: false
                    properties:
                      - name: item
                        type: integer
                        description: >-
                          Server-generated subscription identifier (sid) used to
                          identify the channel
                        required: false
                  - name: market_ticker
                    type: string
                    required: false
                  - name: market_tickers
                    type: array
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market identifier
                        required: false
                  - name: send_initial_snapshot
                    type: boolean
                    description: >-
                      Sends an initial snapshot for newly added ticker
                      subscriptions.
                    required: false
                  - name: action
                    type: string
                    enumValues:
                      - add_markets
                      - delete_markets
                      - get_snapshot
                    required: true
        headers: []
        jsonPayloadSchema: *ref_4
        title: Update Subscription - Delete Markets
        description: Remove markets from an existing subscription
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: updateSubscriptionDeleteCommand
    bindings: []
    extensions: *ref_1
  - &ref_12
    id: sendUpdateSubscriptionSingleSid
    title: Update Subscription - Single SID
    type: receive
    messages:
      - &ref_23
        id: updateSubscriptionSingleSidCommand
        contentType: application/json
        payload:
          - name: Update Subscription - Single SID
            description: Update a subscription using `sid` rather than `sids`
            type: object
            properties:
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
              - name: cmd
                type: string
                description: update_subscription
                required: true
              - name: params
                type: object
                required: true
                properties:
                  - name: sid
                    type: integer
                    description: >-
                      Server-generated subscription identifier (sid) used to
                      identify the channel
                    required: false
                  - name: sids
                    type: array
                    required: false
                    properties:
                      - name: item
                        type: integer
                        description: >-
                          Server-generated subscription identifier (sid) used to
                          identify the channel
                        required: false
                  - name: market_ticker
                    type: string
                    required: false
                  - name: market_tickers
                    type: array
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market identifier
                        required: false
                  - name: send_initial_snapshot
                    type: boolean
                    description: >-
                      Sends an initial snapshot for newly added ticker
                      subscriptions.
                    required: false
                  - name: action
                    type: string
                    enumValues:
                      - add_markets
                      - delete_markets
                      - get_snapshot
                    required: true
        headers: []
        jsonPayloadSchema: *ref_4
        title: Update Subscription - Single SID
        description: Update a subscription using `sid` rather than `sids`
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: updateSubscriptionSingleSidCommand
    bindings: []
    extensions: *ref_1
  - &ref_13
    id: receiveSubscribed
    title: Subscription Confirmed
    type: send
    messages:
      - &ref_24
        id: subscribedResponse
        contentType: application/json
        payload:
          - name: Subscribed Response
            description: Confirmation that subscription was successful
            type: object
            properties:
              - name: type
                type: string
                description: subscribed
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
              - name: msg
                type: object
                required: true
                properties:
                  - name: channel
                    type: string
                    required: true
                  - name: sid
                    type: integer
                    description: >-
                      Server-generated subscription identifier (sid) used to
                      identify the channel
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
            - msg
          properties:
            type:
              type: string
              const: subscribed
              x-parser-schema-id: <anonymous-schema-21>
            id: *ref_0
            msg:
              type: object
              required:
                - channel
                - sid
              properties:
                channel:
                  type: string
                  x-parser-schema-id: <anonymous-schema-23>
                sid: *ref_2
              x-parser-schema-id: <anonymous-schema-22>
            sending_ts_ms: &ref_5
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: subscribedResponsePayload
        title: Subscribed Response
        description: Confirmation that subscription was successful
        example: |-
          {
            "type": "<string>",
            "id": 123,
            "msg": {
              "channel": "<string>",
              "sid": 123
            },
            "sending_ts_ms": 123
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: subscribedResponse
    bindings: []
    extensions: *ref_1
  - &ref_14
    id: receiveUnsubscribed
    title: Unsubscription Confirmed
    type: send
    messages:
      - &ref_25
        id: unsubscribedResponse
        contentType: application/json
        payload:
          - name: Unsubscribed Response
            description: Confirmation that unsubscription was successful
            type: object
            properties:
              - name: type
                type: string
                description: unsubscribed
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
            - sid
            - seq
            - type
          properties:
            type:
              type: string
              const: unsubscribed
              x-parser-schema-id: <anonymous-schema-24>
            id: *ref_0
            sid: *ref_2
            seq: &ref_6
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
            sending_ts_ms: *ref_5
          x-parser-schema-id: unsubscribedResponsePayload
        title: Unsubscribed Response
        description: Confirmation that unsubscription was successful
        example: |-
          {
            "type": "<string>",
            "id": 123,
            "sid": 123,
            "seq": 123,
            "sending_ts_ms": 123
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: unsubscribedResponse
    bindings: []
    extensions: *ref_1
  - &ref_15
    id: receiveOk
    title: Update Confirmed
    type: send
    messages:
      - &ref_26
        id: okResponse
        contentType: application/json
        payload:
          - name: OK Response
            description: Successful update operation response
            type: object
            properties:
              - name: type
                type: string
                description: ok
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
                required: false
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
                required: false
              - name: msg
                type: object
                required: false
                properties:
                  - name: market_tickers
                    type: array
                    description: Full list of market tickers after update
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market identifier
                        required: false
                  - name: market_ids
                    type: array
                    description: Full list of market IDs after update
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market UUID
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
          properties:
            type:
              type: string
              const: ok
              x-parser-schema-id: <anonymous-schema-25>
            id: *ref_0
            sid: *ref_2
            seq: *ref_6
            msg:
              type: object
              properties:
                market_tickers:
                  type: array
                  description: Full list of market tickers after update
                  items: *ref_3
                  x-parser-schema-id: <anonymous-schema-27>
                market_ids:
                  type: array
                  description: Full list of market IDs after update
                  items:
                    type: string
                    description: Unique market UUID
                    format: uuid
                    x-parser-schema-id: marketId
                  x-parser-schema-id: <anonymous-schema-28>
              x-parser-schema-id: <anonymous-schema-26>
            sending_ts_ms: *ref_5
          x-parser-schema-id: okResponsePayload
        title: OK Response
        description: Successful update operation response
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: okResponse
    bindings: []
    extensions: *ref_1
  - &ref_16
    id: receiveListSubscriptions
    title: List Subscriptions Response
    type: send
    messages:
      - &ref_27
        id: listSubscriptionsResponse
        contentType: application/json
        payload:
          - name: List Subscriptions Response
            description: Response containing all active subscriptions
            type: object
            properties:
              - name: type
                type: string
                description: ok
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
              - name: msg
                type: array
                description: List of active subscriptions
                required: true
                properties:
                  - name: channel
                    type: string
                    description: Name of the subscribed channel
                    required: true
                  - name: sid
                    type: integer
                    description: >-
                      Server-generated subscription identifier (sid) used to
                      identify the channel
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
            - msg
          properties:
            type:
              type: string
              const: ok
              x-parser-schema-id: <anonymous-schema-29>
            id: *ref_0
            msg:
              type: array
              description: List of active subscriptions
              items:
                type: object
                required:
                  - channel
                  - sid
                properties:
                  channel:
                    type: string
                    description: Name of the subscribed channel
                    x-parser-schema-id: <anonymous-schema-32>
                  sid: *ref_2
                x-parser-schema-id: <anonymous-schema-31>
              x-parser-schema-id: <anonymous-schema-30>
            sending_ts_ms: *ref_5
          x-parser-schema-id: listSubscriptionsResponsePayload
        title: List Subscriptions Response
        description: Response containing all active subscriptions
        example: |-
          {
            "type": "<string>",
            "id": 123,
            "msg": {
              "channel": "<string>",
              "sid": 123
            },
            "sending_ts_ms": 123
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: listSubscriptionsResponse
    bindings: []
    extensions: *ref_1
  - &ref_17
    id: receiveError
    title: Error Response
    type: send
    messages:
      - &ref_28
        id: errorResponse
        contentType: application/json
        payload:
          - name: Error Response
            description: Error response for failed operations
            type: object
            properties:
              - name: type
                type: string
                description: error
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
                required: false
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
                required: false
              - name: msg
                type: object
                required: true
                properties:
                  - name: code
                    type: integer
                    description: >
                      Error codes the Margin WebSocket endpoint can emit.

                      Numbering is shared with the Predictions WebSocket API, so
                      the list is

                      not contiguous. Codes 23, 24, and 28 are used only on
                      channels

                      outside the public Margin surface. Codes 6, 16, and 17 are

                      retired; the service no longer emits them and their
                      numbers

                      stay reserved.
                    enumValues:
                      - 1
                      - 2
                      - 3
                      - 4
                      - 5
                      - 7
                      - 8
                      - 9
                      - 10
                      - 11
                      - 12
                      - 13
                      - 14
                      - 15
                      - 18
                      - 23
                      - 24
                      - 25
                      - 26
                      - 27
                      - 28
                      - 29
                    required: true
                  - name: msg
                    type: string
                    required: true
                  - name: market_ticker
                    type: string
                    description: Optional market ticker associated with the error
                    required: false
                  - name: market_tickers
                    type: array
                    description: Optional market tickers associated with the error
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
            - msg
          properties:
            type:
              type: string
              const: error
              x-parser-schema-id: <anonymous-schema-33>
            id: *ref_0
            sid: *ref_2
            seq: *ref_6
            msg:
              type: object
              required:
                - code
                - msg
              properties:
                code:
                  type: integer
                  description: >
                    Error codes the Margin WebSocket endpoint can emit.

                    Numbering is shared with the Predictions WebSocket API, so
                    the list is

                    not contiguous. Codes 23, 24, and 28 are used only on
                    channels

                    outside the public Margin surface. Codes 6, 16, and 17 are

                    retired; the service no longer emits them and their numbers

                    stay reserved.
                  enum:
                    - 1
                    - 2
                    - 3
                    - 4
                    - 5
                    - 7
                    - 8
                    - 9
                    - 10
                    - 11
                    - 12
                    - 13
                    - 14
                    - 15
                    - 18
                    - 23
                    - 24
                    - 25
                    - 26
                    - 27
                    - 28
                    - 29
                  x-parser-schema-id: <anonymous-schema-35>
                msg:
                  type: string
                  x-parser-schema-id: <anonymous-schema-36>
                market_ticker:
                  type: string
                  description: Optional market ticker associated with the error
                  x-parser-schema-id: <anonymous-schema-37>
                market_tickers:
                  type: array
                  description: Optional market tickers associated with the error
                  items:
                    type: string
                    x-parser-schema-id: <anonymous-schema-39>
                  x-parser-schema-id: <anonymous-schema-38>
              x-parser-schema-id: <anonymous-schema-34>
            sending_ts_ms: *ref_5
          x-parser-schema-id: errorResponsePayload
        title: Error Response
        description: Error response for failed operations
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: errorResponse
    bindings: []
    extensions: *ref_1
sendOperations:
  - *ref_7
  - *ref_8
  - *ref_9
  - *ref_10
  - *ref_11
  - *ref_12
receiveOperations:
  - *ref_13
  - *ref_14
  - *ref_15
  - *ref_16
  - *ref_17
sendMessages:
  - *ref_18
  - *ref_19
  - *ref_20
  - *ref_21
  - *ref_22
  - *ref_23
receiveMessages:
  - *ref_24
  - *ref_25
  - *ref_26
  - *ref_27
  - *ref_28
extensions:
  - id: x-parser-unique-object-id
    value: root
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