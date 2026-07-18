# Images

> **Metrics:** [LCP](../lcp.md), [CLS](../cls.md)

## What this addresses

Two distinct image problems that are often conflated:

1. **Layout reservation (CLS)** — images without intrinsic dimensions cause layout shift as the browser reflows surrounding content once the image loads.
2. **LCP delivery (LCP)** — the LCP element on most pages is a hero image; getting it requested early, at high priority, and at the right byte weight is usually the single largest LCP lever.

Diagnose which one you have before fixing: CLS attribution names the shifting image; the LCP breakdown (load delay / load duration / render delay — see [LCP](../lcp.md)) tells you whether the hero is discovered late, too heavy, or render-blocked by something else entirely.

## When to apply / when to skip

**Apply when:**

- The image markup (or the code that emits it) is yours to change
- Real dimensions are available — from element attribution, asset metadata, the source data, or a design-system ratio
- For the LCP fixes: element attribution identifies an `<img>` as the LCP element

**Skip when:**

- The image is injected by third-party JavaScript you don't own (vendor SDK, embedded widget) — the fix is upstream, or a container reservation (see [layout stability](./layout-stability.md))
- The LCP element is not an image (text, video poster, background) — different fix path
- The LCP breakdown shows **render delay dominating with FCP ≈ LCP** — the hero is render-*blocked*, not load-blocked; priority and weight fixes won't move it. Fix the [critical rendering path](./critical-path.md) instead.

## Recommended approaches

### Reserve space with `width`/`height` attributes

```html
<img src="/media/hero.jpg" width="1200" height="800" alt="Hero">
```

The browser computes the aspect ratio from the attributes and reserves the box at any rendered size — before CSS parses, and even for `loading="lazy"` images. For responsive rendering, keep the attributes and let CSS scale:

```html
<img src="hero-800.jpg"
     srcset="hero-400.jpg 400w, hero-800.jpg 800w, hero-1600.jpg 1600w"
     sizes="(max-width: 600px) 400px, 800px"
     width="1600" height="1067" alt="Hero">
```

```css
img { max-width: 100%; height: auto; }
```

### CSS `aspect-ratio` — for design-driven ratios, with one big caveat

When the *design system* fixes the ratio (a card thumbnail is always 16:9 regardless of the source asset), a stylesheet rule works without HTML attributes:

```css
.hero-image { aspect-ratio: 16 / 9; width: 100%; height: auto; object-fit: cover; }
```

**Caveat: `aspect-ratio` needs a definite width to reserve height.** An inline `<img>` inside a `<picture>` is `display: inline` with no definite width, so `aspect-ratio: …; width: 100%` resolves to **zero reserved height** and the shift still happens. For `<picture>`, put `width`/`height` attributes on the `<img>` *and* on each `<source>` (browsers read per-`<source>` dimensions for art-directed pictures). Use CSS `aspect-ratio` only on a block-level element with a resolvable width. When in doubt, the attribute approach is more robust — it works before CSS parses.

### Prioritize the LCP image

```html
<img src="hero.jpg"
     alt="Hero"
     fetchpriority="high"
     loading="eager"
     width="1200" height="800">
```

Browsers fetch images at lower priority than CSS/JS by default. [`fetchpriority="high"`](https://web.dev/articles/fetch-priority) raises the request priority; `loading="eager"` overrides any inherited lazy-loading. This ships with the markup and scales naturally per page — prefer it over `<link rel="preload" as="image">` (see anti-patterns).

### Reduce the LCP image's transfer size

Priority only helps when the hero is *load*-blocked by low request priority. When it's discovered early but simply **heavy**, the win is cutting transfer bytes — often the single largest LCP lever on mobile:

- Serve modern formats (AVIF/WebP) with fallbacks, via `<picture>` or your image pipeline's format negotiation
- Right-size to the largest **rendered** CSS width at each breakpoint — don't ship the 2000px desktop rendition to a 400px mobile slot
- Tune quality (~q75–85 is usually visually lossless for photos)
- If an image CDN/pipeline resizes on the fly, **verify the parameters actually work**: request both URLs and compare `content-length`. A resize parameter the pipeline silently ignores returns the full-size original — the "fix" saves zero bytes while changing the URL, which can even *regress* LCP via a cold CDN cache entry.

Weight and priority stack — apply both.

### Recognize the consent-dialog-as-LCP situation

When a cookie-consent overlay becomes the largest paint (common on mobile, where a full-screen banner fills the viewport), the browser picks *it* as the LCP element, and LCP inherits the consent script's load chain. This is a situation to recognize, not a single fix — pick what matches your consent architecture:

- **Redesign the banner** smaller than the content LCP (bottom-pinned bar, not full-screen overlay)
- **Render its placeholder in the initial HTML** with reserved space, so it's stable from first paint
- **Defer the banner past LCP** — valid *only* when tracking is consent-gated (trackers queue until a consent event); deferring the banner while analytics fires immediately breaks compliance without fixing anything. See [third parties](./third-parties.md).

## Anti-patterns

### `loading="lazy"` on the LCP image

```html
<!-- Bad -->
<img src="hero.jpg" alt="Hero" loading="lazy" fetchpriority="high">
```

**Why this is bad:** lazy loading defers the request until the image nears the viewport — for an above-the-fold hero this directly delays LCP, and it wins over the `fetchpriority` hint.

### `<link rel="preload">` for the LCP image

```html
<!-- Bad -->
<link rel="preload" as="image" href="hero.jpg">
```

**Why this is bad:** the LCP image varies per page (hero on the homepage, product image on a product page), so per-page preload tags mean per-template churn that silently rots. `fetchpriority="high"` on the `<img>` achieves the same priority and ships with the markup. HTTP `Link: rel=preload` headers are worse still — invisible from the page source and broken by the next URL change.

### Placeholder dimensions

```html
<!-- Bad — actual image is 1200×800 -->
<img src="hero.jpg" width="100" height="100" alt="Hero">
```

**Why this is bad:** the reservation is the wrong shape, so the shift still happens when the real size arrives. Use real dimensions from attribution data or asset metadata, never placeholders. The same applies to reserving *partially* — a 30px reservation for a 90px element still shifts 60px.

### Setting dimensions after the image loads

```js
// Bad
img.addEventListener('load', () => {
  img.width = img.naturalWidth;
  img.height = img.naturalHeight;
});
```

**Why this is bad:** by the time `load` fires, layout has already shifted. This is different from JS that *emits* image markup with correct attributes from the start (SSR, decorators, image helpers) — those are fine, and are often the best single place to fix every image at once.

### Inline `aspect-ratio` style

```html
<!-- Bad -->
<img src="hero.jpg" style="aspect-ratio: 3/2" alt="Hero">
```

**Why this is bad:** fragile per-breakpoint, inconsistent across reuses of the same image, and subject to the definite-width caveat above. Use `width`/`height` attributes, or a class-based stylesheet rule on a block-level element.

## References

- https://web.dev/articles/optimize-lcp
- https://web.dev/articles/fetch-priority
- https://web.dev/articles/serve-responsive-images
- https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/loading
