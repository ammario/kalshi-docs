---
url: https://docs.kalshi.com/fix/error-handling
lastmod: 2026-12-08T23:31:50.648Z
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

# Error Handling

> Understanding and handling errors in the FIX protocol

## Overview

Kalshi FIX API uses standard FIX error messages with additional detail in the Text field. Errors fall into two categories:

* **Session-level errors**: Protocol violations, handled with Reject (35=3)
* **Business-level errors**: Application logic issues, handled with BusinessMessageReject (35=j) or specific rejection messages

A rejected Logon is returned as Logout (`35=5`), except that a Logon whose SendingTime is outside the allowed window can close the connection with no response (see [SendingTime Rejected](#sendingtime-rejected)). See [Reconnecting](https://docs.kalshi.com/fix/authentication.md#reconnecting) for retry guidance.

## Error Message Types

### Reject (35=3)

Used for session-level protocol violations.

| Tag | Name | Description | Required |
| - | - | - | - |
| 45 | RefSeqNum | Sequence number of rejected message | Yes |
| 58 | Text | Human-readable error description | No |
| 371 | RefTagID | Tag that caused the rejection | No |
| 372 | RefMsgType | Message type being rejected | No |
| 373 | SessionRejectReason | Rejection reason code | No |

#### Session Reject Reasons (373)

| Code | Reason | Description |
| - | - | - |
| 0 | Invalid tag number | Unknown tag in message |
| 1 | Required tag missing | Mandatory field not present |
| 2 | Tag not defined for message | Tag not valid for this message type |
| 3 | Undefined tag | Tag number not in FIX specification |
| 4 | Tag without value | Empty tag value |
| 5 | Incorrect value | Invalid value for tag |
| 6 | Incorrect data format | Wrong data type |
| 7 | Decryption problem | Security issue |
| 8 | Signature problem | Authentication failure |
| 9 | CompID problem | SenderCompID/TargetCompID issue |
| 10 | SendingTime accuracy | SendingTime must be within 120 seconds of server time |
| 11 | Invalid MsgType | Unknown message type |

### BusinessMessageReject (35=j)

Used for application-level business logic errors.

| Tag | Name | Description | Required |
| - | - | - | - |
| 45 | RefSeqNum | Sequence number of rejected message | Yes |
| 58 | Text | Human-readable error description | No |
| 372 | RefMsgType | Message type being rejected | Yes |
| 379 | BusinessRejectRefID | Business ID from rejected message | No |
| 380 | BusinessRejectReason | Business rejection reason code | Yes |

#### Business Reject Reasons (380)

| Code | Reason | Description |
| - | - | - |
| 0 | Other | See Text field for details |
| 1 | Unknown ID | Referenced ID not found |
| 2 | Unknown Security | Invalid symbol |
| 3 | Unsupported Message Type | Message type not implemented |
| 4 | Application not available | System temporarily unavailable. `Text<58>` is `Service busy, please retry` while a gateway is shutting down: the message was not applied, so reconnect if disconnected and resend. |
| 5 | Conditionally required field missing | Context-specific field missing |
| 6 | Not authorized | User or API key is not authorized for the requested action |
| 8 | Rate limit exceeded | Request was rejected by FIX rate limits |

## Order-Specific Rejections

### Order Reject Reasons (103)

In ExecutionReport (35=8) with ExecType=Rejected:

| Code | Reason | Common Causes |
| - | - | - |
| 1 | Unknown symbol | Invalid market ticker |
| 2 | Exchange closed | Trading pause or exchange pause |
| 3 | Order exceeds limit | Position or order size limit, insufficient balance |
| 4 | Too late to enter | Market is closed, inactive, or settled |
| 6 | Duplicate order | ClOrdID already used |
| 8 | Stale order | Timestamp or RFQ quote was expired |
| 11 | Unsupported order characteristic | Invalid order parameters, [field validation rejects](https://docs.kalshi.com/fix/order-entry.md#field-validation-rejects) (`Text<58>` = `TAG <n>`) |
| 13 | Incorrect quantity | Invalid order size |
| 15 | Unknown account | Subaccount or sub-trader does not exist, or the account is not funded on the market's exchange index (`INSUFFICIENT_SHARD_BALANCE`) |
| 99 | Other | See Text field |

### Cancel Reject Reasons (102)

In OrderCancelReject (35=9):

| Code | Reason | Description |
| - | - | - |
| 0 | Too late to cancel | Market is closed, inactive, or settled |
| 1 | Unknown order | Order ID not found, order ID/side/ticker mismatch |
| 2 | Broker | Invalid amend quantity, or order already fully filled |
| 6 | Duplicate ClOrdID | The request's ClOrdID is already in use |
| 18 | Invalid price increment | Replace would self-cross with another order belonging to the same trader |
| 99 | Other | See Text field |

The full list of `Text<58>` values and the reason code each one maps to is under Text Field Values in [Order Entry](https://docs.kalshi.com/fix/order-entry.md).

## Common Error Scenarios

**Example: Invalid Field Value**

**Scenario**: `AllocAccount<79>` outside 0-63 in NewOrderSingle

```fix theme={null}
// Sent
8=FIXT.1.1|35=D|11=123|38=10|79=99|...

// Response: Reject
8=FIXT.1.1|35=3|45=5|58=Incorrect data format for value|371=79|372=D|373=6|
```

**Example: Order Rejected by Exchange**

**Scenario**: Trading during maintenance

```fix theme={null}
// Sent
8=FIXT.1.1|35=D|11=456|38=10|55=HIGHNY-23DEC31|...

// Response: ExecutionReport (Rejected)
8=FIXT.1.1|35=8|11=456|150=8|39=8|58=EXCHANGE_PAUSED|103=2|...
```

> [!NOTE]
>
> Order-entry failures returned by the exchange are sent as ExecutionReport (35=8) with ExecType=Rejected, not as BusinessMessageReject. BusinessMessageReject (35=j) is used for application-layer failures before normal exchange rejection handling, such as rate limiting or listener-session restrictions.

**Example: Insufficient Balance**

```fix theme={null}
// Response: ExecutionReport
8=FIXT.1.1|35=8|11=789|150=8|39=8|58=INSUFFICIENT_BALANCE|103=3|...
```

## Troubleshooting

### MsgSeqNum Too High on Logon

**Symptom**: Logon fails or the server sends a ResendRequest for messages the client doesn't have.

**Cause**: The client is sending a `MsgSeqNum` higher than what the server last saw. This typically happens when the client's local sequence store persists across sessions but the server has reset (e.g. after maintenance or a prior `ResetSeqNumFlag=Y` logon).

**Fix**:

* **KalshiNR, KalshiDC, KalshiRFQ, KalshiMD**: Set `ResetSeqNumFlag<141>=Y` on every Logon and start at `MsgSeqNum<34>=1`. These sessions keep no sequence state between connections, so the server always expects 1.
* **KalshiRT, KalshiPT**: If you don't need to recover missed messages, set `ResetSeqNumFlag<141>=Y` to reset both sides to 1. If you do need retransmission continuity, ensure your local sequence store matches the server's state.

If using QuickFIX, set `ResetOnLogon=Y` in your session config for non-retransmission sessions.

### SendingTime Rejected

**Symptom**: On an established session, Reject (35=3) with `SessionRejectReason<373>=10`, followed by a Logout (35=5). At Logon, the connection can instead close with no Reject or Logout.

**Cause**: The client's clock is 120 seconds or more off from the server. Sync your system clock via NTP.

### Duplicate Session (already exists)

**Symptom**: Logout (35=5) immediately after Logon with `Text<58>="already exists"`.

**Cause**: Another FIX connection is already active with the same API key. Only one connection is allowed per API key. This can also occur if a previous connection was not cleanly closed and the server hasn't yet detected the disconnect.

**Fix**: Ensure the previous session is fully disconnected before reconnecting. If the prior connection was lost unexpectedly, the server normally detects it at its idle timeout (twice your `HeartbeatInt`, so about 60 seconds with `HeartbeatInt=30`) and then releases the key. That is not an upper bound: if the server could not release the old session itself, for example after a server-side failure, the key stays held until that session expires, which can take up to eight times your `HeartbeatInt` (twice with cancel-on-disconnect), plus a short cleanup delay. If Logon is still rejected with `already exists`, retry with backoff until it is accepted. Use separate API keys for concurrent connections.

### Logon Signature Rejected

**Symptom**: Logout immediately after Logon with a signature error.

**Cause**: The `SendingTime` used in the pre-hash string doesn't match the `SendingTime<52>` in the actual Logon message. If using a FIX library, the library may auto-populate `SendingTime`. Use that exact value when computing the signature, not a separately generated timestamp.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.