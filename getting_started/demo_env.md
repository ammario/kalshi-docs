---
url: https://docs.kalshi.com/getting_started/demo_env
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

# Test In The Demo Environment

> Set up and test with Kalshi's demo environment

For testing purposes, Kalshi offers a *demo* environment with mock funds. You can access the Demo environment at [https://demo.kalshi.co/](https://demo.kalshi.co/). For safety, credentials are not shared between this environment and production.

> [!WARNING]
>
> The price and behavior of markets in the demo environment may not be reflective of those in real markets.

To set up a Kalshi Demo account, [follow this step-by-step tutorial](https://help.kalshi.com/en/articles/13823775-creating-and-using-a-demo-account).

Send Demo `GET` requests, including account reads, to the read host below.
Send orders, cancellations, and other writes to the trading host. Starting
**December 28, 2026**, the Demo trading host `external-api.demo.kalshi.co`
rejects REST `GET` requests. The same change applies in production starting
**January 14, 2027 at 3:00 AM ET**.

| Surface | Recommended demo endpoint | Also supported |
| - | - | - |
| REST reads (`GET`) | `https://external-api-read.demo.kalshi.co/trade-api/v2` | `https://demo-api.kalshi.co/trade-api/v2` |
| REST writes (`POST`, `PUT`, `DELETE`) | `https://external-api.demo.kalshi.co/trade-api/v2` | `https://demo-api.kalshi.co/trade-api/v2` |
| WebSocket API | `wss://external-api-ws.demo.kalshi.co/trade-api/ws/v2` | `wss://demo-api.kalshi.co/trade-api/ws/v2` |

For the full production and demo endpoint list, see [API Environments and Endpoints](https://docs.kalshi.com/getting_started/api_environments.md).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.