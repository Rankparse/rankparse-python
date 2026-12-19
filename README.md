# rankparse

Official Python SDK for the [RankParse](https://rankparse.com) SEO API.

RankParse gives you fast programmatic access to 60+ SEO endpoints — link graph backlinks, domain authority, tech stack, live page checks, Search Console, rank tracking, Data Wallet, and more.

## Install

```bash
pip install rankparse
```

Requires Python 3.9+ and installs `httpx` automatically.

## Quick start

**Sync:**

```python
from rankparse import RankParseClient

client = RankParseClient(api_key="rp_...")

result = client.domain_authority("github.com")
print(result["data"])
# {"domain": "github.com", "score": 94, "backlinks": 12400000, ...}
```

**Async:**

```python
import asyncio
from rankparse import AsyncRankParseClient

async def main():
    client = AsyncRankParseClient(api_key="rp_...")
    result = await client.domain_authority("github.com")
    print(result["data"])

asyncio.run(main())
```

**Context managers** (recommended for connection cleanup):

```python
with RankParseClient(api_key="rp_...") as client:
    da = client.domain_authority("example.com")
    bl = client.backlinks("example.com", limit=50)
```

```python
async with AsyncRankParseClient(api_key="rp_...") as client:
    da = await client.domain_authority("example.com")
```

## Error handling

```python
from rankparse import RankParseClient
from rankparse.errors import (
    AuthError,
    InsufficientCreditsError,
    NotFoundError,
    RateLimitError,
    APIError,
    RankParseError,
)

client = RankParseClient(api_key="rp_...")

try:
    result = client.backlinks("example.com")
except AuthError:
    print("Invalid API key")
except InsufficientCreditsError:
    print("Out of credits — buy more at rankparse.com/dashboard")
except RateLimitError:
    print("Rate limited — slow down")
except NotFoundError:
    print("Resource not found")
except APIError as e:
    print(f"API error {e.status}: {e}")
except RankParseError as e:
    print(f"Unexpected error: {e}")
```

All exceptions expose `.status` (HTTP status code) and `.code` (API error code string).

## Response envelope

Every response is a dict with this shape:

```json
{
  "data": [...],
  "credits_used": 20,
  "credits_remaining": 980,
  "domain": "example.com",
  "total": 1234,
  "limit": 100,
  "offset": 0
}
```

Fields `domain`, `url`, `total`, `limit`, and `offset` are only present when relevant.

## All methods

### Link graph

| Method | Description | Key params | Credits |
|---|---|---|---|
| `backlinks(domain)` | Inbound links to this domain | `limit`, `offset`, `sort`, `from_domain`, `link_type` | 20 |
| `referring_domains(domain)` | Unique domains linking to this domain | `limit`, `offset` | 20 |
| `outbound_links(domain)` | Links pointing out from this domain | `limit` | 20 |
| `anchor_text(domain)` | Anchor text distribution for inbound links | `limit` | 20 |
| `link_velocity(domain)` | Rate of link acquisition over time | — | 0 (v1 stub) |
| `new_links(domain)` | Recently acquired links | — | 0 (v1 stub) |
| `lost_links(domain)` | Recently lost links | — | 0 (v1 stub) |
| `link_intersect(domain_a, domain_b)` | Domains linking to both targets | `limit` | 50 |

### Domain intelligence

| Method | Description | Key params | Credits |
|---|---|---|---|
| `domain_authority(domain)` | DA score, backlink count, RDAP info, Tranco rank | — | 2 |
| `domain_rank(domain)` | Popularity rank | — | 20 |
| `domain_overlap(domains)` | Shared linking domains across a list | `limit` | 50 |
| `similar_domains(domain)` | Domains with similar link profiles | `limit` | 50 |
| `competitor_gap(domain, vs)` | Links pointing to competitor but not you | `limit` | 50 |
| `link_audit(domain)` | Toxic/spammy link signals | — | 80 |
| `site_explorer(domain)` | Full domain overview | `limit` | 100 |

### Page / site

| Method | Description | Key params | Credits |
|---|---|---|---|
| `page_seo(url)` | On-page SEO signals | — | 30 |
| `page_performance(url)` | Google PageSpeed Insights + Core Web Vitals | `strategy` | 30 |
| `tech_stack(domain)` | Technologies detected on the page | — | 20 |
| `site_platform(domain)` | The platform the site runs on (WordPress, Wix, Shopify, ...) plus commerce add-ons, from one live fetch | — | 10 |
| `site_health(domain)` | Crawl errors, redirect chains, status codes | — | 20 |
| `sitemap(domain)` | Sitemap URLs | — | 20 |
| `crawl_history(domain)` | Crawl timestamps and HTTP status history | `limit`, `offset` | 20 |
| `schema_markup(url)` | Structured data / JSON-LD | — | 20 |
| `internal_links(url)` | Internal link graph for a page | `limit`, `offset` | 0 (v1 stub) |
| `top_pages(domain)` | Most-linked pages on a domain | `limit` | 20 |

### Batch

| Method | Description | Credits |
|---|---|---|
| `batch(domains)` | Backlink lookup for up to 50 domains in one request | 20 per domain |

```python
result = client.batch(["github.com", "stripe.com"])
```

### Dashboard (no credits)

| Method | Description |
|---|---|
| `me()` | Your profile and credit balance |
| `credits()` | Current credit balance |
| `keys()` | List your API keys (returns a plain list) |
| `create_key(name)` | Create a new API key (returns raw key once) |
| `revoke_key(key_id)` | Revoke an API key |
| `usage(limit, offset)` | Paginated usage logs |
| `checkout(pack_id)` | Create a Stripe checkout session for credit top-up |

## Configuration

```python
client = RankParseClient(
    api_key="rp_...",
    base_url="https://api.rankparse.com/v1",  # default
    timeout=30.0,  # seconds, default 30
)
```

## License

MIT
