---
url: https://docs.kalshi.com/websockets/market-and-event-lifecycle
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

# Market & Event Lifecycle

> Market state changes, event creation notifications, and milestone metadata updates.

**Requirements:**
- No additional channel-level authentication beyond the authenticated WebSocket connection
- Receives lifecycle notifications for all markets and events except multivariate ones (tickers starting with `KXMVE`, sent on `multivariate_market_lifecycle`) and cover markets (tickers starting with `KXRFQ`, sent on `cover_market_lifecycle`); `market_ticker` filters are not supported
- Event creation notifications
- Event finalization notifications, sent once every market in an event has settled
- Takes no subscription updates: an `update_subscription` with any action, and a repeated `subscribe`, that pass command validation return `ok` and change nothing. A command that fails validation returns that validation error instead (see the error code table). This channel never returns error code 13

**Use case:** Tracking market lifecycle including creation, de(activation), close date changes, determination, settlement, price level structure changes, and metadata updates




## AsyncAPI

````yaml asyncapi.yaml market_lifecycle_v2
id: market_lifecycle_v2
title: Market & Event Lifecycle
description: >
  Market state changes, event creation notifications, and milestone metadata
  updates.


  **Requirements:**

  - No additional channel-level authentication beyond the authenticated
  WebSocket connection

  - Receives lifecycle notifications for all markets and events except
  multivariate ones (tickers starting with `KXMVE`, sent on
  `multivariate_market_lifecycle`) and cover markets (tickers starting with
  `KXRFQ`, sent on `cover_market_lifecycle`); `market_ticker` filters are not
  supported

  - Event creation notifications

  - Event finalization notifications, sent once every market in an event has
  settled

  - Takes no subscription updates: an `update_subscription` with any action, and
  a repeated `subscribe`, that pass command validation return `ok` and change
  nothing. A command that fails validation returns that validation error instead
  (see the error code table). This channel never returns error code 13


  **Use case:** Tracking market lifecycle including creation, de(activation),
  close date changes, determination, settlement, price level structure changes,
  and metadata updates
servers:
  - id: production
    protocol: wss
    host: external-api-ws.kalshi.com
    bindings: []
    variables: []
address: market_lifecycle_v2
parameters: []
bindings: []
operations:
  - &ref_8
    id: receiveMarketLifecycleV2
    title: Market Lifecycle Event
    description: Receive market lifecycle updates (open, close, determination, etc.)
    type: send
    messages:
      - &ref_13
        id: marketLifecycleV2
        contentType: application/json
        payload:
          - name: Market Lifecycle V2
            description: >-
              Market lifecycle events (created, activated, deactivated,
              close_date_updated, determined, settled,
              price_level_structure_updated)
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

                      - `price_level_structure_updated` - Market price level
                      structure changed
                    enumValues:
                      - created
                      - deactivated
                      - activated
                      - close_date_updated
                      - determined
                      - settled
                      - price_level_structure_updated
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
                  - name: price_ranges
                    type: array
                    description: >-
                      Optional - Emitted alongside price_level_structure (on
                      market creation and price_level_structure_updated events).
                      The valid price bands for the market, in fixed-point
                      dollars. Use this to determine valid order prices rather
                      than hardcoding a tick size.
                    required: false
                    properties:
                      - name: start
                        type: string
                        description: Starting price for this band, in dollars
                        required: true
                      - name: end
                        type: string
                        description: Ending price for this band, in dollars
                        required: true
                      - name: step
                        type: string
                        description: >-
                          Tick size (minimum price increment) within this band,
                          in dollars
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
              x-parser-schema-id: <anonymous-schema-152>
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
                market_ticker: &ref_3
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
                  x-parser-schema-id: <anonymous-schema-154>
                open_ts:
                  type: integer
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    created. Unix timestamp for when the market opened (in
                    seconds)
                  format: int64
                  x-parser-schema-id: <anonymous-schema-155>
                close_ts:
                  type: integer
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    created OR when the close date is updated. Unix timestamp
                    for when the market is scheduled to close (in seconds). Will
                    be updated in case of early determination markets
                  format: int64
                  x-parser-schema-id: <anonymous-schema-156>
                determination_ts:
                  type: integer
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    determined. Unix timestamp for when the market is determined
                    (in seconds)
                  format: int64
                  x-parser-schema-id: <anonymous-schema-157>
                settled_ts:
                  type: integer
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    settled. Unix timestamp for when the market is settled (in
                    seconds)
                  format: int64
                  x-parser-schema-id: <anonymous-schema-158>
                result:
                  type: string
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    determined. Result of the market
                  x-parser-schema-id: <anonymous-schema-159>
                settlement_value:
                  type: string
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    determined. Settlement value of the market in fixed-point
                    dollars (e.g. "0.5000")
                  x-rust-type: common::types::Price
                  x-rust-serialize-with: ws::dto::serde_money::serialize_option_price_dollars
                  x-parser-schema-id: <anonymous-schema-160>
                is_deactivated:
                  type: boolean
                  description: >-
                    Optional - This key will ONLY exist when the market is
                    paused/unpaused. Boolean flag to indicate if trading is
                    paused on an open market. This should only be interpreted
                    for an open market
                  x-parser-schema-id: <anonymous-schema-161>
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
                  description: >
                    Field to annotate which of the event type this event is for:

                    - `created` - Market created

                    - `activated` - Market activated

                    - `deactivated` - Market deactivated

                    - `close_date_updated` - Market close date updated

                    - `determined` - Market determined

                    - `settled` - Market settled

                    - `price_level_structure_updated` - Market price level
                    structure changed
                  enum:
                    - created
                    - deactivated
                    - activated
                    - close_date_updated
                    - determined
                    - settled
                    - price_level_structure_updated
                  x-parser-schema-id: <anonymous-schema-175>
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
                price_ranges:
                  type: array
                  description: >-
                    Optional - Emitted alongside price_level_structure (on
                    market creation and price_level_structure_updated events).
                    The valid price bands for the market, in fixed-point
                    dollars. Use this to determine valid order prices rather
                    than hardcoding a tick size.
                  items:
                    type: object
                    required:
                      - start
                      - end
                      - step
                    properties:
                      start:
                        type: string
                        description: Starting price for this band, in dollars
                        x-rust-type: common::types::Price
                        x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                        x-parser-schema-id: <anonymous-schema-178>
                      end:
                        type: string
                        description: Ending price for this band, in dollars
                        x-rust-type: common::types::Price
                        x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                        x-parser-schema-id: <anonymous-schema-179>
                      step:
                        type: string
                        description: >-
                          Tick size (minimum price increment) within this band,
                          in dollars
                        x-rust-type: common::types::Price
                        x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                        x-parser-schema-id: <anonymous-schema-180>
                    x-parser-schema-id: <anonymous-schema-177>
                  x-parser-schema-id: <anonymous-schema-176>
              x-parser-schema-id: <anonymous-schema-153>
            sending_ts_ms: &ref_4
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: marketLifecycleV2Payload
        title: Market Lifecycle V2
        description: >-
          Market lifecycle events (created, activated, deactivated,
          close_date_updated, determined, settled,
          price_level_structure_updated)
        example: |-
          {
            "type": "market_lifecycle_v2",
            "sending_ts_ms": 1669149841234,
            "sid": 13,
            "seq": 3,
            "msg": {
              "market_ticker": "INXD-23SEP14-B4487",
              "exchange_index": 0,
              "open_ts": 1694635200,
              "close_ts": 1694721600,
              "additional_metadata": {
                "name": "S&P 500 daily return on Sep 14",
                "title": "S&P 500 closes up by 0.02% or more",
                "yes_sub_title": "S&P 500 closes up 0.02%+",
                "no_sub_title": "S&P 500 closes up <0.02%",
                "rules_primary": "The S&P 500 index level at 4:00 PM ET...",
                "rules_secondary": "",
                "can_close_early": true,
                "event_ticker": "INXD-23SEP14",
                "expected_expiration_ts": 1694721600,
                "strike_type": "greater",
                "floor_strike": 4487
              },
              "event_type": "created",
              "price_level_structure": "linear_cent"
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: marketLifecycleV2
      - &ref_14
        id: marketMetadataUpdated
        contentType: application/json
        payload:
          - name: Market Metadata Updated
            description: Updated strike information or yes subtitle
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
                description: >-
                  Sequential number that should be checked if you want to
                  guarantee you received all the messages. Used for
                  snapshot/delta consistency
                required: true
              - name: msg
                type: object
                required: true
                properties:
                  - name: event_type
                    type: string
                    description: metadata_updated
                    required: true
                  - name: market_ticker
                    type: string
                    description: Unique market identifier
                    examples: *ref_0
                    required: true
                  - name: strike_type
                    type: string
                    description: >-
                      Optional - This key will ONLY exist for metadata_updated
                      events. Determines how floor_strike / cap_strike are
                      interpreted (e.g. "between" uses both, "greater" uses
                      floor_strike only, "less" uses cap_strike only)
                    required: false
                  - name: floor_strike
                    type: number
                    description: >-
                      Optional - This key will ONLY exist for metadata_updated
                      events. The floor (lower bound) strike value for the
                      market
                    required: false
                  - name: cap_strike
                    type: number
                    description: >-
                      Optional - This key will ONLY exist for metadata_updated
                      events. The cap (upper bound) strike value for the market
                    required: false
                  - name: custom_strike
                    type: object
                    description: >-
                      Optional - This key will ONLY exist for metadata_updated
                      events with a custom or structured strike type
                    required: false
                  - name: yes_sub_title
                    type: string
                    description: >-
                      Optional - This key will ONLY exist for metadata_updated
                      events. The updated yes subtitle for the market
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
              const: market_lifecycle_v2
              x-parser-schema-id: <anonymous-schema-181>
            sid: *ref_1
            seq: *ref_2
            msg:
              type: object
              required:
                - event_type
                - market_ticker
              properties:
                event_type:
                  type: string
                  const: metadata_updated
                  x-parser-schema-id: <anonymous-schema-183>
                market_ticker: *ref_3
                strike_type:
                  type: string
                  description: >-
                    Optional - This key will ONLY exist for metadata_updated
                    events. Determines how floor_strike / cap_strike are
                    interpreted (e.g. "between" uses both, "greater" uses
                    floor_strike only, "less" uses cap_strike only)
                  x-parser-schema-id: <anonymous-schema-184>
                floor_strike:
                  type: number
                  description: >-
                    Optional - This key will ONLY exist for metadata_updated
                    events. The floor (lower bound) strike value for the market
                  x-rust-type: crate::wire::JsonNumber
                  x-parser-schema-id: <anonymous-schema-185>
                cap_strike:
                  type: number
                  description: >-
                    Optional - This key will ONLY exist for metadata_updated
                    events. The cap (upper bound) strike value for the market
                  x-rust-type: crate::wire::JsonNumber
                  x-parser-schema-id: <anonymous-schema-186>
                custom_strike:
                  type: object
                  description: >-
                    Optional - This key will ONLY exist for metadata_updated
                    events with a custom or structured strike type
                  x-parser-schema-id: <anonymous-schema-187>
                yes_sub_title:
                  type: string
                  description: >-
                    Optional - This key will ONLY exist for metadata_updated
                    events. The updated yes subtitle for the market
                  x-parser-schema-id: <anonymous-schema-188>
              x-parser-schema-id: <anonymous-schema-182>
            sending_ts_ms: *ref_4
          x-parser-schema-id: marketMetadataUpdatedPayload
        title: Market Metadata Updated
        description: Updated strike information or yes subtitle
        example: |-
          {
            "type": "market_lifecycle_v2",
            "sending_ts_ms": 1669149841234,
            "sid": 13,
            "seq": 5,
            "msg": {
              "event_type": "metadata_updated",
              "market_ticker": "KXBTC-25APR30-T0915-B95000",
              "strike_type": "between",
              "floor_strike": 95000,
              "cap_strike": 95250
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: marketMetadataUpdated
    bindings: []
    extensions: &ref_5
      - id: x-parser-unique-object-id
        value: market_lifecycle_v2
  - &ref_9
    id: receiveEventLifecycle
    title: Event Lifecycle
    description: Receive event creation notifications
    type: send
    messages:
      - &ref_15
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
            sending_ts_ms: *ref_4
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
    extensions: *ref_5
  - &ref_10
    id: receiveMilestoneUpdated
    title: Milestone Updated
    description: Receive updates to the metadata of an existing milestone
    type: send
    messages:
      - &ref_16
        id: milestoneUpdated
        contentType: application/json
        payload:
          - name: Milestone Updated
            description: A public field on an existing milestone changed
            type: object
            properties:
              - name: type
                type: string
                description: milestone_updated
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
                  - name: milestone_id
                    type: string
                    description: ID used by Get Milestone
                    required: true
                  - name: last_updated_ts_us
                    type: integer
                    description: >-
                      The milestone's last_updated_ts at this update, in Unix
                      microseconds
                    required: true
                  - name: milestone
                    type: object
                    description: >-
                      The complete public Milestone object from GET
                      /milestones/{milestone_id} at this revision.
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
              const: milestone_updated
              x-parser-schema-id: <anonymous-schema-199>
            sid: *ref_1
            seq: *ref_2
            msg:
              type: object
              required:
                - milestone_id
                - last_updated_ts_us
                - milestone
              properties:
                milestone_id:
                  type: string
                  description: ID used by Get Milestone
                  x-parser-schema-id: <anonymous-schema-201>
                last_updated_ts_us:
                  type: integer
                  format: int64
                  description: >-
                    The milestone's last_updated_ts at this update, in Unix
                    microseconds
                  x-parser-schema-id: <anonymous-schema-202>
                milestone:
                  type: object
                  description: >-
                    The complete public Milestone object from GET
                    /milestones/{milestone_id} at this revision.
                  x-parser-schema-id: <anonymous-schema-203>
              x-parser-schema-id: <anonymous-schema-200>
            sending_ts_ms: *ref_4
          x-parser-schema-id: milestoneUpdatedPayload
        title: Milestone Updated
        description: A public field on an existing milestone changed
        example: |-
          {
            "type": "milestone_updated",
            "sending_ts_ms": 1796140552692,
            "sid": 5,
            "seq": 11,
            "msg": {
              "milestone_id": "39e357c5-c153-5faf-89a2-59d1bb1edd72",
              "last_updated_ts_us": 1796140552100001,
              "milestone": {
                "id": "39e357c5-c153-5faf-89a2-59d1bb1edd72",
                "category": "Sports",
                "type": "football_game",
                "start_date": "2026-12-05T18:00:00Z",
                "related_event_tickers": [
                  "KXNCAAFGAME-26DEC05TTUTAH"
                ],
                "primary_event_tickers": [
                  "KXNCAAFGAME-26DEC05TTUTAH"
                ],
                "title": "Texas Tech at Utah",
                "notification_message": "Game starts soon",
                "details": {
                  "home_team_id": "721c6368-9a6a-47f1-8fdb-302f25594b6e",
                  "away_team_id": "8c2bb3a9-6c76-47f6-8ccb-eef514f2d166"
                },
                "source_ids": {},
                "last_updated_ts": "2026-12-01T15:55:52.100001Z"
              }
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: milestoneUpdated
    bindings: []
    extensions: *ref_5
  - &ref_11
    id: receiveEventFeeUpdate
    title: Event Fee Override Update
    description: Receive notifications when an event-level fee override is set or cleared
    type: send
    messages:
      - &ref_17
        id: eventFeeUpdate
        contentType: application/json
        payload:
          - name: Event Fee Override Update
            description: Emitted when an event-level fee override is set or cleared
            type: object
            properties:
              - name: type
                type: string
                description: event_fee_update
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
                    description: Unique identifier for the event
                    required: true
                  - name: fee_type_override
                    type: &ref_6
                      - string
                      - 'null'
                    description: >-
                      Event fee type override. `null` when the override has been
                      cleared.
                    enumValues:
                      - quadratic
                      - quadratic_with_maker_fees
                      - quadratic_with_combo_maker_fees
                      - flat
                      - margin_market_maker_program_fees
                    required: true
                  - name: fee_multiplier_override
                    type: &ref_7
                      - number
                      - 'null'
                    description: >-
                      Event fee multiplier override. `null` when the override
                      has been cleared.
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
              const: event_fee_update
              x-parser-schema-id: <anonymous-schema-204>
            sid: *ref_1
            seq: *ref_2
            msg:
              type: object
              required:
                - event_ticker
                - fee_type_override
                - fee_multiplier_override
              properties:
                event_ticker:
                  type: string
                  description: Unique identifier for the event
                  x-parser-schema-id: <anonymous-schema-206>
                fee_type_override:
                  type: *ref_6
                  enum:
                    - quadratic
                    - quadratic_with_maker_fees
                    - quadratic_with_combo_maker_fees
                    - flat
                    - margin_market_maker_program_fees
                    - null
                  description: >-
                    Event fee type override. `null` when the override has been
                    cleared.
                  x-parser-schema-id: <anonymous-schema-207>
                fee_multiplier_override:
                  type: *ref_7
                  description: >-
                    Event fee multiplier override. `null` when the override has
                    been cleared.
                  x-rust-type: crate::wire::JsonNumber
                  x-parser-schema-id: <anonymous-schema-208>
              x-parser-schema-id: <anonymous-schema-205>
            sending_ts_ms: *ref_4
          x-parser-schema-id: eventFeeUpdatePayload
        title: Event Fee Override Update
        description: Emitted when an event-level fee override is set or cleared
        example: |-
          {
            "type": "event_fee_update",
            "sending_ts_ms": 1669149841234,
            "sid": 5,
            "seq": 9,
            "msg": {
              "event_ticker": "KXBTCD-26MAY2018",
              "fee_type_override": "quadratic",
              "fee_multiplier_override": 1
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: eventFeeUpdate
    bindings: []
    extensions: *ref_5
  - &ref_12
    id: receiveEventFinalized
    title: Event Finalized
    description: Receive a notification when every market in an event has settled
    type: send
    messages:
      - &ref_18
        id: eventFinalized
        contentType: application/json
        payload:
          - name: Event Finalized
            description: Emitted once every market in an event has settled
            type: object
            properties:
              - name: type
                type: string
                description: event_finalized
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
                    description: Unique identifier for the event
                    required: true
                  - name: finalized_ts
                    type: integer
                    description: >-
                      Unix timestamp for when the event's last market settled
                      (in seconds). Equal to the `settled_ts` of that market's
                      `settled` message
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
              const: event_finalized
              x-parser-schema-id: <anonymous-schema-209>
            sid: *ref_1
            seq: *ref_2
            msg:
              type: object
              required:
                - event_ticker
                - finalized_ts
              properties:
                event_ticker:
                  type: string
                  description: Unique identifier for the event
                  x-parser-schema-id: <anonymous-schema-211>
                finalized_ts:
                  type: integer
                  description: >-
                    Unix timestamp for when the event's last market settled (in
                    seconds). Equal to the `settled_ts` of that market's
                    `settled` message
                  format: int64
                  x-parser-schema-id: <anonymous-schema-212>
              x-parser-schema-id: <anonymous-schema-210>
            sending_ts_ms: *ref_4
          x-parser-schema-id: eventFinalizedPayload
        title: Event Finalized
        description: Emitted once every market in an event has settled
        example: |-
          {
            "type": "event_finalized",
            "sending_ts_ms": 1669149841234,
            "sid": 5,
            "seq": 11,
            "msg": {
              "event_ticker": "KXBTCD-26MAY2018",
              "finalized_ts": 1669149841
            }
          }
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: eventFinalized
    bindings: []
    extensions: *ref_5
sendOperations: []
receiveOperations:
  - *ref_8
  - *ref_9
  - *ref_10
  - *ref_11
  - *ref_12
sendMessages: []
receiveMessages:
  - *ref_13
  - *ref_14
  - *ref_15
  - *ref_16
  - *ref_17
  - *ref_18
extensions:
  - id: x-parser-unique-object-id
    value: market_lifecycle_v2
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