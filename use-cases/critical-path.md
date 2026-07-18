# Critical rendering path

> **Metrics:** [FCP](../fcp.md), [LCP](../lcp.md)

## What this addresses

Everything the browser must download, parse, and execute before it can paint: render-blocking CSS, synchronous head scripts, serial request chains, and cross-origin connection setup. Four related use cases live here:

1. **Render-blocking resources** — unblocking scripts (`defer`/`async`) and shrinking blocking CSS
2. **Request chains** — flattening serial dependencies feeding the LCP element
3. **Preload** — fetching late-discovered critical resources early (and its many footguns)
4. **Connection warmup** — `preconnect`/`dns-prefetch` for cross-origin hosts on the critical chain

The ordering matters: **prefer removing work over hinting it earlier**. Eliminating a chain link or dropping a blocking script beats preloading it.

## When to apply / when to skip

**Apply when:**

- The network waterfall / [critical request chain audit](https://developer.chrome.com/docs/lighthouse/performance/critical-request-chains) identifies specific resources gating first paint or the LCP element
- The dependency situation is understood — no inline script depends synchronously on the script you're deferring; no above-the-fold selectors live in the CSS you're demoting

**Skip when:**

- An inline script later in the document calls into the script (deferring breaks it — refactor first)
- The chain is dictated by third-party tag managers (consent → analytics → events) — see [third parties](./third-parties.md)
- You're reaching for preload/preconnect *before* trying to remove the resource from the critical path entirely

## Recommended approaches

### Defer or async non-critical scripts

```html
<script defer src="/scripts/feature.js"></script>
<script async src="https://example-cdn.com/independent-sdk.js"></script>
```

`defer` runs after HTML parse, preserving execution order across deferred scripts — the safe default for anything that doesn't need to run during parse. `async` executes as soon as the download finishes, out of order — only for scripts with no dependencies on other scripts or on inline page code. Also consider [`blocking="render"`](https://developer.chrome.com/docs/web-platform/blocking-render) for the rare inverse case where a script *must* block (e.g. anti-flicker) — making the contract explicit.

### Keep render-blocking CSS small instead of hacking it async

Split stylesheets so only above-the-fold-critical rules are render-blocking, and load the rest late (a separate stylesheet loaded after first paint, or per-component CSS loaded with its component). A minimal blocking stylesheet (~10–15KB) served over a warm connection doesn't meaningfully gate LCP — which removes the motivation for the async-CSS hacks in the anti-patterns below. Pair with [unused-code removal](./javascript-cost.md#remove-unused-code--carefully) for cumulative savings.

### Shorten the chain: inline small critical data

If the chain is `HTML → CSS → JS → config fetch → render`, inlining a small stable config removes a link entirely:

```html
<script type="application/json" id="page-config">{"hero":"…","cta":"…"}</script>
```

Preferable to preload when the data is small (≤14KB) and stable — it eliminates the round-trip rather than hinting it earlier.

### Shorten the chain: parallelize serial fetches

```js
// Bad — serial chain
const config = await fetch('/api/config').then(r => r.json());
const content = await fetch('/api/content').then(r => r.json());

// Good — parallel
const [config, content] = await Promise.all([
  fetch('/api/config').then(r => r.json()),
  fetch('/api/content').then(r => r.json()),
]);
```

Same idea at the markup level: if two resources are both statically known, reference both in `<head>` instead of letting JS discover the second one after the first loads.

### Preload the 1–2 links that actually gate LCP

For a resource the browser discovers late (referenced deep in the document, or fetched by JS):

```html
<link rel="preload" href="/styles/critical.css" as="style">
<link rel="preload" href="/scripts/critical.js" as="script">
<link rel="preload" href="https://api.example.com/critical-data.json" as="fetch" crossorigin>
```

Rules that make preload work instead of backfire:

- The `as=` value must match the real request, or the browser treats the preload as unmatched and **downloads the resource twice**
- Cross-origin preloads need `crossorigin` (matching the actual request's CORS mode), or same double-fetch
- The URL must be build-stable — a hash-busted `/main.a1b2c3.js` href silently misses on the next deploy (or generate the preload from the same build manifest as the script tag)
- Preloading something already referenced in `<head>` does nothing — the browser has already discovered it
- For LCP *images*, prefer `fetchpriority="high"` on the `<img>` instead (see [images](./images.md)); for fonts, see the narrow preload rules in [fonts](./fonts.md)

### Preconnect only to origins on the LCP critical chain

Connection setup (DNS + TCP + TLS) costs 100–300ms per new origin. Warming it helps **only if the actual request fires while the warm connection still matters** — i.e., the origin serves something on the LCP critical chain:

```html
<link rel="preconnect" href="https://images.example-cdn.com">        <!-- LCP image host -->
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin> <!-- font origin: crossorigin required -->
```

Good candidates: the LCP image's CDN, cross-origin render-blocking CSS/JS hosts, font origins (with `crossorigin` — same CORS rule as font preload), and synchronous A/B-testing SDKs (they block render anyway, so warming their connection is a net win). Cap it at ~4 — connection slots are finite and each unused warm connection steals capacity during the most contention-prone window. `dns-prefetch` is the lighter DNS-only fallback, subject to the same critical-chain criterion.

## Anti-patterns

### The `media="print"` onload swap

```html
<!-- Bad -->
<link rel="stylesheet" href="/styles/main.css" media="print" onload="this.media='all'">
```

**Why this is bad:** the historic hack for non-blocking CSS breaks screen-reader stylesheet handling and legitimate print stylesheets, needs inline JS (CSP friction), and is unreliable across browsers. If the stylesheet is too heavy to block, **shrink it** (split + remove unused rules) rather than sneaking it past the renderer.

### Build-time critical-CSS extraction and inlining

```html
<!-- Bad — even though this used to be canonical advice -->
<style>/* 12KB of "above-fold" CSS extracted by a build tool */</style>
<link rel="preload" href="/styles/main.css" as="style" onload="this.rel='stylesheet'">
```

**Why this is bad:** the extractor guesses above-fold selectors per page, goes stale on virtually every design/content change, needs CSP coordination for the inline block, and — once the blocking stylesheet is properly small — the gain over a plain `<link rel="stylesheet">` is marginal. The maintenance cost reliably outweighs the win. Shrink the blocking CSS instead. (Related: `@import` inside an inline `<style>` re-blocks rendering on the imported file, defeating the inlining entirely.)

### `async` on a script with inline callers

```html
<!-- Bad -->
<script async src="/scripts/utils.js"></script>
<script>utils.formatDate(new Date());</script>
```

**Why this is bad:** `async` runs whenever the download finishes — the inline script races it and intermittently loses (`utils is not defined`). Use `defer` (order-preserving) or refactor the caller.

### Preloading the whole chain

```html
<!-- Bad — six preloads for a six-link chain -->
<link rel="preload" href="/styles/main.css" as="style">
<link rel="preload" href="/scripts/utils.js" as="script">
<link rel="preload" href="/scripts/page.js" as="script">
<link rel="preload" href="/api/config.json" as="fetch">
<link rel="preload" href="/api/user.json" as="fetch">
<link rel="preload" href="/api/content.json" as="fetch">
```

**Why this is bad:** preload bandwidth competes with the resources themselves — six preloads means the LCP-critical one gets a sixth of the bandwidth instead of nearly all of it. Pick the 1–2 links that directly gate LCP; remove the rest from the chain instead.

### Preconnecting to deferred origins (or everything on the page)

```html
<!-- Bad — these all load after LCP -->
<link rel="preconnect" href="https://www.google-analytics.com">
<link rel="preconnect" href="https://www.googletagmanager.com">
<link rel="preconnect" href="https://connect.facebook.net">
```

**Why this is bad:** analytics, tag managers, social pixels, and chat load *after* LCP (see [third parties](./third-parties.md)) — warming their connections occupies slots during the LCP window for requests that fire later anyway. "Domain appears on the page" is not the gate; "domain is on the LCP critical chain" is. The programmatic version — generating a preconnect per third-party domain — is the same mistake at scale.

### "Fixing" a chain by adding a link to it

```js
// Bad — a new serial round-trip in front of already-chained work
window.addEventListener('load', async () => {
  await fetch('/api/ready');
  doTheThingThatWasAlreadyChained();
});
```

**Why this is bad:** always reduce chain length; never add a hop to sequence around a problem.

## References

- https://web.dev/learn/performance/understanding-the-critical-path
- https://developer.chrome.com/docs/lighthouse/performance/critical-request-chains
- https://web.dev/articles/preload-critical-assets
- https://web.dev/articles/preconnect-and-dns-prefetch
