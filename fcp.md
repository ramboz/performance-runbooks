# FCP

## Definition

The First Contentful Paint (FCP) metric measures the time from when the page starts loading to when any part of the page's content is rendered on the screen.

## Components

- [Server response time](./ttfb.md)
- [Critical rendering path](https://web.dev/learn/performance/understanding-the-critical-path)

## Value Range

| FCP               | Mobile   | Desktop  |
|-------------------|----------|----------|
| Good              |    <1.8s |   <0.9s  |
| Needs Improvement | 1.8-3.0s | 0.9-1.6s |
| Poor              |    >3.0s |   >1.6s  |
| Theoretical min   |     0.6s |    160ms |

> **Note:** the official Web Vitals thresholds (good <1.8s) are device-agnostic. The stricter desktop values above are unofficial guidance, since desktop devices and networks are typically much faster.

## Most common issues

- Render-blocking resources in the critical path
- Bad [TTFB](./ttfb.md)
- Unnecessary resources in the critical path
- Non-optimized custom fonts

## Most common optimizations

> For step-by-step fixes with code examples and anti-patterns, see the use-case runbooks: [critical rendering path](./use-cases/critical-path.md), [fonts](./use-cases/fonts.md) and [server response](./use-cases/server-response.md).

- Follow the [TTFB](./ttfb.md) optimizations
- Include the FCP element in the initial HTML document
- Optimize the critical path and defer non-essential CSS & JS
  - [Minimize critical request depth](https://developer.chrome.com/docs/lighthouse/performance/critical-request-chains)
  - Parallelize dependency loading
  - [Keep request counts low and transfer sizes small](https://developer.chrome.com/docs/lighthouse/performance/resource-summary)
  - [Avoid enormous render-blocking payloads](https://developer.chrome.com/docs/lighthouse/performance/total-byte-weight)
- Use [preconnect](https://developer.chrome.com/docs/lighthouse/performance/uses-rel-preconnect) for required 3rd-party origins, and [preload](https://developer.chrome.com/docs/lighthouse/performance/uses-rel-preload) only for late-discovered critical resources
  - Don't preload-spam: every preload competes with the critical path for bandwidth; a handful of well-chosen ones beats a long list
  - Combine with [`fetchpriority`](https://web.dev/articles/fetch-priority) to tell the browser which preloads matter most
  - Deliver these hints even earlier via [103 Early Hints](https://developer.chrome.com/docs/web-platform/early-hints)
- If a resource genuinely must block first paint (e.g. an A/B testing snippet), mark it explicitly with the [`blocking="render"`](https://developer.chrome.com/blog/blocking-render) attribute instead of relying on loading order side-effects — and keep such resources to a strict minimum
- [Optimize custom fonts](https://developer.chrome.com/docs/lighthouse/performance/font-display) (use `font-display: swap` or `optional`, subset your fonts, self-host them)
- Minify and compress large CSS/JS files (Brotli or zstd, see [TTFB](./ttfb.md))
- Make sure your pages are eligible for the [back/forward cache (bfcache)](https://web.dev/articles/bfcache) and [prerendering](https://developer.chrome.com/docs/web-platform/prerender-pages) — restored/prerendered navigations paint near-instantly and count in your field data

## How to measure

### Manually
```js
new PerformanceObserver((entryList) => {
  for (const entry of entryList.getEntriesByName('first-contentful-paint')) {
    console.log('FCP candidate:', entry.startTime, entry);
  }
}).observe({ type: 'paint', buffered: true });
```

### Using web-vitals.js

```js
import { onFCP } from 'web-vitals';

// Measure and log FCP as soon as it's available.
onFCP(console.log);
```

## How to debug

Follow the steps in one of:
- [FCP in our performance audit](./performance-audit.md#fcplcp) article
- the [FCP event](https://developer.chrome.com/docs/devtools/performance/reference#timings) in the Chrome DevTools performance audit view timings
- the [first contentful paint](https://docs.webpagetest.org/getting-started/#first-contentful-paint) metric in the [WebPageTest](https://www.webpagetest.org/) site performance audit


## References
- https://web.dev/articles/fcp
- https://web.dev/learn/performance/understanding-the-critical-path
- https://www.debugbear.com/docs/metrics/first-contentful-paint
