# LCP

## Definition

The Largest Contentful Paint (LCP) metric measures the time from when the page starts loading to when the largest image, video or text block in the initial viewport is fully rendered.

## Components

LCP is now commonly broken down into 4 standard sub-parts — DevTools, PageSpeed Insights and the web-vitals attribution build all report them under these names:

  - [Time to First Byte (TTFB)](./ttfb.md): until the first byte of the HTML arrives
  - **Resource load delay**: until the browser *starts* loading the LCP resource
  - **Resource load duration**: until the LCP resource finishes loading
  - **Element render delay**: until the element is actually painted

A well-optimized page spends nearly all of its LCP time in TTFB + load duration; any significant load *delay* or render *delay* means the resource was discovered late or something blocked its paint. See also the [critical rendering path](https://web.dev/learn/performance/understanding-the-critical-path).

## Value Range

| LCP               | Mobile   | Desktop  |
|-------------------|----------|----------|
| Good              |    <2.5s |   <1.2s  |
| Needs Improvement | 2.5-4.0s | 1.2-2.4s |
| Poor              |    >4.0s |   >2.4s  |
| Theoretical min   |     0.6s |    160ms |

> **Note:** the official Web Vitals thresholds (good <2.5s) are device-agnostic. The stricter desktop values above are unofficial guidance, since desktop devices and networks are typically much faster.

## Most common issues

- Bad [TTFB](./ttfb.md)
- Bad [FCP](./fcp.md)
- Render-blocking resources in the critical path that delay the LCP resource loading
- Unnecessary resources in the critical path that delay the LCP resource loading
- LCP image discovered late (background image in CSS, image injected by JavaScript, or image behind a client-side render)
- Non-optimized custom fonts
- Cookie consent dialog is loaded async and being picked up as LCP (especially on mobile)

## Most common optimizations

> For step-by-step fixes with code examples and anti-patterns, see the use-case runbooks: [images](./use-cases/images.md), [critical rendering path](./use-cases/critical-path.md), [fonts](./use-cases/fonts.md) and [server response](./use-cases/server-response.md).

- Follow the [TTFB](./ttfb.md) optimizations
- Follow the [FCP](./fcp.md) optimizations
- Include the LCP element in the initial HTML document so the preload scanner discovers it immediately (avoid CSS background images and JS-injected images for the LCP)
- Try to have the LCP element being the same as the FCP one
- Leverage modern media formats (WebP, AVIF, WebM) and optimize for the viewport (responsive images with `srcset`/`sizes`)
  - if the LCP element is a video, make sure to use a poster image
  - if the LCP element is an image, make sure it is `loading="eager"` (never lazy-load the LCP image) and its [`fetchpriority`](https://web.dev/articles/fetch-priority) is set to `high`
    - the `prioritizeImages` method in the [aem-cwv-helper](https://github.com/ramboz/aem-cwv-helper#prioritizeimagesselector) can help with this
- Use the [Speculation Rules API](https://developer.chrome.com/docs/web-platform/prerender-pages) to prefetch or fully prerender likely next navigations (tune the `eagerness` setting: `moderate` on hover is a good default) — a prerendered page has an effective LCP near 0
- Make sure your pages are eligible for the [back/forward cache (bfcache)](https://web.dev/articles/bfcache): bfcache restores are real navigations in your field data and are essentially instant
- Redesign cookie consent dialog so it is smaller than the actual LCP on the page
- Serving lighter media variants on slow connections via `navigator.connection` is possible, but note the [Network Information API](https://developer.mozilla.org/en-US/docs/Web/API/Network_Information_API) is Chromium-only and non-standard — treat it as progressive enhancement only

## How to measure

### Manually
```js
new PerformanceObserver((entryList) => {
  for (const entry of entryList.getEntries()) {
    console.log('LCP candidate:', entry.startTime, entry);
  }
}).observe({ type: 'largest-contentful-paint', buffered: true });
```

### Using web-vitals.js

```js
import { onLCP } from 'web-vitals/attribution';

// Measure and log LCP as soon as it's available,
// including the element and the 4 sub-part timings.
onLCP(({ value, attribution }) => {
  console.log('LCP:', value, attribution.element, attribution);
});
```

## How to debug

Follow the steps in one of:
- [LCP in our performance audit](./performance-audit.md#fcplcp) article
- the **LCP by phase** insight in the [Chrome DevTools Performance panel](https://developer.chrome.com/docs/devtools/performance/reference#timings), which highlights the LCP element and breaks the time down into the 4 sub-parts
- the [largest contentful paint](https://docs.webpagetest.org/getting-started/#largest-contentful-paint) metric in the [WebPageTest](https://www.webpagetest.org/) site performance audit

## References

- https://web.dev/articles/lcp
- https://web.dev/articles/optimize-lcp
- https://developer.chrome.com/docs/web-platform/prerender-pages
- https://web.dev/articles/bfcache
- https://www.debugbear.com/docs/metrics/largest-contentful-paint
- https://www.debugbear.com/docs/fix-lcp-issue
