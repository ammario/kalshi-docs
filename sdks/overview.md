---
url: https://docs.kalshi.com/sdks/overview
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

# Kalshi SDKs

> Official Python and TypeScript SDKs for the Kalshi API

Kalshi publishes Python and TypeScript SDKs to help you get started quickly.

**SDK versions 3.42.0 and later** automatically route `GET` requests to the
dedicated read host when you configure a standard Kalshi URL, including
a shared host. Allow outbound HTTPS to both your configured host and the
[read host for your environment](https://docs.kalshi.com/getting_started/api_environments.md#rest-api).
Custom base URLs keep their configured destination.

**SDK versions 3.41.0 and earlier** send reads and writes to the same host.
If you send reads to `external-api.demo.kalshi.co` or `external-api.kalshi.com`,
choose one of the options below before **December 28, 2026** in Demo or
**January 14, 2027 at 3:00 AM ET** in production.

* Upgrade to 3.42.0 or later for automatic routing.
* To stay on your current version, use [separate clients](https://docs.kalshi.com/getting_started/api_environments.md#python-and-typescript-sdks)
  or a shared host for both reads and writes (`demo-api.kalshi.co` in Demo
  or `api.elections.kalshi.com` in production).

> [!WARNING]
>
> SDKs are updated periodically and may lag the API. Active traders should treat the REST [OpenAPI specification](https://docs.kalshi.com/openapi.yaml) and WebSocket [AsyncAPI specification](https://docs.kalshi.com/asyncapi.yaml) as the source of truth. For production, we recommend generating your own client from those specs — or integrating directly — for full control over your implementation.

## Packages

> [card] [Python (sync)](https://pypi.org/project/kalshi_python_sync/)
>
> `pip install kalshi_python_sync`

> [card] [Python (async)](https://pypi.org/project/kalshi_python_async/)
>
> `pip install kalshi_python_async`

> [card] [TypeScript](https://www.npmjs.com/package/kalshi-typescript)
>
> `npm install kalshi-typescript`

> [!NOTE]
>
> The old `kalshi-python` package is deprecated — use `kalshi_python_sync` or `kalshi_python_async`.

SDK releases track the [OpenAPI specification](https://docs.kalshi.com/openapi.yaml) and are generally published Tuesday–Wednesday each week, ahead of the corresponding API changes; check the package pages and the [API Changelog](https://docs.kalshi.com/changelog.md) for updates. All SDKs authenticate with an API key and signed requests: RSA keys work with every SDK version,
Ed25519 keys need SDK 3.31.0 or later — see [API Keys](https://docs.kalshi.com/getting_started/api_keys.md) for setup.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.