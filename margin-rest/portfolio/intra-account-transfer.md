---
url: https://docs.kalshi.com/margin-rest/portfolio/intra-account-transfer
lastmod: 2026-12-30T15:39:00.438Z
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

# Intra Account Transfer

> Endpoint for transferring funds between your Predictions and Perps accounts. Eligible self-clearing members can transfer whole cents between Predictions shard 0 and their USD futures settlement balance. Use the primary account on both sides and specify the amount in centicents, in multiples of 100. Transfers out of the margin balance are refused with HTTP 403 and error code `permission_denied` (details: `margin withdrawals are temporarily disabled during settlement and funding`) from shortly before each scheduled settlement or funding run until that run has been processed, and around a cash corporate action: from shortly before its scheduled execution time, including while it is still awaiting approval, until it has been processed and the obligations it creates are no longer outstanding. The details text is the same in each case. Retry with a backoff until the transfer is accepted.



## OpenAPI

````yaml /perps_openapi.yaml post /portfolio/intra_exchange_instance_transfer
openapi: 3.0.0
info:
  title: Kalshi Trade API Manual Endpoints
  version: 0.0.1
  description: >-
    Manually defined OpenAPI spec for endpoints being migrated to spec-first
    approach
servers:
  - url: https://external-api.kalshi.com/trade-api/v2
    description: >-
      Production trading (POST, PUT, DELETE). For GET, use
      https://external-api-read.kalshi.com/trade-api/v2
  - url: https://external-api.demo.kalshi.co/trade-api/v2
    description: >-
      Demo trading (POST, PUT, DELETE). For GET, use
      https://external-api-read.demo.kalshi.co/trade-api/v2
  - url: https://api.elections.kalshi.com/trade-api/v2
    description: Production reads and writes
  - url: https://demo-api.kalshi.co/trade-api/v2
    description: Demo reads and writes
security: []
tags:
  - name: account
    description: Account information endpoints
  - name: fcm
    description: FCM member specific endpoints
  - name: exchange
    description: Exchange status and information endpoints
  - name: market
    description: Market data endpoints
  - name: orders
    description: Order management endpoints
  - name: order-groups
    description: Order group management endpoints
  - name: portfolio
    description: Portfolio and balance information endpoints
  - name: risk
    description: Margin risk metrics, parameters, and limits
  - name: funding
    description: Funding rates and payment history
  - name: fees
    description: Margin fee schedule
  - name: exit-triggers
    description: Stop-loss, take-profit, and trailing-stop triggers on margin positions
paths:
  /portfolio/intra_exchange_instance_transfer:
    post:
      tags:
        - portfolio
      summary: Intra Account Transfer
      description: >-
        Endpoint for transferring funds between your Predictions and Perps
        accounts. Eligible self-clearing members can transfer whole cents
        between Predictions shard 0 and their USD futures settlement balance.
        Use the primary account on both sides and specify the amount in
        centicents, in multiples of 100. Transfers out of the margin balance are
        refused with HTTP 403 and error code `permission_denied` (details:
        `margin withdrawals are temporarily disabled during settlement and
        funding`) from shortly before each scheduled settlement or funding run
        until that run has been processed, and around a cash corporate action:
        from shortly before its scheduled execution time, including while it is
        still awaiting approval, until it has been processed and the obligations
        it creates are no longer outstanding. The details text is the same in
        each case. Retry with a backoff until the transfer is accepted.
      operationId: IntraExchangeInstanceTransfer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/IntraExchangeInstanceTransferRequest'
      responses:
        '200':
          description: Transfer request accepted. The transfer is processed asynchronously.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/IntraExchangeInstanceTransferResponse'
        '400':
          $ref: '#/components/responses/BadRequestError'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
        '403':
          $ref: '#/components/responses/ForbiddenError'
        '409':
          $ref: '#/components/responses/ConflictError'
        '500':
          $ref: '#/components/responses/InternalServerError'
      security:
        - kalshiAccessKey: []
          kalshiAccessSignature: []
          kalshiAccessTimestamp: []
components:
  schemas:
    IntraExchangeInstanceTransferRequest:
      type: object
      required:
        - source
        - destination
        - amount
      properties:
        client_transfer_id:
          type: string
          format: uuid
          description: >
            Client ID for duplicate prevention. Reuse only to retry the same
            request: if a transfer from the same source exchange instance and
            shard was already accepted with this ID, the request returns 409 and
            creates no new transfer. The returned transfer_id is always
            generated by Kalshi.

            Only supported for primary accounts. Transfers involving numbered
            subaccounts reject this field. If omitted, each request creates a
            new transfer.
        source:
          $ref: '#/components/schemas/ExchangeInstance'
          description: The source exchange instance
        destination:
          $ref: '#/components/schemas/ExchangeInstance'
          description: The destination exchange instance
        amount:
          type: integer
          format: int64
          description: >-
            The amount to transfer in centicents (1/100 of a cent, so 10000 is
            $1.00). Must be positive.
        source_exchange_shard:
          type: integer
          minimum: 0
          maximum: 100
          default: 0
          x-go-type-skip-optional-pointer: true
          description: >-
            Predictions exchange shard of the source when source is
            event_contract. Leave unset (0) for Perps.
          x-oapi-codegen-extra-tags:
            validate: gte=0,lte=100
        destination_exchange_shard:
          type: integer
          minimum: 0
          maximum: 100
          default: 0
          x-go-type-skip-optional-pointer: true
          description: >-
            Predictions exchange shard of the destination when destination is
            event_contract. Leave unset (0) for Perps.
          x-oapi-codegen-extra-tags:
            validate: gte=0,lte=100
        source_subaccount:
          type: integer
          default: 0
          x-go-type-skip-optional-pointer: true
          description: >-
            Source subaccount number (default 0 for the primary account). Only
            supported for event contract to event contract transfers.
          x-oapi-codegen-extra-tags:
            validate: gte=0
        destination_subaccount:
          type: integer
          default: 0
          x-go-type-skip-optional-pointer: true
          description: >-
            Destination subaccount number (default 0 for the primary account).
            Only supported for event contract to event contract transfers.
          x-oapi-codegen-extra-tags:
            validate: gte=0
    IntraExchangeInstanceTransferResponse:
      type: object
      required:
        - transfer_id
      properties:
        transfer_id:
          type: string
          description: The ID of the transfer that was created
    ExchangeInstance:
      type: string
      enum:
        - event_contract
        - margined
      description: The exchange instance type
    ErrorResponse:
      type: object
      properties:
        code:
          type: string
          description: Error code
        message:
          type: string
          description: Human-readable error message
        details:
          type: string
          description: Additional details about the error, if available
  responses:
    BadRequestError:
      description: Bad request - invalid input
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    UnauthorizedError:
      description: Unauthorized - authentication required
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    ForbiddenError:
      description: Forbidden - insufficient permissions
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    ConflictError:
      description: Conflict - resource already exists or cannot be modified
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
  securitySchemes:
    kalshiAccessKey:
      type: apiKey
      in: header
      name: KALSHI-ACCESS-KEY
      description: Your API key ID
    kalshiAccessSignature:
      type: apiKey
      in: header
      name: KALSHI-ACCESS-SIGNATURE
      description: >-
        Base64 signature of the pre-sign text (timestamp + method + path) made
        with the API key's algorithm - RSA-PSS with SHA-256 for RSA keys,
        Ed25519 for Ed25519 keys
    kalshiAccessTimestamp:
      type: apiKey
      in: header
      name: KALSHI-ACCESS-TIMESTAMP
      description: Request timestamp in milliseconds

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.