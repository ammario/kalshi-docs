---
url: https://docs.kalshi.com/websockets/websocket-connection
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

# WebSocket Connection

> Main WebSocket connection endpoint. All communication happens through this single connection.
Authentication is required to establish the connection; include API key headers during the WebSocket handshake.
Some channels carry only public market data, but the connection itself still requires authentication.
Use the subscribe command to subscribe to specific data channels. For more information, see the [Getting Started](https://docs.kalshi.com/getting_started/quick_start_websockets) guide.

**Handshake errors:** a rejected handshake returns an HTTP error instead of upgrading. `429 Too Many Requests` with code
`too_many_requests` has two causes: you have reached your tier's [concurrent connection limit](https://docs.kalshi.com/getting_started/rate_limits#websocket-connection-limits),
or you are opening connections too quickly. The HTTP status and error code are the same for both, so reconnect with
exponential backoff rather than in a tight loop, and close connections you no longer use.

**One subscription per channel:** a connection holds at most one subscription to each channel. A `subscribe` naming a channel
you are already subscribed to does not create a second subscription or return `subscribed`. It is applied to the existing `sid`:
on channels with a market filter it adds the listed markets and returns `ok`, or returns an `error`. An empty filter means all
markets, so on a `trade`, `fill`, `market_positions`, or `user_orders` subscription created without a market filter the listed markets
become its filter and it stops receiving the others. A `ticker` subscription created without a market filter cannot be narrowed
this way: the repeated `subscribe`, like `update_subscription`, returns error code 13, so `unsubscribe`, wait for `unsubscribed`, then `subscribe` again
naming the markets. `orderbook_delta` always has a market filter. To change other parameters, `unsubscribe`, wait for `unsubscribed`, then `subscribe` again.

**Singular and plural market parameters:** `market_ticker` names one market and `market_tickers` names several; send one of them, not both.
If a command gives both, the `subscribe` that creates a subscription uses `market_tickers` and ignores `market_ticker`, while a repeated
`subscribe` or an `update_subscription` uses `market_ticker` and ignores `market_tickers`. `user_orders` is the exception on those later
commands: it reads only `market_tickers`. `market_id` and `market_ids` follow the same rule. On `ticker`, the `subscribe` that creates a
subscription applies tickers and IDs together; later commands that give a ticker ignore `market_id`/`market_ids`.




## AsyncAPI

````yaml asyncapi.yaml root
id: root
title: WebSocket Connection
description: >
  Main WebSocket connection endpoint. All communication happens through this
  single connection.

  Authentication is required to establish the connection; include API key
  headers during the WebSocket handshake.

  Some channels carry only public market data, but the connection itself still
  requires authentication.

  Use the subscribe command to subscribe to specific data channels. For more
  information, see the [Getting
  Started](https://docs.kalshi.com/getting_started/quick_start_websockets)
  guide.


  **Handshake errors:** a rejected handshake returns an HTTP error instead of
  upgrading. `429 Too Many Requests` with code

  `too_many_requests` has two causes: you have reached your tier's [concurrent
  connection
  limit](https://docs.kalshi.com/getting_started/rate_limits#websocket-connection-limits),

  or you are opening connections too quickly. The HTTP status and error code are
  the same for both, so reconnect with

  exponential backoff rather than in a tight loop, and close connections you no
  longer use.


  **One subscription per channel:** a connection holds at most one subscription
  to each channel. A `subscribe` naming a channel

  you are already subscribed to does not create a second subscription or return
  `subscribed`. It is applied to the existing `sid`:

  on channels with a market filter it adds the listed markets and returns `ok`,
  or returns an `error`. An empty filter means all

  markets, so on a `trade`, `fill`, `market_positions`, or `user_orders`
  subscription created without a market filter the listed markets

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

  commands: it reads only `market_tickers`. `market_id` and `market_ids` follow
  the same rule. On `ticker`, the `subscribe` that creates a

  subscription applies tickers and IDs together; later commands that give a
  ticker ignore `market_id`/`market_ids`.
servers:
  - id: production
    protocol: wss
    host: external-api-ws.kalshi.com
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
  - &ref_9
    id: sendEbattleUpdateSubscription
    title: Update eBattle Match Subscription
    type: receive
    messages:
      - &ref_23
        id: ebattleUpdateSubscriptionCommand
        contentType: application/json
        payload:
          - name: ebattleUpdateSubscriptionCommand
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
                    required: true
                  - name: action
                    type: string
                    enumValues:
                      - subscribe_matches
                      - unsubscribe_matches
                      - matchlist
                    required: true
                  - name: match_ids
                    type: array
                    description: >-
                      Required for subscribe_matches and unsubscribe_matches.
                      Use ["all"] to select all matches.
                    required: false
                    properties:
                      - name: item
                        type: string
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
              const: update_subscription
              x-parser-schema-id: <anonymous-schema-32>
            params:
              type: object
              required:
                - sid
                - action
              properties:
                sid: &ref_3
                  type: integer
                  description: >-
                    Server-generated subscription identifier (sid) used to
                    identify the channel
                  minimum: 1
                  x-parser-schema-id: subscriptionId
                action:
                  type: string
                  enum:
                    - subscribe_matches
                    - unsubscribe_matches
                    - matchlist
                  x-parser-schema-id: <anonymous-schema-34>
                match_ids:
                  type: array
                  description: >-
                    Required for subscribe_matches and unsubscribe_matches. Use
                    ["all"] to select all matches.
                  items:
                    type: string
                    x-parser-schema-id: <anonymous-schema-36>
                  x-parser-schema-id: <anonymous-schema-35>
              x-parser-schema-id: <anonymous-schema-33>
          x-parser-schema-id: ebattleUpdateSubscriptionCommandPayload
        title: Ebattle update subscription command
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: ebattleUpdateSubscriptionCommand
    bindings: []
    extensions: &ref_2
      - id: x-parser-unique-object-id
        value: root
  - &ref_10
    id: sendSubscribe
    title: Subscribe to Channels
    description: Subscribe to one or more market data channels
    type: receive
    messages:
      - &ref_24
        id: subscribeCommand
        contentType: application/json
        payload:
          - name: Subscribe Command
            description: Subscribe to one or more channels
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
                    description: List of channels to subscribe to
                    required: true
                    properties:
                      - name: item
                        type: string
                        enumValues:
                          - orderbook_delta
                          - ticker
                          - trade
                          - fill
                          - market_positions
                          - market_lifecycle_v2
                          - multivariate_market_lifecycle
                          - cover_market_lifecycle
                          - communications
                          - order_group_updates
                          - user_orders
                          - cfbenchmarks_value
                          - cfbenchmarks_value_5hz
                          - pyth_value
                          - ebattle_scores
                        required: false
                  - name: market_ticker
                    type: string
                    description: >-
                      Subscribe to a single market. Type: string. Example:
                      "KXBTCD-25AUG0517-T114999.99" (mutually exclusive with
                      market_tickers)
                    required: false
                  - name: market_tickers
                    type: array
                    description: >-
                      Subscribe to multiple markets. Type: array of strings.
                      Example: ["KXBTCD-25AUG0517-T114999.99",
                      "KXETHD-25AUG0517-T3749.99"] (mutually exclusive with
                      market_ticker)
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market identifier
                        examples: &ref_1
                          - FED-23DEC-T3.00
                          - HIGHNY-22DEC23-B53.5
                        required: false
                  - name: market_id
                    type: string
                    description: >-
                      Subscribe to a single market by UUID (ticker only;
                      mutually exclusive with market_ids and market_ticker(s))
                    required: false
                  - name: market_ids
                    type: array
                    description: >-
                      Subscribe to multiple markets by UUID (ticker only;
                      mutually exclusive with market_id and market_ticker(s))
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market UUID
                        required: false
                  - name: send_initial_snapshot
                    type: boolean
                    description: >-
                      If true, receive an initial snapshot for requested market
                      tickers on the ticker channel
                    required: false
                  - name: skip_ticker_ack
                    type: boolean
                    description: >-
                      If true, OK responses omit the market_tickers/market_ids
                      lists for this subscription
                    required: false
                  - name: use_yes_price
                    type: boolean
                    description: >
                      Orderbook channel only. When true, no-side
                      `orderbook_delta` and `orderbook_snapshot` updates

                      are reported in yes-leg pricing instead of no-leg pricing
                      — so a single `price_dollars` scale

                      applies to both sides. Default false (no-side reported in
                      no-leg pricing, the existing

                      long-standing behavior). See [Order
                      direction](/getting_started/order_direction).


                      **Migration plan.** The default will be flipped to `true`
                      in a future release, and the flag

                      will then be removed entirely in a subsequent release — at
                      which point unified yes-leg

                      pricing becomes the only supported behavior and
                      `use_yes_price: false` will no longer toggle

                      the legacy no-leg pricing. Integrations relying on the
                      legacy behavior should migrate before

                      the default flip; concrete dates will be announced before
                      each step.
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

                      Follow seq within this subscription; conflated clocks can
                      decrease and cannot match or

                      deduplicate updates across connections. Recover gaps with
                      fresh snapshots for all subscribed

                      markets or unsubscribe then subscribe again; a repeated
                      subscribe alone does not resynchronize.
                    enumValues:
                      - 0
                      - 100
                      - 1000
                    required: false
                  - name: user_filter
                    type: string
                    description: >-
                      Communications channel only. Set to "self" to receive RFQ
                      and RFQ batch created/deleted events only for those you
                      created. Omitted or empty receives them from all users.
                      Quote and batch quote notifications are unchanged.
                    enumValues:
                      - ''
                      - self
                    required: false
                  - name: shard_factor
                    type: integer
                    description: >-
                      Number of shards for communications channel fanout
                      (optional)
                    required: false
                  - name: shard_key
                    type: integer
                    description: >-
                      Shard key for communications channel fanout (requires
                      shard_factor)
                    required: false
                  - name: index_ids
                    type: array
                    description: >-
                      cfbenchmarks_value and cfbenchmarks_value_5hz channels
                      only. CF Benchmarks index IDs to seed on the initial
                      subscribe (omit to subscribe with no indices and add them
                      later via update_subscription; use ["all"] to track every
                      index available on the channel).
                    required: false
                    properties:
                      - name: item
                        type: string
                        required: false
                  - name: underlying_tickers
                    type: array
                    description: >-
                      pyth_value channel only. Underlying tickers to seed on the
                      initial subscribe (omit to subscribe with no underlyings
                      and add them later; use ["all"] to track every available
                      underlying).
                    required: false
                    properties:
                      - name: item
                        type: string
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
              const: subscribe
              x-parser-schema-id: <anonymous-schema-1>
            params:
              type: object
              required:
                - channels
              properties:
                channels:
                  type: array
                  description: List of channels to subscribe to
                  items:
                    type: string
                    enum:
                      - orderbook_delta
                      - ticker
                      - trade
                      - fill
                      - market_positions
                      - market_lifecycle_v2
                      - multivariate_market_lifecycle
                      - cover_market_lifecycle
                      - communications
                      - order_group_updates
                      - user_orders
                      - cfbenchmarks_value
                      - cfbenchmarks_value_5hz
                      - pyth_value
                      - ebattle_scores
                    x-parser-schema-id: <anonymous-schema-4>
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-3>
                market_ticker:
                  description: >-
                    Subscribe to a single market. Type: string. Example:
                    "KXBTCD-25AUG0517-T114999.99" (mutually exclusive with
                    market_tickers)
                  type: string
                  x-parser-schema-id: <anonymous-schema-5>
                market_tickers:
                  type: array
                  description: >-
                    Subscribe to multiple markets. Type: array of strings.
                    Example: ["KXBTCD-25AUG0517-T114999.99",
                    "KXETHD-25AUG0517-T3749.99"] (mutually exclusive with
                    market_ticker)
                  items: &ref_4
                    type: string
                    description: Unique market identifier
                    examples: *ref_1
                    x-parser-schema-id: marketTicker
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-6>
                market_id:
                  type: string
                  format: uuid
                  description: >-
                    Subscribe to a single market by UUID (ticker only; mutually
                    exclusive with market_ids and market_ticker(s))
                  x-parser-schema-id: <anonymous-schema-7>
                market_ids:
                  type: array
                  description: >-
                    Subscribe to multiple markets by UUID (ticker only; mutually
                    exclusive with market_id and market_ticker(s))
                  items: &ref_5
                    type: string
                    description: Unique market UUID
                    format: uuid
                    x-parser-schema-id: marketId
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-8>
                send_initial_snapshot:
                  type: boolean
                  description: >-
                    If true, receive an initial snapshot for requested market
                    tickers on the ticker channel
                  default: false
                  x-parser-schema-id: <anonymous-schema-9>
                skip_ticker_ack:
                  type: boolean
                  description: >-
                    If true, OK responses omit the market_tickers/market_ids
                    lists for this subscription
                  default: false
                  x-parser-schema-id: <anonymous-schema-10>
                use_yes_price:
                  type: boolean
                  description: >
                    Orderbook channel only. When true, no-side `orderbook_delta`
                    and `orderbook_snapshot` updates

                    are reported in yes-leg pricing instead of no-leg pricing —
                    so a single `price_dollars` scale

                    applies to both sides. Default false (no-side reported in
                    no-leg pricing, the existing

                    long-standing behavior). See [Order
                    direction](/getting_started/order_direction).


                    **Migration plan.** The default will be flipped to `true` in
                    a future release, and the flag

                    will then be removed entirely in a subsequent release — at
                    which point unified yes-leg

                    pricing becomes the only supported behavior and
                    `use_yes_price: false` will no longer toggle

                    the legacy no-leg pricing. Integrations relying on the
                    legacy behavior should migrate before

                    the default flip; concrete dates will be announced before
                    each step.
                  default: false
                  x-parser-schema-id: <anonymous-schema-11>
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

                    Follow seq within this subscription; conflated clocks can
                    decrease and cannot match or

                    deduplicate updates across connections. Recover gaps with
                    fresh snapshots for all subscribed

                    markets or unsubscribe then subscribe again; a repeated
                    subscribe alone does not resynchronize.
                  x-parser-schema-id: <anonymous-schema-12>
                user_filter:
                  type: string
                  enum:
                    - ''
                    - self
                  default: ''
                  description: >-
                    Communications channel only. Set to "self" to receive RFQ
                    and RFQ batch created/deleted events only for those you
                    created. Omitted or empty receives them from all users.
                    Quote and batch quote notifications are unchanged.
                  x-parser-schema-id: <anonymous-schema-13>
                shard_factor:
                  type: integer
                  description: >-
                    Number of shards for communications channel fanout
                    (optional)
                  minimum: 1
                  x-parser-schema-id: <anonymous-schema-14>
                shard_key:
                  type: integer
                  description: >-
                    Shard key for communications channel fanout (requires
                    shard_factor)
                  minimum: 0
                  x-parser-schema-id: <anonymous-schema-15>
                index_ids:
                  type: array
                  description: >-
                    cfbenchmarks_value and cfbenchmarks_value_5hz channels only.
                    CF Benchmarks index IDs to seed on the initial subscribe
                    (omit to subscribe with no indices and add them later via
                    update_subscription; use ["all"] to track every index
                    available on the channel).
                  items:
                    type: string
                    x-parser-schema-id: <anonymous-schema-17>
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-16>
                underlying_tickers:
                  type: array
                  description: >-
                    pyth_value channel only. Underlying tickers to seed on the
                    initial subscribe (omit to subscribe with no underlyings and
                    add them later; use ["all"] to track every available
                    underlying).
                  items:
                    type: string
                    x-parser-schema-id: <anonymous-schema-19>
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-18>
              x-parser-schema-id: <anonymous-schema-2>
          x-parser-schema-id: subscribeCommandPayload
        title: Subscribe Command
        description: Subscribe to one or more channels
        example: |-
          {
            "id": 1,
            "cmd": "subscribe",
            "params": {
              "channels": [
                "orderbook_delta"
              ],
              "market_ticker": "CPI-22DEC-TN0.1"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: subscribeCommand
    bindings: []
    extensions: *ref_2
  - &ref_11
    id: sendUnsubscribe
    title: Unsubscribe from Channels
    description: Cancel one or more active subscriptions
    type: receive
    messages:
      - &ref_25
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
              x-parser-schema-id: <anonymous-schema-20>
            params:
              type: object
              required:
                - sids
              properties:
                sids:
                  type: array
                  description: List of subscription IDs to cancel
                  items: *ref_3
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-22>
              x-parser-schema-id: <anonymous-schema-21>
          x-parser-schema-id: unsubscribeCommandPayload
        title: Unsubscribe Command
        description: Cancel one or more subscriptions
        example: |-
          {
            "id": 124,
            "cmd": "unsubscribe",
            "params": {
              "sids": [
                1,
                2
              ]
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: unsubscribeCommand
    bindings: []
    extensions: *ref_2
  - &ref_12
    id: sendListSubscriptions
    title: List Subscriptions
    description: List all active subscriptions
    type: receive
    messages:
      - &ref_26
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
              x-parser-schema-id: <anonymous-schema-49>
          x-parser-schema-id: listSubscriptionsCommandPayload
        title: List Subscriptions Command
        description: List all active subscriptions
        example: |-
          {
            "id": 3,
            "cmd": "list_subscriptions"
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: listSubscriptionsCommand
    bindings: []
    extensions: *ref_2
  - &ref_13
    id: sendUpdateSubscription
    title: Update Subscription - Add Markets
    description: Add markets to an existing subscription
    type: receive
    messages:
      - &ref_27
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
                    description: >-
                      Array containing exactly one subscription ID (alternative
                      to sid). If both are sent, a one-entry sids is used.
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
                    description: 'Add/remove a single market. Type: string'
                    required: false
                  - name: market_tickers
                    type: array
                    description: 'Add/remove multiple markets. Type: array of strings'
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market identifier
                        examples: *ref_1
                        required: false
                  - name: market_id
                    type: string
                    description: Add/remove a single market by UUID (ticker only)
                    required: false
                  - name: market_ids
                    type: array
                    description: Add/remove multiple markets by UUID (ticker only)
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market UUID
                        required: false
                  - name: send_initial_snapshot
                    type: boolean
                    description: >-
                      If true, receive an initial snapshot for newly added
                      market tickers on the ticker channel
                    required: false
                  - name: action
                    type: string
                    enumValues:
                      - add_markets
                      - delete_markets
                      - get_snapshot
                    required: true
        headers: []
        jsonPayloadSchema: &ref_6
          type: object
          required:
            - cmd
            - params
          properties:
            id: *ref_0
            cmd:
              type: string
              const: update_subscription
              x-parser-schema-id: <anonymous-schema-23>
            params:
              type: object
              required:
                - action
              properties:
                sid: *ref_3
                sids:
                  type: array
                  description: >-
                    Array containing exactly one subscription ID (alternative to
                    sid). If both are sent, a one-entry sids is used.
                  items: *ref_3
                  minItems: 1
                  maxItems: 1
                  x-parser-schema-id: <anonymous-schema-25>
                market_ticker:
                  description: 'Add/remove a single market. Type: string'
                  type: string
                  x-parser-schema-id: <anonymous-schema-26>
                market_tickers:
                  type: array
                  description: 'Add/remove multiple markets. Type: array of strings'
                  items: *ref_4
                  x-parser-schema-id: <anonymous-schema-27>
                market_id:
                  type: string
                  format: uuid
                  description: Add/remove a single market by UUID (ticker only)
                  x-parser-schema-id: <anonymous-schema-28>
                market_ids:
                  type: array
                  description: Add/remove multiple markets by UUID (ticker only)
                  items: *ref_5
                  x-parser-schema-id: <anonymous-schema-29>
                send_initial_snapshot:
                  type: boolean
                  description: >-
                    If true, receive an initial snapshot for newly added market
                    tickers on the ticker channel
                  default: false
                  x-parser-schema-id: <anonymous-schema-30>
                action:
                  type: string
                  enum:
                    - add_markets
                    - delete_markets
                    - get_snapshot
                  x-parser-schema-id: <anonymous-schema-31>
              x-parser-schema-id: <anonymous-schema-24>
          x-parser-schema-id: updateSubscriptionCommandPayload
        title: Update Subscription - Add Markets
        description: Add markets to an existing subscription
        example: |-
          {
            "id": 124,
            "cmd": "update_subscription",
            "params": {
              "sids": [
                456
              ],
              "market_tickers": [
                "NEW-MARKET-1",
                "NEW-MARKET-2"
              ],
              "action": "add_markets"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: updateSubscriptionCommand
    bindings: []
    extensions: *ref_2
  - &ref_14
    id: sendUpdateSubscriptionDelete
    title: Update Subscription - Delete Markets
    description: Remove markets from an existing subscription
    type: receive
    messages:
      - &ref_28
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
                    description: >-
                      Array containing exactly one subscription ID (alternative
                      to sid). If both are sent, a one-entry sids is used.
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
                    description: 'Add/remove a single market. Type: string'
                    required: false
                  - name: market_tickers
                    type: array
                    description: 'Add/remove multiple markets. Type: array of strings'
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market identifier
                        examples: *ref_1
                        required: false
                  - name: market_id
                    type: string
                    description: Add/remove a single market by UUID (ticker only)
                    required: false
                  - name: market_ids
                    type: array
                    description: Add/remove multiple markets by UUID (ticker only)
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market UUID
                        required: false
                  - name: send_initial_snapshot
                    type: boolean
                    description: >-
                      If true, receive an initial snapshot for newly added
                      market tickers on the ticker channel
                    required: false
                  - name: action
                    type: string
                    enumValues:
                      - add_markets
                      - delete_markets
                      - get_snapshot
                    required: true
        headers: []
        jsonPayloadSchema: *ref_6
        title: Update Subscription - Delete Markets
        description: Remove markets from an existing subscription
        example: |-
          {
            "id": 125,
            "cmd": "update_subscription",
            "params": {
              "sids": [
                456
              ],
              "market_tickers": [
                "MARKET-TO-REMOVE-1",
                "MARKET-TO-REMOVE-2"
              ],
              "action": "delete_markets"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: updateSubscriptionDeleteCommand
    bindings: []
    extensions: *ref_2
  - &ref_15
    id: sendUpdateSubscriptionSingleSid
    title: Update Subscription - Single SID
    description: Update subscription using single sid parameter
    type: receive
    messages:
      - &ref_29
        id: updateSubscriptionSingleSidCommand
        contentType: application/json
        payload:
          - name: Update Subscription - Single SID Format
            description: Update subscription using sid parameter instead of sids array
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
                    description: >-
                      Array containing exactly one subscription ID (alternative
                      to sid). If both are sent, a one-entry sids is used.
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
                    description: 'Add/remove a single market. Type: string'
                    required: false
                  - name: market_tickers
                    type: array
                    description: 'Add/remove multiple markets. Type: array of strings'
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market identifier
                        examples: *ref_1
                        required: false
                  - name: market_id
                    type: string
                    description: Add/remove a single market by UUID (ticker only)
                    required: false
                  - name: market_ids
                    type: array
                    description: Add/remove multiple markets by UUID (ticker only)
                    required: false
                    properties:
                      - name: item
                        type: string
                        description: Unique market UUID
                        required: false
                  - name: send_initial_snapshot
                    type: boolean
                    description: >-
                      If true, receive an initial snapshot for newly added
                      market tickers on the ticker channel
                    required: false
                  - name: action
                    type: string
                    enumValues:
                      - add_markets
                      - delete_markets
                      - get_snapshot
                    required: true
        headers: []
        jsonPayloadSchema: *ref_6
        title: Update Subscription - Single SID Format
        description: Update subscription using sid parameter instead of sids array
        example: |-
          {
            "id": 126,
            "cmd": "update_subscription",
            "params": {
              "sid": 456,
              "market_tickers": [
                "NEW-MARKET-3",
                "NEW-MARKET-4"
              ],
              "action": "add_markets"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: updateSubscriptionSingleSidCommand
    bindings: []
    extensions: *ref_2
  - &ref_16
    id: sendCFBenchmarksUpdateSubscription
    title: Update Subscription - CF Benchmarks Indices
    description: >-
      Add or remove tracked index IDs, or list available indices, on a
      cfbenchmarks_value or cfbenchmarks_value_5hz subscription
    type: receive
    messages:
      - &ref_30
        id: cfbenchmarksUpdateSubscriptionCommand
        contentType: application/json
        payload:
          - name: Update Subscription - CF Benchmarks Indices
            description: >-
              Add or remove tracked index IDs, or list available indices, on a
              cfbenchmarks_value or cfbenchmarks_value_5hz subscription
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
                    description: >-
                      Array containing exactly one subscription ID (alternative
                      to sid). If both are sent, a one-entry sids is used.
                    required: false
                    properties:
                      - name: item
                        type: integer
                        description: >-
                          Server-generated subscription identifier (sid) used to
                          identify the channel
                        required: false
                  - name: action
                    type: string
                    description: >
                      - `subscribe_indices`: add the supplied `index_ids` to the
                      subscription (requires `index_ids`)

                      - `unsubscribe_indices`: remove the supplied `index_ids`
                      from the subscription (requires `index_ids`)

                      - `indexlist`: respond with the available index IDs
                      without modifying the subscription
                    enumValues:
                      - subscribe_indices
                      - unsubscribe_indices
                      - indexlist
                    required: true
                  - name: index_ids
                    type: array
                    description: >-
                      CF Benchmarks index IDs to add or remove. Use ["all"] to
                      track every available index. Required for
                      subscribe_indices and unsubscribe_indices.
                    required: false
                    properties:
                      - name: item
                        type: string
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
              const: update_subscription
              x-parser-schema-id: <anonymous-schema-37>
            params:
              type: object
              required:
                - action
              properties:
                sid: *ref_3
                sids:
                  type: array
                  description: >-
                    Array containing exactly one subscription ID (alternative to
                    sid). If both are sent, a one-entry sids is used.
                  items: *ref_3
                  minItems: 1
                  maxItems: 1
                  x-parser-schema-id: <anonymous-schema-39>
                action:
                  type: string
                  description: >
                    - `subscribe_indices`: add the supplied `index_ids` to the
                    subscription (requires `index_ids`)

                    - `unsubscribe_indices`: remove the supplied `index_ids`
                    from the subscription (requires `index_ids`)

                    - `indexlist`: respond with the available index IDs without
                    modifying the subscription
                  enum:
                    - subscribe_indices
                    - unsubscribe_indices
                    - indexlist
                  x-parser-schema-id: <anonymous-schema-40>
                index_ids:
                  type: array
                  description: >-
                    CF Benchmarks index IDs to add or remove. Use ["all"] to
                    track every available index. Required for subscribe_indices
                    and unsubscribe_indices.
                  items:
                    type: string
                    x-parser-schema-id: <anonymous-schema-42>
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-41>
              x-parser-schema-id: <anonymous-schema-38>
          x-parser-schema-id: cfbenchmarksUpdateSubscriptionCommandPayload
        title: Update Subscription - CF Benchmarks Indices
        description: >-
          Add or remove tracked index IDs, or list available indices, on a
          cfbenchmarks_value or cfbenchmarks_value_5hz subscription
        example: |-
          {
            "id": 2,
            "cmd": "update_subscription",
            "params": {
              "sid": 1,
              "action": "indexlist"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: cfbenchmarksUpdateSubscriptionCommand
    bindings: []
    extensions: *ref_2
  - &ref_17
    id: sendPythUpdateSubscription
    title: Update Subscription - Pyth Underlyings
    description: >-
      Add or remove underlying tickers, or list available underlyings, on a
      pyth_value subscription
    type: receive
    messages:
      - &ref_31
        id: pythUpdateSubscriptionCommand
        contentType: application/json
        payload:
          - name: Update Subscription - Pyth Underlyings
            description: >-
              Add or remove underlying tickers, or list available underlyings,
              on a pyth_value subscription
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
                    description: >-
                      Array containing exactly one subscription ID (alternative
                      to sid)
                    required: false
                    properties:
                      - name: item
                        type: integer
                        description: >-
                          Server-generated subscription identifier (sid) used to
                          identify the channel
                        required: false
                  - name: action
                    type: string
                    description: >
                      - `subscribe_underlyings`: add the supplied
                      `underlying_tickers`

                      - `unsubscribe_underlyings`: remove the supplied
                      `underlying_tickers`

                      - `underlying_list`: return recently streamed underlying
                      tickers
                    enumValues:
                      - subscribe_underlyings
                      - unsubscribe_underlyings
                      - underlying_list
                    required: true
                  - name: underlying_tickers
                    type: array
                    description: >-
                      Pyth underlyings to add or remove. Use ["all"] to track
                      every available underlying.
                    required: false
                    properties:
                      - name: item
                        type: string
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
              const: update_subscription
              x-parser-schema-id: <anonymous-schema-43>
            params:
              type: object
              required:
                - action
              properties:
                sid: *ref_3
                sids:
                  type: array
                  description: >-
                    Array containing exactly one subscription ID (alternative to
                    sid)
                  items: *ref_3
                  minItems: 1
                  maxItems: 1
                  x-parser-schema-id: <anonymous-schema-45>
                action:
                  type: string
                  description: >
                    - `subscribe_underlyings`: add the supplied
                    `underlying_tickers`

                    - `unsubscribe_underlyings`: remove the supplied
                    `underlying_tickers`

                    - `underlying_list`: return recently streamed underlying
                    tickers
                  enum:
                    - subscribe_underlyings
                    - unsubscribe_underlyings
                    - underlying_list
                  x-parser-schema-id: <anonymous-schema-46>
                underlying_tickers:
                  type: array
                  description: >-
                    Pyth underlyings to add or remove. Use ["all"] to track
                    every available underlying.
                  items:
                    type: string
                    x-parser-schema-id: <anonymous-schema-48>
                  minItems: 1
                  x-parser-schema-id: <anonymous-schema-47>
              x-parser-schema-id: <anonymous-schema-44>
          x-parser-schema-id: pythUpdateSubscriptionCommandPayload
        title: Update Subscription - Pyth Underlyings
        description: >-
          Add or remove underlying tickers, or list available underlyings, on a
          pyth_value subscription
        example: |-
          {
            "id": 2,
            "cmd": "update_subscription",
            "params": {
              "sid": 1,
              "action": "underlying_list"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: pythUpdateSubscriptionCommand
    bindings: []
    extensions: *ref_2
  - &ref_18
    id: receiveSubscribed
    title: Subscription Confirmed
    description: Receive confirmation that subscription was successful
    type: send
    messages:
      - &ref_32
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
              x-parser-schema-id: <anonymous-schema-50>
            id: *ref_0
            msg:
              type: object
              required:
                - channel
                - sid
              properties:
                channel:
                  type: string
                  x-parser-schema-id: <anonymous-schema-52>
                sid: *ref_3
              x-parser-schema-id: <anonymous-schema-51>
            sending_ts_ms: &ref_7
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
            "id": 1,
            "type": "subscribed",
            "sending_ts_ms": 1669149841234,
            "msg": {
              "channel": "orderbook_delta",
              "sid": 1
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: subscribedResponse
    bindings: []
    extensions: *ref_2
  - &ref_19
    id: receiveUnsubscribed
    title: Unsubscription Confirmed
    description: Receive confirmation that unsubscription was successful
    type: send
    messages:
      - &ref_33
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
                description: >-
                  Sequential number that should be checked if you want to
                  guarantee you received all the messages. Used for
                  snapshot/delta consistency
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
              x-parser-schema-id: <anonymous-schema-57>
            id: *ref_0
            sid: *ref_3
            seq: &ref_8
              type: integer
              description: >-
                Sequential number that should be checked if you want to
                guarantee you received all the messages. Used for snapshot/delta
                consistency
              minimum: 1
              x-parser-schema-id: sequenceNumber
            sending_ts_ms: *ref_7
          x-parser-schema-id: unsubscribedResponsePayload
        title: Unsubscribed Response
        description: Confirmation that unsubscription was successful
        example: |-
          {
            "id": 102,
            "sid": 2,
            "seq": 7,
            "type": "unsubscribed",
            "sending_ts_ms": 1669149841234
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: unsubscribedResponse
    bindings: []
    extensions: *ref_2
  - &ref_20
    id: receiveOk
    title: Update Confirmed
    description: Receive confirmation that subscription update was successful
    type: send
    messages:
      - &ref_34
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
                description: >-
                  Sequential number that should be checked if you want to
                  guarantee you received all the messages. Used for
                  snapshot/delta consistency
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
                        examples: *ref_1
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
              x-parser-schema-id: <anonymous-schema-70>
            id: *ref_0
            sid: *ref_3
            seq: *ref_8
            msg:
              type: object
              properties:
                market_tickers:
                  type: array
                  description: Full list of market tickers after update
                  items: *ref_4
                  x-parser-schema-id: <anonymous-schema-72>
                market_ids:
                  type: array
                  description: Full list of market IDs after update
                  items: *ref_5
                  x-parser-schema-id: <anonymous-schema-73>
              x-parser-schema-id: <anonymous-schema-71>
            sending_ts_ms: *ref_7
          x-parser-schema-id: okResponsePayload
        title: OK Response
        description: Successful update operation response
        example: |-
          {
            "id": 123,
            "sid": 456,
            "seq": 222,
            "type": "ok",
            "sending_ts_ms": 1669149841234,
            "msg": {
              "market_tickers": [
                "MARKET-1",
                "MARKET-2",
                "MARKET-3"
              ]
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: okResponse
      - &ref_35
        id: subscribedUnderlyingsResponse
        contentType: application/json
        payload:
          - name: Subscribed Underlyings
            description: >-
              Current Pyth underlying ticker filter after an update; all-mode is
              ["all"]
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
                required: true
              - name: seq
                type: integer
                description: >-
                  Sequential number that should be checked if you want to
                  guarantee you received all the messages. Used for
                  snapshot/delta consistency
                required: true
              - name: msg
                type: object
                required: true
                properties:
                  - name: underlying_tickers
                    type: array
                    description: >-
                      Current Pyth underlying ticker filter after an update;
                      all-mode is ["all"]
                    required: true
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
              const: ok
              x-parser-schema-id: <anonymous-schema-66>
            id: *ref_0
            sid: *ref_3
            seq: *ref_8
            msg:
              type: object
              required:
                - underlying_tickers
              properties:
                underlying_tickers:
                  type: array
                  description: >-
                    Current Pyth underlying ticker filter after an update;
                    all-mode is ["all"]
                  items:
                    type: string
                    x-parser-schema-id: <anonymous-schema-69>
                  x-parser-schema-id: <anonymous-schema-68>
              x-parser-schema-id: <anonymous-schema-67>
            sending_ts_ms: *ref_7
          x-parser-schema-id: subscribedUnderlyingsResponsePayload
        title: Subscribed Underlyings
        description: >-
          Current Pyth underlying ticker filter after an update; all-mode is
          ["all"]
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: subscribedUnderlyingsResponse
      - &ref_36
        id: subscribedIndicesResponse
        contentType: application/json
        payload:
          - name: Subscribed Indices
            description: >-
              Current CF Benchmarks index filter after an update; all-mode is
              ["all"]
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
                required: true
              - name: seq
                type: integer
                description: >-
                  Sequential number that should be checked if you want to
                  guarantee you received all the messages. Used for
                  snapshot/delta consistency
                required: true
              - name: msg
                type: object
                required: true
                properties:
                  - name: index_ids
                    type: array
                    description: >-
                      Current CF Benchmarks index filter after an update;
                      all-mode is ["all"]
                    required: true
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
              const: ok
              x-parser-schema-id: <anonymous-schema-62>
            id: *ref_0
            sid: *ref_3
            seq: *ref_8
            msg:
              type: object
              required:
                - index_ids
              properties:
                index_ids:
                  type: array
                  description: >-
                    Current CF Benchmarks index filter after an update; all-mode
                    is ["all"]
                  items:
                    type: string
                    x-parser-schema-id: <anonymous-schema-65>
                  x-parser-schema-id: <anonymous-schema-64>
              x-parser-schema-id: <anonymous-schema-63>
            sending_ts_ms: *ref_7
          x-parser-schema-id: subscribedIndicesResponsePayload
        title: Subscribed Indices
        description: >-
          Current CF Benchmarks index filter after an update; all-mode is
          ["all"]
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: subscribedIndicesResponse
      - &ref_37
        id: subscribedMatchesResponse
        contentType: application/json
        payload:
          - name: Subscribed Matches
            description: Current eBattle match filter after an update; all-mode is ["all"]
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
                required: true
              - name: seq
                type: integer
                description: >-
                  Sequential number that should be checked if you want to
                  guarantee you received all the messages. Used for
                  snapshot/delta consistency
                required: true
              - name: msg
                type: object
                required: true
                properties:
                  - name: match_ids
                    type: array
                    description: >-
                      Current eBattle match filter after an update; all-mode is
                      ["all"]
                    required: true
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
              const: ok
              x-parser-schema-id: <anonymous-schema-58>
            id: *ref_0
            sid: *ref_3
            seq: *ref_8
            msg:
              type: object
              required:
                - match_ids
              properties:
                match_ids:
                  type: array
                  description: >-
                    Current eBattle match filter after an update; all-mode is
                    ["all"]
                  items:
                    type: string
                    x-parser-schema-id: <anonymous-schema-61>
                  x-parser-schema-id: <anonymous-schema-60>
              x-parser-schema-id: <anonymous-schema-59>
            sending_ts_ms: *ref_7
          x-parser-schema-id: subscribedMatchesResponsePayload
        title: Subscribed Matches
        description: Current eBattle match filter after an update; all-mode is ["all"]
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: subscribedMatchesResponse
    bindings: []
    extensions: *ref_2
  - &ref_21
    id: receiveListSubscriptions
    title: List Subscriptions Response
    description: Receive list of all active subscriptions
    type: send
    messages:
      - &ref_38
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
              x-parser-schema-id: <anonymous-schema-53>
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
                    x-parser-schema-id: <anonymous-schema-56>
                  sid: *ref_3
                x-parser-schema-id: <anonymous-schema-55>
              x-parser-schema-id: <anonymous-schema-54>
            sending_ts_ms: *ref_7
          x-parser-schema-id: listSubscriptionsResponsePayload
        title: List Subscriptions Response
        description: Response containing all active subscriptions
        example: |-
          {
            "id": 3,
            "type": "ok",
            "sending_ts_ms": 1669149841234,
            "msg": [
              {
                "channel": "orderbook_delta",
                "sid": 1
              },
              {
                "channel": "ticker",
                "sid": 2
              },
              {
                "channel": "fill",
                "sid": 3
              }
            ]
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: listSubscriptionsResponse
    bindings: []
    extensions: *ref_2
  - &ref_22
    id: receiveError
    title: Error Response
    description: Receive error message when a command fails
    type: send
    messages:
      - &ref_39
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
                description: >-
                  Sequential number that should be checked if you want to
                  guarantee you received all the messages. Used for
                  snapshot/delta consistency
                required: false
              - name: msg
                type: object
                required: true
                properties:
                  - name: code
                    type: integer
                    description: >
                      Error code identifying the type of error:

                      - 1: Unable to process message - General processing error

                      - 2: Params required - Missing params object in command,
                      or a first orderbook_delta subscribe without a market

                      - 3: Channels required - Missing channels array in
                      subscribe

                      - 4: Subscription IDs required - Missing sids in
                      unsubscribe

                      - 5: Unknown command - Invalid command name

                      - 7: Unknown subscription ID - Subscription ID not found

                      - 8: Unknown channel name - Invalid channel in subscribe

                      - 9: Authentication required - Channel requires
                      authenticated connection

                      - 10: Channel error - Channel-specific error

                      - 11: Invalid parameter - A parameter value the server
                      rejects, such as a non-empty market id that is not a valid
                      UUID or an update_interval_ms that differs from the
                      existing orderbook subscription

                      - 12: Exactly one subscription ID is required - For
                      update_subscription

                      - 13: Unsupported action - Invalid action for
                      update_subscription

                      - 14: Market Ticker required - Missing market
                      specification (market_ticker or market_id)

                      - 15: Action required - Missing action in
                      update_subscription

                      - 18: Command timeout - Server timed out while processing
                      command

                      - 19: shard_factor must be > 0 - Invalid shard_factor

                      - 20: shard_factor is required when shard_key is set -
                      Missing shard_factor when shard_key is set

                      - 21: shard_key must be >= 0 and < shard_factor - Invalid
                      shard_key

                      - 22: shard_factor must be <= 100 - shard_factor too large

                      - 23: Match IDs required - Missing match_ids for the
                      channel/action

                      - 24: Index IDs required - Missing index_ids for
                      subscribe_indices/unsubscribe_indices on
                      cfbenchmarks_value / cfbenchmarks_value_5hz

                      - 25: Subscription buffer overflow - The subscription's
                      outbound buffer was exceeded

                      - 26: Subscription market limit exceeded - Adding markets
                      would take an orderbook_delta subscription over 500,000
                      markets. No markets are added to that subscription

                      - 27: Too many requests - subscribe / add_markets commands
                      for an orderbook_delta subscription were sent too fast. No
                      markets are added to that subscription; wait briefly and
                      send its markets again

                      - 28: Underlying tickers required - Missing
                      underlying_tickers for
                      subscribe_underlyings/unsubscribe_underlyings on
                      pyth_value

                      - 29: update_interval_ms must be 0, 100, or 1000 - Invalid
                      update_interval_ms on orderbook_delta


                      Codes 6, 16, and 17 are retired. The service no longer
                      emits

                      them and their numbers stay reserved.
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
                      - 19
                      - 20
                      - 21
                      - 22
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
                    description: Human-readable error message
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
              x-parser-schema-id: <anonymous-schema-74>
            id: *ref_0
            sid: *ref_3
            seq: *ref_8
            msg:
              type: object
              required:
                - code
                - msg
              properties:
                code:
                  type: integer
                  description: >
                    Error code identifying the type of error:

                    - 1: Unable to process message - General processing error

                    - 2: Params required - Missing params object in command, or
                    a first orderbook_delta subscribe without a market

                    - 3: Channels required - Missing channels array in subscribe

                    - 4: Subscription IDs required - Missing sids in unsubscribe

                    - 5: Unknown command - Invalid command name

                    - 7: Unknown subscription ID - Subscription ID not found

                    - 8: Unknown channel name - Invalid channel in subscribe

                    - 9: Authentication required - Channel requires
                    authenticated connection

                    - 10: Channel error - Channel-specific error

                    - 11: Invalid parameter - A parameter value the server
                    rejects, such as a non-empty market id that is not a valid
                    UUID or an update_interval_ms that differs from the existing
                    orderbook subscription

                    - 12: Exactly one subscription ID is required - For
                    update_subscription

                    - 13: Unsupported action - Invalid action for
                    update_subscription

                    - 14: Market Ticker required - Missing market specification
                    (market_ticker or market_id)

                    - 15: Action required - Missing action in
                    update_subscription

                    - 18: Command timeout - Server timed out while processing
                    command

                    - 19: shard_factor must be > 0 - Invalid shard_factor

                    - 20: shard_factor is required when shard_key is set -
                    Missing shard_factor when shard_key is set

                    - 21: shard_key must be >= 0 and < shard_factor - Invalid
                    shard_key

                    - 22: shard_factor must be <= 100 - shard_factor too large

                    - 23: Match IDs required - Missing match_ids for the
                    channel/action

                    - 24: Index IDs required - Missing index_ids for
                    subscribe_indices/unsubscribe_indices on cfbenchmarks_value
                    / cfbenchmarks_value_5hz

                    - 25: Subscription buffer overflow - The subscription's
                    outbound buffer was exceeded

                    - 26: Subscription market limit exceeded - Adding markets
                    would take an orderbook_delta subscription over 500,000
                    markets. No markets are added to that subscription

                    - 27: Too many requests - subscribe / add_markets commands
                    for an orderbook_delta subscription were sent too fast. No
                    markets are added to that subscription; wait briefly and
                    send its markets again

                    - 28: Underlying tickers required - Missing
                    underlying_tickers for
                    subscribe_underlyings/unsubscribe_underlyings on pyth_value

                    - 29: update_interval_ms must be 0, 100, or 1000 - Invalid
                    update_interval_ms on orderbook_delta


                    Codes 6, 16, and 17 are retired. The service no longer emits

                    them and their numbers stay reserved.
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
                    - 19
                    - 20
                    - 21
                    - 22
                    - 23
                    - 24
                    - 25
                    - 26
                    - 27
                    - 28
                    - 29
                  x-parser-schema-id: <anonymous-schema-76>
                msg:
                  type: string
                  description: Human-readable error message
                  x-parser-schema-id: <anonymous-schema-77>
                market_ticker:
                  type: string
                  description: Optional market ticker associated with the error
                  x-parser-schema-id: <anonymous-schema-78>
                market_tickers:
                  type: array
                  description: Optional market tickers associated with the error
                  items:
                    type: string
                    x-parser-schema-id: <anonymous-schema-80>
                  x-parser-schema-id: <anonymous-schema-79>
              x-parser-schema-id: <anonymous-schema-75>
            sending_ts_ms: *ref_7
          x-parser-schema-id: errorResponsePayload
        title: Error Response
        description: Error response for failed operations
        example: |-
          {
            "id": 123,
            "type": "error",
            "sending_ts_ms": 1669149841234,
            "msg": {
              "code": 7,
              "msg": "Unknown subscription ID"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: errorResponse
    bindings: []
    extensions: *ref_2
sendOperations:
  - *ref_9
  - *ref_10
  - *ref_11
  - *ref_12
  - *ref_13
  - *ref_14
  - *ref_15
  - *ref_16
  - *ref_17
receiveOperations:
  - *ref_18
  - *ref_19
  - *ref_20
  - *ref_21
  - *ref_22
sendMessages:
  - *ref_23
  - *ref_24
  - *ref_25
  - *ref_26
  - *ref_27
  - *ref_28
  - *ref_29
  - *ref_30
  - *ref_31
receiveMessages:
  - *ref_32
  - *ref_33
  - *ref_34
  - *ref_35
  - *ref_36
  - *ref_37
  - *ref_38
  - *ref_39
extensions:
  - id: x-parser-unique-object-id
    value: root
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