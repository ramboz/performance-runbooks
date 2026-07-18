# Use-case runbooks

The [metric runbooks](../README.md) tell you *which* metric is failing and list the usual suspects. The runbooks in this folder pick up from there: once you know *what kind* of problem you have, they walk through the concrete fix — when it applies, when to skip it, and the anti-patterns that look like fixes but aren't.

Each runbook follows the same structure:

- **What this addresses** — the underlying problem and the metrics it moves
- **When to apply / when to skip** — the preconditions that make the fix correct (most bad fixes come from skipping this step)
- **Recommended approaches** — concrete code examples
- **Anti-patterns** — what NOT to do, and why (so you don't rationalize your way back into it)

## Routing table

Start from the failing metric and the symptom, then jump to the matching use case:

| Symptom | Metric(s) | Use case |
|---|---|---|
| Elements shift after first render (banners, embeds, sticky headers, reveals) | CLS | [Layout stability](./layout-stability.md) |
| Images load without reserved space, or the hero image is slow | CLS, LCP | [Images](./images.md) |
| Text flashes invisible, or reflows when the web font arrives | CLS, LCP, FCP | [Fonts](./fonts.md) |
| First paint is late; render-blocking CSS/JS; deep request chains | FCP, LCP | [Critical rendering path](./critical-path.md) |
| Long main-thread tasks, oversized bundles, unused code | TBT, INP, LCP | [JavaScript cost](./javascript-cost.md) |
| Analytics, tag managers, consent dialogs, chat widgets, A/B testing | LCP, INP, TBT, CLS | [Third parties](./third-parties.md) |
| Slow server response, cache misses, redirect chains | TTFB, LCP | [Server response](./server-response.md) |

If none of these match, don't force the closest one — a fix applied to the wrong root cause usually doesn't move the metric, and sometimes regresses it. Go back to the [performance audit](../performance-audit.md) and identify the offending element or resource first (element attribution for LCP/CLS, the network waterfall for FCP/LCP, long-task attribution for TBT/INP).

## Ground rules that apply everywhere

1. **Diagnose before fixing.** Identify the specific element, resource, or script from attribution data (Lighthouse, DevTools, RUM) before picking a fix. "This looks kinda like an image issue, let me add `fetchpriority` everywhere" is how metrics stay red.
2. **One or two targeted changes beat ten speculative ones.** Preload/preconnect bandwidth, connection slots, and main-thread time are all finite — spraying hints and hacks competes with the resources that actually matter.
3. **Validate the fix against the metric.** Re-measure after each change (lab first, then field). A fix that doesn't move the metric should be reverted, not accumulated.
4. **Prefer removing work over hinting it earlier.** Eliminating a request-chain link, deleting unused code, or gating a script to the pages that need it beats preloading, preconnecting, or rescheduling the same work.
