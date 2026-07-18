# INP

## Definition

The Interaction to Next Paint (INP) metric measures user interface responsiveness – how quickly a website responds to user interactions like clicks, taps or key presses. It reports (roughly) the worst interaction latency observed over the full page lifecycle.

INP replaced First Input Delay (FID) as a Core Web Vital in March 2024, and is the metric sites most commonly fail.

## Components

Every interaction is composed of 3 phases, and knowing which one dominates tells you which fix to apply:

- **Input delay**: waiting for background tasks on the page that prevent the event handler from running → fix by reducing/breaking up main-thread work (see [TBT](./tbt.md))
- **Processing time**: running the event handlers themselves → fix by doing less synchronous work in handlers
- **Presentation delay**: recalculating layout and painting the updated page → fix by reducing DOM size, layout complexity and paint cost

## Value Range

| INP               | Mobile/Desktop   |
|-------------------|------------------|
| Good              | < 200ms          |
| Needs Improvement | 200-500ms        |
| Poor              | > 500ms          |


## Most common issues

- Long tasks running in the background delaying execution of event handlers (high *input delay*)
- 3rd-party scripts tracking user interactions (i.e. analytics and conversion tracking tags from the martech stack)
- Expensive logic in the event handlers (high *processing time*)
- Complex UI updates, large DOM, expensive CSS selectors (high *presentation delay*)
- Synchronous layout reads inside handlers forcing reflows

## Most common optimizations

> For step-by-step fixes with code examples and anti-patterns, see the use-case runbooks: [JavaScript cost](./use-cases/javascript-cost.md) and [third parties](./use-cases/third-parties.md).

### Reduce input delay

- Reduce and break up background activity on the main thread
   - Follow the [TBT](./tbt.md) optimizations
- Yield regularly in long tasks with [`scheduler.yield()`](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/yield) (stable in Chrome since v129) so pending interactions can run in-between
- Check [`navigator.scheduling.isInputPending()`](https://developer.mozilla.org/en-US/docs/Web/API/Scheduling/isInputPending) in loops to yield only when a user is actually waiting

### Reduce processing time

- Do only the UI-critical work synchronously in the handler; defer the rest (analytics, state syncing) with [`scheduler.postTask()`](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/postTask) at `background` priority or after a `scheduler.yield()`
- Offload complex calculations to a web worker, or at least show a UI update before starting them (i.e. open a dialog with a spinner) and perform further updates asynchronously
- Cache complex computation or UI updates with [memoization](https://www.debugbear.com/blog/front-end-javascript-performance#memoization) techniques where appropriate
- [Throttle or debounce](https://www.debugbear.com/blog/front-end-javascript-performance#event-listeners) repeated events firing on a short time-frame
- [Reduce relayouts](https://www.debugbear.com/blog/front-end-javascript-performance#avoid-dom-access-that-requires-layout-work) due to interactions.
  - [What forces layout/reflow. The comprehensive list.](https://gist.github.com/paulirish/5d52fb081b3570c81e3a)
  - Look at alternative ways to get element or scroll positions, like https://toruskit.com/blog/how-to-get-element-bounds-without-reflow/

### Reduce presentation delay

- Keep the DOM small; avoid re-rendering entire component trees on interaction (especially in the case of React — use memoized components and granular state)
- Use CSS [`content-visibility: auto`](https://web.dev/articles/content-visibility) and [`contain`](https://developer.mozilla.org/en-US/docs/Web/CSS/contain) so off-screen or independent regions don't pay layout/paint costs on every update
- Defer UI updates outside of the current viewport
- Animate with the compositor-friendly `transform`/`opacity` properties, and consider the [View Transitions API](https://developer.chrome.com/docs/web-platform/view-transitions) for complex UI state changes

### 3rd-party scripts

- Leverage performance helper methods from [aem-cwv-helper](https://github.com/ramboz/aem-cwv-helper) to break up long tasks, patch datalayer and event listeners from 3rd-party scripts
- See the [MarTech](./martech.md) runbook

## How to measure

### Manually

Use the [Long Animation Frames (LoAF) API](https://developer.chrome.com/docs/web-platform/long-animation-frames) to see which scripts are responsible for slow frames:

```js
new PerformanceObserver((entryList) => {
  for (const entry of entryList.getEntries()) {
    console.log('Long animation frame:', entry.duration, entry.scripts);
  }
}).observe({ type: 'long-animation-frame', buffered: true });
```

Or observe the interactions themselves:

```js
new PerformanceObserver((entryList) => {
  for (const entry of entryList.getEntries()) {
    if (entry.interactionId) {
      console.log('Interaction:', entry.name, entry.duration, entry.target);
    }
  }
}).observe({ type: 'event', durationThreshold: 40, buffered: true });
```

### Using web-vitals.js

```js
import { onINP } from 'web-vitals/attribution';

// Measure and log INP, including which element was interacted with,
// the phase breakdown, and the LoAF scripts responsible.
onINP(({ value, attribution }) => {
  console.log('INP:', value, attribution.interactionTarget, attribution);
});
```

The attribution build is strongly recommended for INP: field data without attribution tells you that you have a problem, but not which interaction or script causes it.

## How to debug

Follow the steps in one of:
- the [Interaction events](https://developer.chrome.com/docs/devtools/performance/reference#interactions) in the Chrome DevTools Performance panel: record a trace, interact with the page, then inspect the *Interactions* track which shows the input delay / processing / presentation breakdown per interaction
- the live metrics view of the [Performance panel](https://developer.chrome.com/blog/devtools-realtime-cwv), which logs each interaction's INP contribution as you use the page — no recording needed
- The DebugBear [INP Debugger](https://www.debugbear.com/inp-debugger)

## References

- https://web.dev/articles/inp
- https://web.dev/articles/optimize-inp
- https://developer.chrome.com/docs/web-platform/long-animation-frames
- https://web.dev/articles/optimize-long-tasks
- https://www.debugbear.com/docs/metrics/interaction-to-next-paint
- https://kurtextrem.de/posts/improve-inp
