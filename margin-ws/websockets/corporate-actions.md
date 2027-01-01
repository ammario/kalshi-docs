---
url: https://docs.kalshi.com/margin-ws/websockets/corporate-actions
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

# Corporate Actions

> Sent when the exchange applies a stock split, final settlement or ticker change to a
margin market. Each message has a type and one matching terms object: `split`,
`final_settlement` or `ticker_change`. Cash corporate actions are not streamed.

Positions are not streamed over WebSocket, and an applied corporate action can change
positions and balances without a fill. Re-fetch them from `GET /trade-api/v2/margin/positions`
and `GET /trade-api/v2/margin/balance` after each message.

Requirements:
- market specification optional via `market_ticker` or `market_tickers`; filters follow ticker changes
- no snapshot on subscribe; `GET /trade-api/v2/margin/corporate_actions` lists upcoming and recent notices
- supports `update_subscription` with `add_markets` and `delete_markets`
- an empty market filter means all markets, so adding markets to a subscription created without a filter narrows it: after `add_markets`, or a repeated `subscribe` naming markets, it receives only those markets. Removing the last market with `delete_markets` removes the filter, and the subscription receives every market again




## AsyncAPI

````yaml perps_asyncapi.yaml corporate_actions
id: corporate_actions
title: Corporate Action Notices
description: >
  Sent when the exchange applies a stock split, final settlement or ticker
  change to a

  margin market. Each message has a type and one matching terms object: `split`,

  `final_settlement` or `ticker_change`. Cash corporate actions are not
  streamed.


  Positions are not streamed over WebSocket, and an applied corporate action can
  change

  positions and balances without a fill. Re-fetch them from `GET
  /trade-api/v2/margin/positions`

  and `GET /trade-api/v2/margin/balance` after each message.


  Requirements:

  - market specification optional via `market_ticker` or `market_tickers`;
  filters follow ticker changes

  - no snapshot on subscribe; `GET /trade-api/v2/margin/corporate_actions` lists
  upcoming and recent notices

  - supports `update_subscription` with `add_markets` and `delete_markets`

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
address: corporate_actions
parameters: []
bindings: []
operations:
  - &ref_0
    id: receiveCorporateActions
    title: Receive Corporate Action Notices
    type: send
    messages:
      - &ref_1
        id: corporateActionsDelta
        contentType: application/json
        payload:
          - name: Corporate Action Delta
            type: object
            properties:
              - name: type
                type: string
                description: corporate_actions_delta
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
                  - name: corporate_action
                    type: object
                    description: >-
                      A corporate action the exchange applied to a margin
                      market. Exactly one terms object matches type: split for
                      stock_split, final_settlement for final_settlement, or
                      ticker_change for ticker_change.
                    required: true
                    properties:
                      - name: id
                        type: string
                        description: >-
                          Corporate action id, matching `id` in `GET
                          /trade-api/v2/margin/corporate_actions`.
                        required: true
                      - name: market_id
                        type: string
                        description: Stable market UUID.
                        required: true
                      - name: market_ticker
                        type: string
                        description: Market ticker; the new ticker for ticker_change.
                        required: true
                      - name: type
                        type: string
                        description: >-
                          Corporate action type, identifying which terms object
                          is present.
                        enumValues:
                          - stock_split
                          - final_settlement
                          - ticker_change
                        required: true
                      - name: ts_ms
                        type: integer
                        description: >-
                          Unix timestamp in milliseconds when the exchange
                          published the action.
                        required: true
                      - name: split
                        type: object
                        description: Terms for stock_split. Omitted for other types.
                        required: false
                        properties:
                          - name: ratio_old
                            type: string
                            description: >-
                              Old-share component of the split ratio. A 4-for-1
                              split is ratio_new 4, ratio_old 1.
                            required: true
                          - name: ratio_new
                            type: string
                            description: New-share component of the split ratio.
                            required: true
                          - name: pre_split_mark_price
                            type: string
                            description: Mark price in US dollars before the split.
                            required: true
                          - name: post_split_mark_price
                            type: string
                            description: Mark price in US dollars after the split.
                            required: true
                      - name: final_settlement
                        type: object
                        description: Terms for final_settlement. Omitted for other types.
                        required: false
                        properties:
                          - name: settlement_price_per_contract
                            type: string
                            description: Final settlement price in US dollars per contract.
                            required: true
                      - name: ticker_change
                        type: object
                        description: Terms for ticker_change. Omitted for other types.
                        required: false
                        properties:
                          - name: old_ticker
                            type: string
                            description: Previous market ticker.
                            required: true
                          - name: new_ticker
                            type: string
                            description: New market ticker.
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
              const: corporate_actions_delta
              x-parser-schema-id: <anonymous-schema-57>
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
                - corporate_action
              properties:
                corporate_action:
                  type: object
                  description: >-
                    A corporate action the exchange applied to a margin market.
                    Exactly one terms object matches type: split for
                    stock_split, final_settlement for final_settlement, or
                    ticker_change for ticker_change.
                  required:
                    - id
                    - market_id
                    - market_ticker
                    - type
                    - ts_ms
                  properties:
                    id:
                      type: string
                      description: >-
                        Corporate action id, matching `id` in `GET
                        /trade-api/v2/margin/corporate_actions`.
                      x-parser-schema-id: <anonymous-schema-59>
                    market_id:
                      type: string
                      description: Stable market UUID.
                      x-parser-schema-id: <anonymous-schema-60>
                    market_ticker:
                      type: string
                      description: Market ticker; the new ticker for ticker_change.
                      x-parser-schema-id: <anonymous-schema-61>
                    type:
                      type: string
                      enum:
                        - stock_split
                        - final_settlement
                        - ticker_change
                      description: >-
                        Corporate action type, identifying which terms object is
                        present.
                      x-parser-schema-id: <anonymous-schema-62>
                    ts_ms:
                      type: integer
                      format: int64
                      description: >-
                        Unix timestamp in milliseconds when the exchange
                        published the action.
                      x-parser-schema-id: <anonymous-schema-63>
                    split:
                      type: object
                      description: Terms for stock_split. Omitted for other types.
                      required:
                        - ratio_old
                        - ratio_new
                        - pre_split_mark_price
                        - post_split_mark_price
                      properties:
                        ratio_old:
                          type: string
                          description: >-
                            Old-share component of the split ratio. A 4-for-1
                            split is ratio_new 4, ratio_old 1.
                          x-parser-schema-id: <anonymous-schema-64>
                        ratio_new:
                          type: string
                          description: New-share component of the split ratio.
                          x-parser-schema-id: <anonymous-schema-65>
                        pre_split_mark_price:
                          type: string
                          description: Mark price in US dollars before the split.
                          x-rust-type: common::types::Price
                          x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                          x-parser-schema-id: <anonymous-schema-66>
                        post_split_mark_price:
                          type: string
                          description: Mark price in US dollars after the split.
                          x-rust-type: common::types::Price
                          x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                          x-parser-schema-id: <anonymous-schema-67>
                      x-parser-schema-id: marginCorporateActionSplitTerms
                    final_settlement:
                      type: object
                      description: Terms for final_settlement. Omitted for other types.
                      required:
                        - settlement_price_per_contract
                      properties:
                        settlement_price_per_contract:
                          type: string
                          description: Final settlement price in US dollars per contract.
                          x-rust-type: common::types::Price
                          x-rust-serialize-with: ws::dto::serde_money::serialize_price_dollars
                          x-parser-schema-id: <anonymous-schema-68>
                      x-parser-schema-id: marginCorporateActionFinalSettlementTerms
                    ticker_change:
                      type: object
                      description: Terms for ticker_change. Omitted for other types.
                      required:
                        - old_ticker
                        - new_ticker
                      properties:
                        old_ticker:
                          type: string
                          description: Previous market ticker.
                          x-parser-schema-id: <anonymous-schema-69>
                        new_ticker:
                          type: string
                          description: New market ticker.
                          x-parser-schema-id: <anonymous-schema-70>
                      x-parser-schema-id: marginCorporateActionTickerChangeTerms
                  x-parser-schema-id: marginCorporateAction
              x-parser-schema-id: <anonymous-schema-58>
            sending_ts_ms:
              type: integer
              format: int64
              description: >-
                Unix timestamp in milliseconds when Kalshi queued this message
                at the network layer.
              x-parser-schema-id: sendingTimestampMs
          x-parser-schema-id: marginCorporateActionsDeltaPayload
        title: Corporate Action Delta
        example: No examples found
        bindings: []
        extensions:
          - id: x-parser-unique-object-id
            value: corporateActionsDelta
    bindings: []
    extensions:
      - id: x-parser-unique-object-id
        value: corporate_actions
sendOperations: []
receiveOperations:
  - *ref_0
sendMessages: []
receiveMessages:
  - *ref_1
extensions:
  - id: x-parser-unique-object-id
    value: corporate_actions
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