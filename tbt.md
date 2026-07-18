# TBT

## Definition

The Total Blocking Time (TBT) metric measures the total amount of time after [First Contentful Paint](./fcp.md) (FCP) where the main thread was blocked for long enough to prevent input responsiveness.

TBT is a lab-only metric: it is the closest Lighthouse proxy for [INP](./inp.md) field data, and it carries the largest weight (30%) in the Lighthouse performance score.

## Components

- [Long tasks](https://web.dev/articles/custom-metrics#long-tasks-api) that run for >50ms — only the time *above* 50ms counts (a 51ms task adds 1ms of TBT)
- [Long animation frames (LoAF)](https://developer.chrome.com/docs/web-platform/long-animation-frames) — the newer, richer diagnostic that supersedes long tasks: it also tells you *which scripts* were responsible and whether time went to script, style or layout


## Value Range

| TBT               | Mobile    | Desktop   |
|-------------------|-----------|-----------|
| Good              | < 200ms   | < 150ms   |
| Needs Improvement | 200-600ms | 150-350ms |
| Poor              | > 600ms   | > 350ms   |

## Most common issues

- Complex JS logic at the project level, typically when iterating over a large dataset (like a list of products on a paginated page)
- Leveraging expensive JavaScript APIs, like the `Intl` formatting
- Use of non-optimized 3rd party libraries
- Use of Marketing Tag Managers (like Google Tag Manager, Adobe Launch, etc.)
- Social media or other iframe-like embeds

## Most common optimizations

> For step-by-step fixes with code examples and anti-patterns, see the use-case runbooks: [JavaScript cost](./use-cases/javascript-cost.md) and [third parties](./use-cases/third-parties.md).

- Delay long running tasks until after the page is loaded if possible
  - Defer the loading of tag managers (typically a good option for the MarTech)
  - Leverage the [`IntersectionObserver`](https://developer.mozilla.org/en-US/docs/Web/API/IntersectionObserver) API to run tasks when an element becomes visible in the viewport
- Break up long running tasks into smaller chunks
  - Use the [`scheduler.yield`](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/yield) API (stable in Chrome since v129) as the preferred way to hand control back to the main thread mid-task: unlike `setTimeout`, continuation is prioritized so your task resumes before other queued work
  - Use the [`scheduler.postTask`](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/postTask) API to schedule work with explicit `user-blocking`/`user-visible`/`background` priorities
  - Leverage `async`/`await` and the [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) API to refactor code logic from sync to async
  - Use the [`setTimeout`](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout) API as a fallback yield primitive where `scheduler.yield` isn't available
  - Use the [`queueMicrotask`](https://developer.mozilla.org/en-US/docs/Web/API/Window/queueMicrotask) API to run medium priority tasks (what `Promise.then()` does) — but note microtasks do **not** yield to the main thread
  - Use the [`requestIdleCallback`](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback) API to run low priority tasks when the browser is idle between rendering frames
  - Use the [`requestAnimationFrame`](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame) API to run tasks that modify the DOM and require a new frame to render
  - or directly leverage the performance helper methods from [aem-cwv-helper](https://github.com/ramboz/aem-cwv-helper) to break up long tasks, patch datalayer and event listeners from 3rd-party scripts
- [Offload complex background work to a web worker](https://web.dev/articles/off-main-thread)
- Use CSS [`content-visibility: auto`](https://web.dev/articles/content-visibility) on long below-the-fold sections so the browser skips their rendering work during load
- For `iframe`-like embeds (videos, maps, social widgets, etc.), try to defer loading with any of these techniques:
  - load the `iframe` only when the user scrolls to the embed, by leveraging the [`IntersectionObserver`](https://developer.mozilla.org/en-US/docs/Web/API/IntersectionObserver) API
  - use the [`loading="lazy"`](https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading#images_and_iframes) attributes
  - use a static [_facade_ as a placeholder](https://developer.chrome.com/docs/lighthouse/performance/third-party-facades) and load the `iframe` only when the user interacts with the placeholder (i.e. [lite youtube embed](https://github.com/paulirish/lite-youtube-embed), [lite tiktok](https://github.com/justinribeiro/lite-tiktok))


## How to measure

### Using the Long Tasks API (classic)

```js
let totalBlockingTime = 0;
new PerformanceObserver((entryList) => {
  for (const entry of entryList.getEntries()) {
    totalBlockingTime += entry.duration - 50;
  }
  console.log({ totalBlockingTime });
}).observe({ type: 'longtask', buffered: true });
```

### Using the Long Animation Frames API (recommended)

```js
new PerformanceObserver((entryList) => {
  for (const entry of entryList.getEntries()) {
    // entry.scripts tells you which script(s) caused the long frame,
    // and how the time was split between script, style and layout
    console.log('Long animation frame:', entry.duration, entry.scripts);
  }
}).observe({ type: 'long-animation-frame', buffered: true });
```

## How to debug

Follow the steps in one of:
- [TBT in our performance audit](./performance-audit.md#tbt) article
- the [flame chart](https://developer.chrome.com/docs/devtools/performance/reference#timings) in the Chrome DevTools performance audit
- the [total blocking time](https://docs.webpagetest.org/getting-started/#total-blocking-time) metric in the [WebPageTest](https://www.webpagetest.org/) site performance audit


## References

- https://web.dev/articles/tbt
- https://web.dev/articles/optimize-long-tasks
- https://developer.chrome.com/docs/web-platform/long-animation-frames
- https://www.debugbear.com/docs/metrics/total-blocking-time
- https://macarthur.me/posts/navigating-the-event-loop/
