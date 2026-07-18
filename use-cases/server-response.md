# Server response

> **Metrics:** [TTFB](../ttfb.md), [LCP](../lcp.md)
>
> Companion to the [TTFB](../ttfb.md) runbook — that one lists the modern delivery techniques (HTTP/3, Early Hints, edge rendering, compression algorithms); this one is the diagnosis procedure and the caching/redirect fixes with their anti-patterns.

## What this addresses

Slow TTFB gates every rendering metric — nothing paints until HTML arrives. Server-response problems fall into distinct root causes with very different fix paths, and the single most common mistake is fixing the wrong one:

| Root cause | Typical fix |
|---|---|
| **Cache miss** at the CDN / caching layer | Cache configuration — rules, TTLs, cache-key normalization |
| **Slow origin rendering** (application/database time) | Server-side profiling, then application fixes |
| **Redirect chains** | Collapse to a single hop |
| **Cold starts** (serverless/container backends) | Infra: provisioned concurrency, warm-up, multi-region |
| **Missing compression** | Enable gzip/brotli for text types at the CDN/server |

**Classify before fixing.** No amount of cache configuration helps if the slow thing is the origin render on a legitimate cache miss — and vice versa.

## How to classify: read the response headers

```bash
curl -sI https://www.example.com/ | grep -iE 'x-cache|age|cache-control|server-timing|content-encoding'
```

- **`X-Cache: MISS` (or equivalent) on most requests, or `Age: 0`** — content is generated fresh every time. Usually the origin's `Cache-Control` forbids caching, or the path/cache-key isn't covered by the CDN rules.
- **`Age` always low (<60s) with frequent hits** — high cache turnover: TTLs too short, or invalidation firing too often (e.g. every content publish flushing everything). Broad invalidations cause a warm-up TTFB spike after each publish — prefer fine-grained invalidation.
- **Marketing query params defeat the cache.** `utm_*`, `gclid`, and friends make every campaign click a unique cache key — normalize/strip them in the CDN cache-key configuration.
- **`Server-Timing`** (when the backend emits it) splits CDN / cache / origin time and settles the "cache vs. origin" question directly.
- **A TTFB problem correlated with time of day or geography** points at cold starts or a distant origin, not caching.

## Recommended approaches

### Cache with a real TTL and background revalidation

```http
Cache-Control: public, max-age=300, stale-while-revalidate=60
```

[`stale-while-revalidate`](https://web.dev/articles/stale-while-revalidate) serves the cached copy instantly while refreshing it in the background — low TTFB *and* fresh content. Pair with working invalidation on publish so TTLs can be honest instead of defensively short.

### Collapse redirect chains

```text
# Bad — each hop costs a full round-trip (DNS + TLS + processing), ~150–300ms even on fast connections
http://example.com/article
  → 301 → https://example.com/article
  → 301 → https://www.example.com/article
  → 301 → https://www.example.com/articles/title-slug

# Good
http://example.com/article → 301 → https://www.example.com/articles/title-slug
```

Lighthouse's [redirect audit](https://developer.chrome.com/docs/lighthouse/performance/redirects) flags these. Redirecting straight to the canonical URL is usually a one-line config change with immediately measurable TTFB impact. Watch for the classic accumulation: protocol upgrade + www-canonicalization + trailing-slash + vanity path, each added by a different team.

### Enable compression for text types — and only text types

```yaml
# Conceptual CDN config
compression:
  enabled: true
  types:
    - text/html
    - text/css
    - application/javascript
    - application/json
    - image/svg+xml
```

Text resources compress 70–90% with gzip/brotli. Keep pre-compressed binaries (PNG, JPEG, WebP, WOFF2, video) **out** of the list — recompressing them burns CPU on both ends for zero (sometimes negative) savings. See [TTFB](../ttfb.md) for brotli/zstd specifics.

### Keep serverless backends warm

Cold starts add 200ms–2s to the first request per instance/region. If TTFB spikes at low-traffic hours or in specific geographies, this is the likely cause — the fix is provisioned concurrency / scheduled warm-ups / replication, an infra change rather than a code change. Flag it to the right team instead of tuning cache rules that can't help.

## Anti-patterns

### Disabling caching to "fix freshness"

```http
Cache-Control: no-cache, no-store, must-revalidate
```

**Why this is bad:** every request now pays full origin TTFB — the exact problem you came here to fix. If freshness is the concern, use `stale-while-revalidate` and event-driven invalidation, not cache suicide.

### `max-age=0` to "make sure content is fresh"

```http
Cache-Control: public, max-age=0
```

**Why this is bad:** same effect in different clothes — forced revalidation on every request. Use a real TTL with proper invalidation hooks.

### Tuning the cache when the origin is the problem

**Why this is bad:** if profiling shows the slow path is the origin render itself, cache config only changes *how often* users hit the slow path — the cache-miss experience stays broken, and miss traffic (new content, long-tail URLs, cold regions) is exactly what your slowest users see. Fix the origin (profile first), then let caching amplify the win.

### Double compression

**Why this is bad:** setting a `Content-Encoding: gzip` header manually while the server/CDN compression module is also active double-encodes the body — clients see one `gzip` label on twice-gzipped bytes and fail to decode. One compression mechanism, not two.

### Commented-out config left as a "TODO"

```apache
# AddOutputFilterByType DEFLATE text/html text/css
```

**Why this is bad:** configuration drift — reviewers see the directive, production has no compression. Enable it or delete it.

## References

- https://web.dev/articles/optimize-ttfb
- https://web.dev/articles/stale-while-revalidate
- https://developer.chrome.com/docs/lighthouse/performance/redirects
- https://www.debugbear.com/blog/http-server-connections
