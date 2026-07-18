# LHS/CWV Performance Runbooks

A set of runbooks to address web page performance issues and follows [Lighthouse Scoring (LHS)](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring) & [Core Web Vitals (CWV)](https://web.dev/articles/vitals) best practices.

## The key metrics

### Core Web Vitals (CWV)

The three metrics Google uses to assess real-user experience in the field:

- [Largest Contentful Paint (LCP)](./lcp.md)
- [Interaction to Next Paint (INP)](./inp.md)
- [Cumulative Layout Shift (CLS)](./cls.md)

### Other Web Vitals

Diagnostic and lab metrics that help you understand and improve the Core Web Vitals:

- [Time to First Byte (TTFB)](./ttfb.md)
- [First Contentful Paint (FCP)](./fcp.md)
- [Total Blocking Time (TBT)](./tbt.md) (lab proxy for INP)
- [Speed Index (SI)](./si.md)

### Retired metrics

- **First Input Delay (FID)**: replaced by [INP](./inp.md) as a Core Web Vital in March 2024, and fully retired in September 2024. Support for it was removed in [web-vitals v5](https://github.com/GoogleChrome/web-vitals/blob/main/docs/upgrading-to-v5.md).
- **Time to Interactive (TTI)**: removed from Lighthouse in version 10. Use [TBT](./tbt.md) and [INP](./inp.md) instead.

## Use-case runbooks

The metric runbooks above tell you *which* metric is failing; the [use-case runbooks](./use-cases/README.md) pick up from there with per-root-cause fixes — when each applies, when to skip it, concrete code, and the anti-patterns to avoid:

- [Layout stability](./use-cases/layout-stability.md) — shifting banners, embeds, sticky headers, JS reveals (CLS)
- [Images](./use-cases/images.md) — space reservation and LCP hero delivery (CLS, LCP)
- [Fonts](./use-cases/fonts.md) — `font-display`, size-adjusted fallbacks, formats, when (not) to preload (CLS, LCP, FCP)
- [Critical rendering path](./use-cases/critical-path.md) — render-blocking resources, request chains, preload/preconnect (FCP, LCP)
- [JavaScript cost](./use-cases/javascript-cost.md) — long tasks, code splitting, unused code, facades (TBT, INP, LCP)
- [Third parties](./use-cases/third-parties.md) — deferral safety, consent gating, tag containers (LCP, INP, TBT, CLS)
- [Server response](./use-cases/server-response.md) — cache diagnosis, redirects, compression (TTFB, LCP)

## Related performance topics

- [Marketing Technologies (MarTech)](./martech.md) 3rd-party libraries
- [Single-Page Applications (SPA) & soft navigations](./spa.md)

## Measuring tools

Follow the steps in the [performance audit](./performance-audit.md) walkthrough, or use one of the tools below.

### Lab

- [PageSpeed Insights](https://pagespeed.web.dev/)
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview#devtools) in the Chrome DevTools
- [Performance panel](https://developer.chrome.com/docs/devtools/performance/overview) in the Chrome DevTools, which now also shows [live Core Web Vitals for the current page](https://developer.chrome.com/blog/devtools-realtime-cwv) without needing to record a trace
- [DebugBear Website Speed Test](https://www.debugbear.com/test/website-speed)
- [WebPageTest](https://www.webpagetest.org/)

> **Note:** the standalone [Web Vitals Chrome extension is deprecated](https://developer.chrome.com/blog/web-vitals-extension); its functionality now lives directly in the DevTools Performance panel.

### Field

- [Chrome User Experience (CrUX)](https://developer.chrome.com/docs/crux/dashboard) report, and the related [CrUX Vis](https://cruxvis.withgoogle.com/) and [CrUX History API](https://developer.chrome.com/docs/crux/history-api) for trends over time
- [Core Web Vitals](https://www.debugbear.com/blog/search-console-core-web-vitals) report in Google Search Console
- Field data surfaced directly in the [DevTools Performance panel](https://developer.chrome.com/blog/devtools-realtime-cwv) (powered by the public CrUX API, shown next to your local metrics)
- [Microsoft Clarity](https://learn.microsoft.com/en-us/clarity/insights/performance-widget)
- [Adobe RUM](https://www.aem.live/docs/rum)
- Your own instrumentation via the [web-vitals](https://github.com/GoogleChrome/web-vitals) library (v5+), ideally using the [attribution build](https://github.com/GoogleChrome/web-vitals#attribution) so field data tells you *what* caused a bad metric, not just its value

## How to prioritize fixes

1. Is your page indexed in Google Search Console?
    - If not, defer the fix
2. Do you have real user monitoring (RUM) data for that page?
    - If not, defer the fix
3. Are the CWV metrics failing for that page?
    - If not, defer the fix
4. (optional) Is the page ranking low and having high search volume?
    - If not, defer the fix

![Core Web Vitals "Best Opportunity" Map](./assets/cwv-best-opportunity-map.png)
Source: https://searchengineland.com/find-core-web-vitals-opportunities-447421

## FAQ

**Why does Page Speed matter?**

Read:
- https://web.dev/learn/performance/why-speed-matters
- https://www.debugbear.com/blog/why-site-speed-matters

**Do lab scores (Lighthouse/PageSpeed) affect my search ranking?**

No. Google uses field data (CrUX) for ranking signals, not your Lighthouse score. Lab tools are for debugging and iterating; always validate improvements against real-user data.
