# TTFB

## Definition

The Time To First Byte (TTFB) metric measures the time it takes for the network to respond to a user request with the first byte of a resource.

TTFB is not a Core Web Vital, but it directly delays every rendering metric ([FCP](./fcp.md), [LCP](./lcp.md), [SI](./si.md)), and it has become a more prominent diagnostic in PageSpeed Insights and the DevTools Performance panel.

## Components

TTFB is essentially composed of:
- Redirect time
- Service worker and/or lambda function startup time (if applicable)
- DNS lookup
- TCP connection
- TLS negotiation
- Server processing time

## Value Range

| TTFB              | Mobile/Desktop |
|-------------------|----------------|
| Good              | < 800ms        |
| Needs Improvement | 800ms – 1.8s   |
| Poor              | > 1.8s         |

## Most common issues

- Overhead of connections to other hosts
  - Slow DNS lookup
  - Overhead of TLS handshake for SSL connections
- Slow network times due to remote access
- Overhead of redirections
- Slow server processing times
- Nested network calls
- Cloud instance cold-starts
- No caching, or low cache-hit ratio at the CDN

## Most common optimizations

> For step-by-step fixes with code examples and anti-patterns, see the [server response](./use-cases/server-response.md) use-case runbook.

- Self-hosting 3rd-party dependencies to reduce domain lookup overhead
- Use a CDN with global locations for all hosts (including DNS)
- Use local 3rd-party APIs, co-located within the CDN pop regions
- [Avoid redirect chains](https://developer.chrome.com/docs/lighthouse/performance/redirects)
- Leverage caching at every level
  - Database
  - Server response
  - CDN (and monitor your cache-hit ratio; use [`stale-while-revalidate`](https://web.dev/articles/stale-while-revalidate) to serve cached content while refreshing it in the background)
  - Browser
- Ensure warm cloud instances are available in every region
- Serve over [HTTP/3 (QUIC)](https://web.dev/articles/content-delivery-networks#http2_and_http3), which reduces connection setup round-trips (with 0-RTT resumption for returning visitors)
- Use modern compression: [Brotli](https://web.dev/articles/codelab-text-compression-brotli), or [Zstandard (zstd)](https://developer.chrome.com/blog/new-in-chrome-123#zstd) for dynamic responses where compression speed matters
- Send [103 Early Hints](https://developer.chrome.com/docs/web-platform/early-hints) so the browser can preconnect/preload critical resources while the server is still generating the HTML — this effectively hides part of a slow server response time
- Move rendering/personalization to the edge (edge functions/edge KV) instead of a distant origin
- Note that a `0ms` TTFB in field data often indicates a [back/forward cache](https://web.dev/articles/bfcache) or prerender restore — make sure your pages are bfcache-eligible (see [LCP](./lcp.md))

## How to measure

### Manually

```js
new PerformanceObserver((entryList) => {
  const [pageNav] = entryList.getEntriesByType('navigation');
  console.log(`TTFB: ${pageNav.responseStart}`);
}).observe({ type: 'navigation', buffered: true });
```

### Using web-vitals.js

```js
import { onTTFB } from 'web-vitals';

// Measure and log TTFB as soon as it's available.
onTTFB(console.log);
```

Use the [attribution build](https://github.com/GoogleChrome/web-vitals#attribution) (`web-vitals/attribution`) to get the breakdown of waiting/DNS/connection/request durations in the field.

## How to debug

Follow the steps in one of:
- the [network resource details](https://developer.chrome.com/docs/devtools/network#details) in the Chrome DevTools
- the [time to first byte](https://docs.webpagetest.org/getting-started/#time-to-first-byte) metric in the [WebPageTest](https://www.webpagetest.org/) site performance audit

## References

- https://web.dev/articles/ttfb
- https://web.dev/articles/optimize-ttfb
- https://developer.chrome.com/docs/web-platform/early-hints
- https://www.debugbear.com/docs/metrics/time-to-first-byte
- https://www.debugbear.com/blog/http-server-connections
