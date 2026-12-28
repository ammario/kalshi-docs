---
url: https://docs.kalshi.com/getting_started/api_environments
lastmod: 2026-12-28T03:14:02.600Z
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

# API Environments and Endpoints

> REST and WebSocket base URLs for production and demo

Kalshi provides separate production and demo environments. Credentials are not shared between environments, so demo API keys only work against demo endpoints and production API keys only work against production endpoints.

## REST API

> [!WARNING]
>
> **Breaking change.** If you send REST `GET` requests to either trading host,
> move them to the corresponding read host below before the cutoff.
>
> * **Demo** — `external-api.demo.kalshi.co` stops accepting `GET` requests on **December 28, 2026**.
> * **Production** — The public endpoint `external-api.kalshi.com` stops accepting `GET` requests on **Thursday, January 14, 2027 at 3:00 AM ET**, when [scheduled maintenance](https://docs.kalshi.com/getting_started/maintenance_and_pauses.md#scheduled-maintenance) starts. This migration includes [PrivateLink](#private-connectivity).
>
> **No code change is needed** if you already use the read host, a shared host,
> or only WebSockets. The [Python and TypeScript SDKs](#python-and-typescript-sdks)
> route reads automatically for standard Kalshi URLs starting with 3.42.0.
> Make sure the SDK can reach the read host over HTTPS.

Predictions and Margin use the same hosts. The read host serves both
public market data and authenticated account reads.

| Environment | Read host (`GET`) | Trading host (`POST`, `PUT`, `DELETE`) |
| - | - | - |
| Production | `https://external-api-read.kalshi.com/trade-api/v2` | `https://external-api.kalshi.com/trade-api/v2` |
| Demo | `https://external-api-read.demo.kalshi.co/trade-api/v2` | `https://external-api.demo.kalshi.co/trade-api/v2` |

**Shared hosts** accept both reads and writes at a single base URL.

* **Production** — `https://api.elections.kalshi.com/trade-api/v2`
* **Demo** — `https://demo-api.kalshi.co/trade-api/v2`

The shared production host routes requests through Amazon CloudFront. If your
client runs in the same AWS Region as Kalshi, this may add latency compared
with the dedicated hosts.

### Examples

| Request | Host |
| - | - |
| `GET /markets`, `GET /events`, `GET /markets/{ticker}/orderbook` | Read |
| `GET /portfolio/orders/{order_id}`, `GET /portfolio/fills`, `GET /portfolio/balance` | Read |
| `GET /margin/positions`, `GET /margin/risk`, `GET /account/limits` | Read |
| `POST /portfolio/events/orders` | Trading |
| `DELETE /portfolio/events/orders/{order_id}` | Trading |

Change only the hostname. Keep the path, including `/trade-api/v2` and any
`/margin` prefix, and the query parameters. Account reads still require
authentication and the same permissions. See [request signing](#request-signing).

**Generating your own client?** The OpenAPI spec lists the production trading
host as the default server. If your client sends `GET` requests there, they
will fail after the cutoff. Configure separate read and trading hosts or use
a shared host. Allow outbound HTTPS to each host you use.

If a `GET` returns `410 Gone` with error code `read_endpoint_moved`, send it
to the read host. If the read host returns `429`, retry there with
[exponential backoff](https://docs.kalshi.com/getting_started/rate_limits.md#when-you-hit-the-limit).

### Python and TypeScript SDKs

#### One client (SDK 3.42.0 and later)

Configure the trading URL for your environment. The [SDK](https://docs.kalshi.com/sdks/overview.md#packages)
sends all `GET` requests to the dedicated read host, even when you configure a
shared Kalshi URL. Allow outbound HTTPS to the read host as well as your
configured host. Custom base URLs keep their configured destination.

```python Python theme={null}
from kalshi_python_sync import Configuration, KalshiClient

config = Configuration(host="https://external-api.demo.kalshi.co/trade-api/v2")
with KalshiClient(config) as client:
    status = client.get_exchange_status()
```

```typescript TypeScript theme={null}
import { Configuration, ExchangeApi } from "kalshi-typescript";

const config = new Configuration({
  basePath: "https://external-api.demo.kalshi.co/trade-api/v2",
});
const status = await new ExchangeApi(config).getExchangeStatus();
```

#### Separate clients (SDK 3.41.0 and earlier)

Upgrade to 3.42.0 or later for automatic routing. If you stay on an earlier
version and use the dedicated hosts, keep your trading client for writes and
create a separate client for all `GET` requests, including account reads.
These examples check the Demo exchange status without authentication.

```python Python theme={null}
from kalshi_python_sync import Configuration, KalshiClient

read_config = Configuration(host="https://external-api-read.demo.kalshi.co/trade-api/v2")
with KalshiClient(read_config) as reader:
    status = reader.get_exchange_status()
```

```typescript TypeScript theme={null}
import { Configuration, ExchangeApi } from "kalshi-typescript";

const readConfig = new Configuration({
  basePath: "https://external-api-read.demo.kalshi.co/trade-api/v2",
});
const status = await new ExchangeApi(readConfig).getExchangeStatus();
```

## WebSocket API

Use these WebSocket URLs for the Trade API:

| Environment | Recommended URL | Also supported |
| - | - | - |
| Production | `wss://external-api-ws.kalshi.com/trade-api/ws/v2` | `wss://api.elections.kalshi.com/trade-api/ws/v2` |
| Demo | `wss://external-api-ws.demo.kalshi.co/trade-api/ws/v2` | `wss://demo-api.kalshi.co/trade-api/ws/v2` |

### Fill and order updates

Dedicated user hosts deliver `fill` and `user_orders` updates with lower latency than the hosts above:

| Environment | Predictions | Margin |
| - | - | - |
| Production | `wss://user-ws.kalshi.com/trade-api/ws/v2` | `wss://margin-user-ws.kalshi.com/trade-api/ws/v2/margin` |
| Demo | `wss://user-ws.demo.kalshi.co/trade-api/ws/v2` | `wss://margin-user-ws.demo.kalshi.co/trade-api/ws/v2/margin` |

These hosts serve the `fill` and `user_orders` channels today, and more per-user channels will be added over time. Subscribing to any other channel returns error code 8 (`Unknown channel name`), so keep your other subscriptions on the hosts above. API key authentication, the signed path, and message formats are the same.

The earlier `warp-ws` and `margin-warp-ws` hosts are deprecated. They keep working and serve the same channels for now. Move to the user hosts above.

## External Feeds WebSocket

To request access to live eBattles scores for eSoccer and eBasketball, contact [Kalshi Support](mailto:support@kalshi.com).

> [!NOTE]
>
> External feeds are moving to dedicated hostnames. Existing feed URLs remain
> supported during the migration.

The dedicated feed endpoints are:

| Environment | External feeds URL |
| - | - |
| Production | `wss://external-feeds.kalshi.com/trade-api/v2/external-feeds` |
| Demo | `wss://external-feeds.demo.kalshi.co/trade-api/v2/external-feeds` |

Update your feed client's connection URL when the new endpoint is available.
Continue signing `GET /trade-api/v2/external-feeds` with the existing API-key
authentication. The path, channel entitlements, subscription messages, and
payloads do not change. The Trade API REST and standard WebSocket URLs above
are unaffected by this feed hostname change.

Server-to-server clients may omit `Origin`. Both the old and new feed Origins
are accepted during the migration window. If your client explicitly sets
`Origin` to the old feed hostname, update it along with your connection URL to
`https://external-feeds.kalshi.com` in production or
`https://external-feeds.demo.kalshi.co` in demo. This change does not require
browser clients to override their browser-managed `Origin` header.

## Private Connectivity

For participants requiring network-level isolation, Kalshi supports private connectivity to the REST and WebSocket APIs via [AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html). With PrivateLink, your API traffic is routed entirely within the AWS backbone and never traverses the public internet.

**If you use PrivateLink for REST**, set up and test a separate read endpoint,
then move your `GET` requests to it before **January 14, 2027 at 3:00 AM ET**.
Private DNS for `external-api.kalshi.com`
does not cover the read host. Members on the Premier tier or above can contact
[institutional@kalshi.com](mailto:institutional@kalshi.com) to provision endpoints
for their AWS account.

Use a separate interface endpoint for each production host you need.

| Traffic | Host |
| - | - |
| REST reads (`GET`) | `external-api-read.kalshi.com` |
| REST writes (`POST`, `PUT`, `DELETE`) | `external-api.kalshi.com` |
| WebSocket | `external-api-ws.kalshi.com` |

Connect to each endpoint's DNS name from within your VPC over TLS on port 443.
Use the matching hostname for both the TLS server name (SNI) and HTTP `Host` header.

Members on the Prime tier or above can also contact [institutional@kalshi.com](mailto:institutional@kalshi.com) to discuss VPC peering for production WebSocket connectivity from their AWS VPC.

## Request Signing

For API key authentication, sign the timestamp, HTTP method, and full path.
Exclude the hostname and query string. For example, a GET request to
`https://external-api-read.kalshi.com/trade-api/v2/portfolio/orders?limit=5`
uses the path `/trade-api/v2/portfolio/orders`.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.