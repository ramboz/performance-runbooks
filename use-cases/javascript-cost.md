# JavaScript cost

> **Metrics:** [TBT](../tbt.md), [INP](../inp.md), [LCP](../lcp.md)

## What this addresses

JavaScript hurts in two ways: **transfer/parse cost** (oversized bundles, unused code shipping to every page) and **execution cost** (long main-thread tasks that block rendering and interaction). This runbook covers reducing both — splitting and trimming what ships, and scheduling what runs.

A warning up front: **execution fixes need runtime data.** Static analysis can spot an oversized script, but not which function causes the long task. Without long-task / [Long Animation Frames](https://developer.chrome.com/docs/web-platform/long-animation-frames) attribution or a performance trace, an execution fix is a guess — capture the data first (see [TBT](../tbt.md) and [INP](../inp.md) for how).

## When to apply / when to skip

**Apply when:**

- Long-task attribution (lab or field) points at a specific script, or coverage data confirms specific bytes are unused
- The script can be deferred, split, or chunked without breaking initialization order

**Skip when:**

- No runtime profiling data for an execution problem — the hot path can't be reliably located
- The hot work is in a third-party script — see [third parties](./third-parties.md)
- The work is essential for above-the-fold render (SPA shell hydration) — that needs an architectural change (SSR, islands, route splitting — see [SPA](../spa.md)), not a defer

## Recommended approaches

### Split code by route and feature

Ship each page only what it uses. Feature-gated code (modal, search overlay, video player) belongs behind a dynamic `import()` triggered by the user action or by visibility:

```js
// Before — modal code in the main bundle, parsed by everyone, used by few
import { openModal } from './modal.js';
button.addEventListener('click', openModal);

// After — loads only when needed
button.addEventListener('click', async () => {
  const { openModal } = await import('./modal.js');
  openModal();
});
```

```js
// Load a heavy feature only when its container scrolls into view
const observer = new IntersectionObserver(async ([entry]) => {
  if (entry.isIntersecting) {
    const { initFeature } = await import('./heavy-feature.js');
    initFeature(entry.target);
    observer.disconnect();
  }
});
observer.observe(container);
```

Before splitting, trace the import graph — if module A calls into module B synchronously at init, splitting them so A loads first produces runtime errors.

### Remove unused code — carefully

Coverage data (DevTools Coverage panel, Lighthouse unused-code audits) shows bytes downloaded but never executed *on this page, in this run*. Before deleting, rule out the three classic traps:

- **Polyfills** appear unused on the modern browser running the audit but are required for older ones
- **Feature-gated code** (modal handlers, autocomplete) shows as unused because the audit never triggered it
- **Cross-page usage** — a rule or module unused on the audited URL may be critical on another template; sample multiple page types before declaring anything globally dead

When "unused" survives those checks, delete it; when it's real-but-rare, move it behind a dynamic import instead (removes it from the critical path without removing it from the site).

### Break long tasks into chunks that yield

Tasks over 50ms block input. Chunk loops and yield between batches:

```js
async function processItems(items) {
  for (let i = 0; i < items.length; i++) {
    processItem(items[i]);
    if (i % 50 === 0) {
      if ('scheduler' in window && 'yield' in scheduler) {
        await scheduler.yield();          // best: resumes with priority
      } else {
        await new Promise(r => setTimeout(r, 0));
      }
    }
  }
}
```

### Pick the right scheduling primitive

| API | When to use |
|---|---|
| [`scheduler.yield()`](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/yield) | Yield mid-task and resume soon — the modern default for chunked work |
| [`scheduler.postTask(fn, { priority })`](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/postTask) | Schedule new work with explicit priority (`user-blocking` / `user-visible` / `background`) |
| `queueMicrotask(fn)` | Run after the current task but before the next paint |
| `requestIdleCallback(fn)` | Genuinely idle-time work — telemetry, cleanup |
| `requestAnimationFrame(fn)` | Only for work that mutates DOM/canvas for the *next frame* |

### Move CPU-bound work to a Web Worker

```js
const worker = new Worker('/workers/parse.js');
worker.postMessage(largeDataset);
worker.onmessage = (e) => render(e.data);
```

For genuinely CPU-bound work >50ms (parsing, image manipulation, large sorts) that doesn't need the DOM.

### Replace heavy embeds with facades

Embedded players and widgets (YouTube, TikTok, Instagram, X) load 200–500KB of JS each just to render what is initially a thumbnail. A facade ships the static thumbnail and loads the real iframe on interaction:

```html
<lite-youtube videoid="VIDEO_ID"
              style="background-image: url('https://i.ytimg.com/vi/VIDEO_ID/hqdefault.jpg')">
  <button class="lty-playbtn" aria-label="Play video"></button>
</lite-youtube>
<script type="module" src="/scripts/lite-yt-embed.js" defer></script>
```

Pre-built facades: [`lite-youtube-embed`](https://github.com/paulirish/lite-youtube-embed), [`lite-vimeo`](https://github.com/luwes/lite-vimeo-embed), [`lite-tiktok`](https://github.com/justinribeiro/lite-tiktok). The same pattern is easy to hand-roll: thumbnail markup + a click handler that swaps in the iframe.

For below-the-fold iframes that must eventually load without interaction (maps, secondary videos), use native lazy loading or an `IntersectionObserver`:

```html
<iframe src="https://maps.example.com/embed?..." loading="lazy" width="600" height="400"></iframe>
```

## Anti-patterns

### `setTimeout(fn, 0)` as a scheduling mechanism

```js
// Bad
items.forEach(item => setTimeout(() => processItem(item), 0));
```

**Why this is bad:** nested timeouts are clamped to a ~4ms minimum, so a thousand items means seconds of pure timer overhead — and each callback still runs unbroken on the main thread. Chunk the work and yield between chunks (`scheduler.yield()`), or schedule with explicit priority (`scheduler.postTask`). The same applies inside event handlers: `setTimeout(doExpensiveWork, 0)` in a click handler doesn't get the work off the interaction's critical path — INP still attributes it.

### Padding `requestIdleCallback` with a huge timeout

```js
// Bad
requestIdleCallback(doExpensiveWork, { timeout: 30000 });
```

**Why this is bad:** the timeout fallback means "run on the main thread anyway, just later." The long task still fires and still blocks — you've hidden the symptom in a quieter moment, not fixed it. Break the work up instead.

### Wrapping heavy work in `requestAnimationFrame` to "make it smooth"

```js
// Bad
requestAnimationFrame(doExpensiveWork);
```

**Why this is bad:** `rAF` callbacks run on the frame's render path — heavy work there guarantees the dropped frame you were trying to avoid. `rAF` is for updating DOM/canvas ahead of the next paint, not for offloading general work.

### Lazy-loading code via `eval` or `document.write`

```js
// Bad
const code = await fetch('/feature.js').then(r => r.text());
eval(code);
```

```html
<!-- Bad -->
<script>document.write('<script src="/feature.js"><\/script>');</script>
```

**Why this is bad:** `eval` is CSP-hostile, undebuggable, and unbounded at parse time. `document.write` blocks the parser (and is silently ignored after parsing finishes). Dynamic `import()` does the same job correctly.

### Deleting code because one audit run didn't execute it

```js
// Bad — removed because coverage said "unused"
- import 'core-js/features/array/at';
- searchButton.addEventListener('click', openSearchOverlay);
```

**Why this is bad:** coverage records what ran during *that* audit on *that* browser. Polyfills, user-action-gated handlers, and cross-template code all show as unused right up until production breaks. Apply the three checks above first.

## References

- https://web.dev/articles/optimize-long-tasks
- https://web.dev/articles/optimize-inp
- https://developer.chrome.com/docs/web-platform/long-animation-frames
- https://developer.chrome.com/docs/lighthouse/performance/unused-javascript
- https://web.dev/articles/third-party-facades
