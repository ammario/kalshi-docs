---
url: https://docs.kalshi.com/websockets/multivariate-market-and-event-lifecycle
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

# Multivariate Market & Event Lifecycle

> Multivariate event (MVE) market state changes and event creation notifications.

**Requirements:**
- No additional channel-level authentication beyond the authenticated WebSocket connection
- Receives all multivariate market lifecycle notifications (`market_ticker` filters are not supported)
- Only emits lifecycle updates for multivariate events
- Event creation notifications
- Takes no subscription updates: an `update_subscription` with any action, and a repeated `subscribe`, that pass command validation return `ok` and change nothing. A command that fails validation returns that validation error instead (see the error code table). This channel never returns error code 13

**Use case:** Tracking multivariate market lifecycle including creation, de(activation), close date changes, determination, settlement




## AsyncAPI

````yaml asyncapi.yaml multivariate_market_lifecycle
id: multivariate_market_lifecycle
title: Multivariate Market & Event Lifecycle
description: >
  Multivariate event (MVE) market state changes and event creation
  notifications.


  **Requirements:**

  - No additional channel-level authentication beyond the authenticated
  WebSocket connection

  - Receives all multivariate market lifecycle notifications (`market_ticker`
  filters are not supported)

  - Only emits lifecycle updates for multivariate events

  - Event creation notifications

  - Takes no subscription updates: an `update_subscription` with any action, and
  a repeated `subscribe`, that pass command validation return `ok` and change
  nothing. A command that fails validation returns that validation error instead
  (see the error code table). This channel never returns error code 13


  **Use case:** Tracking multivariate market lifecycle including creation,
  de(activation), close date changes, determination, settlement
servers:
  - id: production
    protocol: wss
    host: external-api-ws.kalshi.com
    bindings: []
    variables: []
address: multivariate_market_lifecycle
parameters: []
bindings: []
operations:
  - &ref_5
    id: receiveMultivariateMarketLifecycle
    title: Multivariate Market Lifecycle Event
    description: >-
      Receive multivariate market lifecycle updates (open, close, determination,
      etc.)
    type: send
    messages:
      - &ref_7
        id: multivariateMarketLifecycle
        contentType: application/json
        payload:
          - name: Multivariate Market Lifecycle
            description: >-
              Multivariate market lifecycle events (created, activated,
              deactivated, close_date_updated, determined, settled)
            type: object
            properties:
              - name: type
                type: string
                description: multivariate_market_lifecycle
                required: true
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
                  - name: market_ticker
                    type: string
                    description: Unique market identifier
                    examples: &ref_0
                      - FED-23DEC-T3.00
                      - HIGHNY-22DEC23-B53.5
                    required: true
                  - name: exchange_index
                    type: integer
                    description: >-
                      Optional - This key will ONLY exist when the market is
                      created. Identifier for the exchange shard the market
                      lives on
                    required: false
                  - name: open_ts
                    type: integer
                    description: >-
                      Optional - This key will ONLY exist when the market is
                      created. Unix timestamp for when the market opened (in
                      seconds)
                    required: false
                  - name: close_ts
                    type: integer
                    description: >-
                      Optional - This key will ONLY exist when the market is
                      created OR when the close date is updated. Unix timestamp
                      for when the market is scheduled to close (in seconds).
                      Will be updated in case of early determination markets
                    required: false
                  - name: determination_ts
                    type: integer
                    description: >-
                      Optional - This key will ONLY exist when the market is
                      determined. Unix timestamp for when the market is
                      determined (in seconds)
                    required: false
                  - name: settled_ts
                    type: integer
                    description: >-
                      Optional - This key will ONLY exist when the market is
                      settled. Unix timestamp for when the market is settled (in
                      seconds)
                    required: false
                  - name: result
                    type: string
                    description: >-
                      Optional - This key will ONLY exist when the market is
                      determined. Result of the market
                    required: false
                  - name: settlement_value
                    type: string
                    description: >-
                      Optional - This key will ONLY exist when the market is
                      determined. Settlement value of the market in fixed-point
                      dollars (e.g. "0.5000")
                    required: false
                  - name: is_deactivated
                    type: boolean
                    description: >-
                      Optional - This key will ONLY exist when the market is
                      paused/unpaused. Boolean flag to indicate if trading is
                      paused on an open market. This should only be interpreted
                      for an open market
                    required: false
                  - name: additional_metadata
                    type: object
                    required: false
                    properties:
                      - name: name
                        type: string
                        required: true
                      - name: title
                        type: string
                        required: true
                      - name: yes_sub_title
                        type: string
                        required: true
                      - name: no_sub_title
                        type: string
                        description: >-
                          Deprecated. Use `yes_sub_title` instead. Equal to
                          `yes_sub_title` on every market created since
                          September 2024.
                        deprecated: true
                        required: true
                      - name: rules_primary
                        type: string
                        required: true
                      - name: rules_secondary
                        type: string
                        required: true
                      - name: can_close_early
                        type: boolean
                        required: true
                      - name: event_ticker
                        type: string
                        required: true
                      - name: expected_expiration_ts
                        type: integer
                        required: true
                      - name: strike_type
                        type: string
                        required: false
                      - name: floor_strike
                        type: number
                        required: false
                      - name: cap_strike
                        type: number
                        required: false
                      - name: custom_strike
                        type: object
                        required: false
                  - name: event_type
                    type: string
                    description: >
                      Field to annotate which of the event type this event is
                      for:

                      - `created` - Market created

                      - `activated` - Market activated

                      - `deactivated` - Market deactivated

                      - `close_date_updated` - Market close date updated

                      - `determined` - Market determined

                      - `settled` - Market settled
                    enumValues:
                      - created
                      - deactivated
                      - activated
                      - close_date_updated
                      - determined
                      - settled
                    required: true
                  - name: price_level_structure
                    type: string
                    description: >-
                      The market price structure. An empty string represents an
                      unknown structure.
                    enumValues:
                      - banded_centi_cent
                      - ''
                      - linear_cent
                      - deci_cent
                      - tapered_deci_cent
                      - center_whole_edge_half_cent
                      - center_whole_edge_quint_cent
                      - center_half_edge_half_cent
                      - center_half_edge_quint_cent
                      - center_half_edge_deci_cent
                      - center_quint_edge_quint_cent
                      - center_quint_edge_deci_cent
                      - center_centi_edge_centi_cent
                      - center_deci_edge_centi_cent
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
              const: multivariate_market_lifecycle
              x-parser-schema-id: <anonymous-schema-213>
            sid: &ref_1
              type: integer
              description: >-
                Server-generated subscription identifier (sid) used to identify
                the channel
              minimum: 1
              x-parser-schema-id: subscriptionId
            seq: &ref_2
              type: integer
              description: >-
                Sequential number that should be checked if you want to
                guarantee you received all the messages. Used for snapshot/delta
                consistency
              minimum: 1
              x-parser-schema-id: sequenceNumber
            msg:
              type: object
              required:
                - market_ticker
                - event_type
              properties:
                market_ticker:
                  type: string
                  description: Unique market identifier
                  examples: *ref_0
                  x-parser-schema-id: marketTicker
                exchange_index:
                  type: integer
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    created. Identifier for the exchange shard the market lives
                    on
                  x-rust-type: i32
                  x-parser-schema-id: <anonymous-schema-215>
                open_ts:
                  type: integer
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    created. Unix timestamp for when the market opened (in
                    seconds)
                  format: int64
                  x-parser-schema-id: <anonymous-schema-216>
                close_ts:
                  type: integer
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    created OR when the close date is updated. Unix timestamp
                    for when the market is scheduled to close (in seconds). Will
                    be updated in case of early determination markets
                  format: int64
                  x-parser-schema-id: <anonymous-schema-217>
                determination_ts:
                  type: integer
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    determined. Unix timestamp for when the market is determined
                    (in seconds)
                  format: int64
                  x-parser-schema-id: <anonymous-schema-218>
                settled_ts:
                  type: integer
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    settled. Unix timestamp for when the market is settled (in
                    seconds)
                  format: int64
                  x-parser-schema-id: <anonymous-schema-219>
                result:
                  type: string
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    determined. Result of the market
                  x-parser-schema-id: <anonymous-schema-220>
                settlement_value:
                  type: string
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    determined. Settlement value of the market in fixed-point
                    dollars (e.g. "0.5000")
                  x-rust-type: common::types::Price
                  x-rust-serialize-with: ws::dto::serde_money::serialize_option_price_dollars
                  x-parser-schema-id: <anonymous-schema-221>
                is_deactivated:
                  type: boolean
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    paused/unpaused. Boolean flag to indicate if trading is
                    paused on an open market. This should only be interpreted
                    for an open market
                  x-parser-schema-id: <anonymous-schema-222>
                additional_metadata:
                  type: object
                  required:
                    - name
                    - title
                    - yes_sub_title
                    - no_sub_title
                    - rules_primary
                    - rules_secondary
                    - can_close_early
                    - event_ticker
                    - expected_expiration_ts
                  properties:
                    name:
                      type: string
                      x-parser-schema-id: <anonymous-schema-162>
                    title:
                      type: string
                      x-parser-schema-id: <anonymous-schema-163>
                    yes_sub_title:
                      type: string
                      x-parser-schema-id: <anonymous-schema-164>
                    no_sub_title:
                      type: string
                      deprecated: true
                      description: >-
                        Deprecated. Use `yes_sub_title` instead. Equal to
                        `yes_sub_title` on every market created since September
                        2024.
                      x-parser-schema-id: <anonymous-schema-165>
                    rules_primary:
                      type: string
                      x-parser-schema-id: <anonymous-schema-166>
                    rules_secondary:
                      type: string
                      x-parser-schema-id: <anonymous-schema-167>
                    can_close_early:
                      type: boolean
                      x-parser-schema-id: <anonymous-schema-168>
                    event_ticker:
                      type: string
                      x-parser-schema-id: <anonymous-schema-169>
                    expected_expiration_ts:
                      type: integer
                      format: int64
                      x-parser-schema-id: <anonymous-schema-170>
                    strike_type:
                      type: string
                      x-parser-schema-id: <anonymous-schema-171>
                    floor_strike:
                      type: number
                      x-rust-type: crate::wire::JsonNumber
                      x-parser-schema-id: <anonymous-schema-172>
                    cap_strike:
                      type: number
                      x-rust-type: crate::wire::JsonNumber
                      x-parser-schema-id: <anonymous-schema-173>
                    custom_strike:
                      type: object
                      x-parser-schema-id: <anonymous-schema-174>
                  x-parser-schema-id: lifecycleAdditionalMetadata
                event_type:
                  type: string
                  description: |
                    Field to annotate which of the event type this event is for:
                    - `created` - Market created
                    - `activated` - Market activated
                    - `deactivated` - Market deactivated
                    - `close_date_updated` - Market close date updated
                    - `determined` - Market determined
                    - `settled` - Market settled
                  enum:
                    - created
                    - deactivated
                    - activated
                    - close_date_updated
                    - determined
                    - settled
                  x-parser-schema-id: <anonymous-schema-223>
                price_level_structure:
                  type: string
                  description: >-
                    The market price structure. An empty string represents an
                    unknown structure.
                  enum:
                    - banded_centi_cent
                    - ''
                    - linear_cent
                    - deci_cent
                    - tapered_deci_cent
                    - center_whole_edge_half_cent
                    - center_whole_edge_quint_cent
                    - center_half_edge_half_cent
                    - center_half_edge_quint_cent
                    - center_half_edge_deci_cent
                    - center_quint_edge_quint_cent
                    - center_quint_edge_deci_cent
                    - center_centi_edge_centi_cent
                    - center_deci_edge_centi_cent
                  x-parser-schema-id: lifecyclePriceLevelStructure
              x-parser-schema-id: <anonymous-schema-214>
            sending_ts_ms: &ref_3
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: multivariateMarketLifecyclePayload
        title: Multivariate Market Lifecycle
        description: >-
          Multivariate market lifecycle events (created, activated, deactivated,
          close_date_updated, determined, settled)
        example: |-
          {
            "type": "multivariate_market_lifecycle",
            "sending_ts_ms": 1669149841234,
            "sid": 14,
            "seq": 7,
            "msg": {
              "market_ticker": "KXMVE-TEST-EVENT-M1",
              "exchange_index": 0,
              "open_ts": 1773936000,
              "close_ts": 1774022400,
              "additional_metadata": {
                "name": "MVE One",
                "title": "Market 1",
                "yes_sub_title": "YES 1",
                "no_sub_title": "YES 1",
                "rules_primary": "Rule 1",
                "rules_secondary": "Rule 2",
                "can_close_early": true,
                "event_ticker": "KXMVE-TEST-EVENT",
                "expected_expiration_ts": 1774029600
              },
              "event_type": "created"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: multivariateMarketLifecycle
    bindings: []
    extensions: &ref_4
      - id: x-parser-unique-object-id
        value: multivariate_market_lifecycle
  - &ref_6
    id: receiveMultivariateEventLifecycle
    title: Multivariate Event Lifecycle
    description: Receive multivariate event creation notifications
    type: send
    messages:
      - &ref_8
        id: eventLifecycle
        contentType: application/json
        payload:
          - name: Event Lifecycle
            description: Event creation notification
            type: object
            properties:
              - name: type
                type: string
                description: event_lifecycle
                required: true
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
                  - name: event_ticker
                    type: string
                    description: Unique identifier for the event being created
                    required: true
                  - name: exchange_index
                    type: integer
                    description: >-
                      Identifier for the exchange shard the event's markets live
                      on
                    required: true
                  - name: title
                    type: string
                    description: Title of event
                    required: true
                  - name: subtitle
                    type: string
                    description: Subtitle of event
                    required: true
                  - name: collateral_return_type
                    type: string
                    description: >-
                      Collateral return type, MECNET or DIRECNET of the event.
                      Empty if there is no collateral return scheme for the
                      event
                    enumValues:
                      - MECNET
                      - DIRECNET
                      - ''
                    required: true
                  - name: series_ticker
                    type: string
                    description: Series ticker for the event
                    required: true
                  - name: strike_date
                    type: integer
                    description: >-
                      Optional - Unix timestamp to indicate the strike date of
                      the event if there is one
                    required: false
                  - name: strike_period
                    type: string
                    description: >-
                      Optional - String to indicate the strike period of the
                      event if there is one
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
              const: event_lifecycle
              x-parser-schema-id: <anonymous-schema-189>
            sid: *ref_1
            seq: *ref_2
            msg:
              type: object
              required:
                - event_ticker
                - exchange_index
                - title
                - subtitle
                - collateral_return_type
                - series_ticker
              properties:
                event_ticker:
                  type: string
                  description: Unique identifier for the event being created
                  x-parser-schema-id: <anonymous-schema-191>
                exchange_index:
                  type: integer
                  description: >-
                    Identifier for the exchange shard the event's markets live
                    on
                  x-rust-type: i32
                  x-parser-schema-id: <anonymous-schema-192>
                title:
                  type: string
                  description: Title of event
                  x-parser-schema-id: <anonymous-schema-193>
                subtitle:
                  type: string
                  description: Subtitle of event
                  x-parser-schema-id: <anonymous-schema-194>
                collateral_return_type:
                  type: string
                  description: >-
                    Collateral return type, MECNET or DIRECNET of the event.
                    Empty if there is no collateral return scheme for the event
                  enum:
                    - MECNET
                    - DIRECNET
                    - ''
                  x-parser-schema-id: <anonymous-schema-195>
                series_ticker:
                  type: string
                  description: Series ticker for the event
                  x-parser-schema-id: <anonymous-schema-196>
                strike_date:
                  type: integer
                  description: >-
                    Optional - Unix timestamp to indicate the strike date of the
                    event if there is one
                  format: int64
                  x-parser-schema-id: <anonymous-schema-197>
                strike_period:
                  type: string
                  description: >-
                    Optional - String to indicate the strike period of the event
                    if there is one
                  x-parser-schema-id: <anonymous-schema-198>
              x-parser-schema-id: <anonymous-schema-190>
            sending_ts_ms: *ref_3
          x-parser-schema-id: eventLifecyclePayload
        title: Event Lifecycle
        description: Event creation notification
        example: |-
          {
            "type": "event_lifecycle",
            "sending_ts_ms": 1669149841234,
            "sid": 5,
            "seq": 8,
            "msg": {
              "event_ticker": "KXQUICKSETTLE-26JAN25H2150",
              "exchange_index": 0,
              "title": "What will 1+1 equal on Jan 25 at 21:50?",
              "subtitle": "Jan 25 at 21:50",
              "collateral_return_type": "MECNET",
              "series_ticker": "KXQUICKSETTLE"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: eventLifecycle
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
    value: multivariate_market_lifecycle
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