# SPAs & Soft Navigations

## Definition

A *soft navigation* is a route change performed by JavaScript in a Single-Page Application (SPA): the URL and most of the content change, but the browser never performs a real (hard) page load.

This matters for performance work because the Core Web Vitals were historically defined against hard navigations only, which skews how SPAs are measured and reported.

## How CWV behaves in a SPA

- [FCP](./fcp.md), [LCP](./lcp.md) and [TTFB](./ttfb.md) are only measured on the initial hard load. All subsequent route changes are invisible to these metrics — no matter how slow your route transitions are.
- [CLS](./cls.md) and [INP](./inp.md) accumulate over the *entire page lifecycle*, including all soft navigations. A user navigating through 20 routes contributes all of those interactions and shifts to a single page view.
- The net effect: SPAs get *fewer* page views in field data (only hard loads count), each carrying the accumulated CLS/INP of a whole session, while the (often fast) soft-route transitions never get credit.

Chrome has been addressing this with [soft navigation reporting](https://developer.chrome.com/docs/web-platform/soft-navigations-experiment): heuristics that detect SPA route changes (user interaction + URL change + DOM modification + paint) and re-anchor metrics like LCP to the route change. CrUX has been expanding its soft-navigation coverage, so expect SPA field data to become increasingly route-aware — verify current support before relying on it.

## Most common issues

- Slow route transitions that no lab or field metric currently flags (blind spot between hard loads)
- Accumulated [CLS](./cls.md) from route changes swapping content without size reservation
- Degrading [INP](./inp.md) over the session: SPAs keep all their listeners, state and DOM alive, so memory and DOM size grow and interactions get slower the longer the session lasts
- Large JS bundles loaded up-front to support all routes, hurting the initial [LCP](./lcp.md)/[TBT](./tbt.md)
- Client-side rendering putting the LCP element behind JS execution (see [LCP](./lcp.md) resource load delay)

## Most common optimizations

- Server-render (SSR/SSG) the initial route so the first hard load doesn't pay the client-rendering tax; hydrate progressively
- Code-split per route and prefetch the next likely route's chunk on hover/viewport (most routers support this out of the box)
- Use the [View Transitions API](https://developer.chrome.com/docs/web-platform/view-transitions) for route changes: same-document transitions animate the swap smoothly (and avoid perceived jank and layout shifts)
- Treat every route change like a mini page-load: reserve space for async content, show correctly-sized skeletons, yield to the main thread during rendering (see [CLS](./cls.md), [INP](./inp.md), [TBT](./tbt.md))
- Watch DOM growth and detach listeners/observers on route exit to prevent session-long INP degradation
- Reconsider whether you need a SPA at all: a multi-page architecture with the [Speculation Rules API](https://developer.chrome.com/docs/web-platform/prerender-pages) (prerendering the next page) and the [bfcache](https://web.dev/articles/bfcache) (instant back/forward) now gets you SPA-like transition speed with simpler, per-page metrics — and cross-document View Transitions cover the animation polish

## How to measure

### Instrument route changes yourself

Until soft-navigation reporting is fully rolled out, instrument your router: record a timestamp when the route change is triggered, and measure until the new route's main content has rendered (e.g. via an `PerformanceObserver` on `element` timing, or a `requestAnimationFrame` after the new view commits). Report it as a [custom metric](https://web.dev/articles/custom-metrics) to your RUM backend, tagged with the route.

### Experimental soft navigation entries

With the `soft-navigation` [experiment enabled](https://developer.chrome.com/docs/web-platform/soft-navigations-experiment):

```js
new PerformanceObserver((entryList) => {
  for (const entry of entryList.getEntries()) {
    console.log('Soft navigation:', entry.name, entry.startTime);
  }
}).observe({ type: 'soft-navigation', buffered: true });
```

### Using web-vitals.js

The [web-vitals](https://github.com/GoogleChrome/web-vitals) library exposes experimental soft-navigation support (see its [soft-navs documentation](https://github.com/GoogleChrome/web-vitals/blob/main/README.md)); check the current status before shipping it to production RUM.

## How to debug

- Record a trace in the DevTools Performance panel while performing the route change: soft navigations show up as regular interactions, so the [INP](./inp.md) workflow (input delay / processing / presentation) applies directly
- The live metrics view of the [Performance panel](https://developer.chrome.com/blog/devtools-realtime-cwv) shows CLS and INP accumulating as you navigate through routes

## References

- https://developer.chrome.com/docs/web-platform/soft-navigations-experiment
- https://web.dev/articles/vitals-spa-faq
- https://developer.chrome.com/docs/web-platform/view-transitions
- https://web.dev/articles/bfcache
