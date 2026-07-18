# Fonts

> **Metrics:** [CLS](../cls.md), [LCP](../lcp.md), [FCP](../fcp.md)

## What this addresses

Custom fonts ship over the network. While they load, the browser needs a fallback strategy:

- **Without `font-display`**, browsers default to `block` — text is invisible (FOIT) for up to ~3s before falling back. If the LCP element is a heading, this directly delays LCP.
- **With `font-display: swap`**, the fallback shows immediately and swaps to the web font once loaded. FOIT is eliminated, but the swap itself usually causes CLS — fallback glyph widths differ from the web font, so paragraphs reflow on swap.
- **With a size-adjusted fallback** whose metrics match the web font, the swap is visually invisible — eliminating both FOIT and the residual CLS.

There are three independent font concerns, and they're often conflated:

1. **Swap-time behavior** (`font-display` + fallback stack + size-adjusted fallback) — the CLS/LCP fix for most sites
2. **File format** (WOFF2 vs. legacy TTF/EOT/OTF) — a byte-weight concern
3. **Preloading** — a narrow follow-up technique, *not* the default fix (see below)

## When to apply / when to skip

**Apply when (any of):**

- A custom font uses the default `block` behavior (no `font-display` at all, or `font-display: block`)
- A `font-family` stack has no specific web-safe fallback before the generic family
- Font metric data is available and no size-adjusted fallback exists yet
- `@font-face` declarations still use TTF/EOT/OTF as the primary `src`

**Skip when:**

- The site uses only system fonts — nothing to do
- The CSS declaring the `@font-face` isn't yours (a third-party font service emits its own CSS) — the fix path is on the vendor side; you can still fix the *stack* in your own rules
- Everything already has `swap`/`optional`, web-safe fallbacks, and size-adjusted fallbacks

## Recommended approaches

The first three fixes are independent — apply each one whose precondition is met. A change that adds `font-display: swap` and a web-safe fallback but skips size-adjust (because metric data isn't available) is a valid partial fix; ship it.

### Fix 1: `font-display: swap` on every custom `@font-face`

```css
@font-face {
  font-family: 'Brand';
  src: url('/fonts/brand.woff2') format('woff2');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

`swap` is the universally safe default — text renders immediately in the fallback, and swaps when the web font arrives. `font-display: optional` is stricter (it *skips* the swap entirely if the font isn't loaded within ~100ms of first paint, eliminating swap CLS at the cost of fallback-only rendering for slow connections) — sometimes the right call, but it's a design-tolerance decision, not a default.

### Fix 2: a specific web-safe fallback in every `font-family` stack

```css
body      { font-family: 'Brand',      Arial,         system-ui,        sans-serif; }
h1, h2    { font-family: 'BrandSerif', Georgia,      'Times New Roman', serif;      }
code, pre { font-family: 'BrandMono',  ui-monospace, 'Cascadia Code',   monospace;  }
```

Without a specific fallback, browsers resolve `sans-serif` differently per OS — Arial on Windows, Helvetica Neue on macOS, Roboto on Android. The same page swaps to wildly different fallback typography per platform, with correspondingly different layout shifts.

### Fix 3: a size-adjusted fallback `@font-face`

When the web font's metrics are known, define a fallback whose metric overrides match — the swap becomes visually invisible:

```css
@font-face {
  font-family: 'Brand-Fallback';
  src: local('Arial');
  size-adjust: 96.5%;          /* glyphs fill the same horizontal space as 'Brand' */
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}

body { font-family: 'Brand', 'Brand-Fallback', Arial, sans-serif; }
```

**Always use a generator that reads the actual web-font metrics** — e.g. [Capsize](https://seek-oss.github.io/capsize/), [fallback font generator tooling](https://web.dev/articles/css-size-adjust), or [font-style-matcher](https://meowni.ca/font-style-matcher/). Never hand-tune the values (see anti-patterns).

### Fix 4: modern font formats (WOFF2 first)

TTF/EOT/OTF files are 30–50% larger than WOFF2 for the same glyphs. WOFF2 has ~98% browser support; WOFF covers the rest:

```css
@font-face {
  font-family: 'Brand';
  src: url('/fonts/brand.woff2') format('woff2'),
       url('/fonts/brand.woff') format('woff');
  font-display: swap;
}
```

The browser downloads only the *first* format in the `src` list it supports — so WOFF2 must come first. If only WOFF exists, shipping WOFF alone is still a meaningful improvement over TTF/EOT — don't block that fix on generating WOFF2 (`woff2_compress`, `fonttools`); flag the conversion as a follow-up.

CDN-served fonts (Google Fonts, Adobe Fonts, etc.) already negotiate formats — the format fix isn't actionable on your side. What is: the fallback stack (fix 2), and a `preconnect` to the font origin with `crossorigin` (see [critical rendering path](./critical-path.md)).

### Preload — a narrow follow-up, not the default fix

Historically, `<link rel="preload" as="font">` was *the* canonical fix for FOIT and font-swap CLS. **That story is superseded by fixes 1–3** for the common case: the size-adjusted fallback renders immediately with the right metrics at zero bandwidth cost, while a preload competes with the LCP image for bandwidth.

Preload retains a real, narrow role:

- **`font-display: optional` sites** — `optional` skips the swap if the font misses its ~100ms window, so without preload most users on slow connections never see the brand font at all. Preload is what makes `optional` actually deliver.
- **Display/branded typography** where letterform identity matters (editorial, luxury). Size-adjust matches metrics, not glyph shapes — a hero headline in a custom display face still visibly changes on swap.

When you do preload:

```html
<link rel="preload"
      href="/fonts/brand-regular.woff2"
      as="font"
      type="font/woff2"
      crossorigin>
```

`crossorigin` is required even for self-hosted fonts (the CSS Fonts spec mandates fonts be fetched with CORS) — omit it and the browser opens a second connection and downloads the font twice. Preload at most 1–2 faces, only ones used above the fold, and only with build-stable URLs (a cache-busted `?v=` href silently misses on the next deploy).

## Anti-patterns

### `font-display: block`

```css
/* Bad */
@font-face {
  font-family: 'Brand';
  src: url('/fonts/brand.woff2') format('woff2');
  font-display: block;
}
```

**Why this is bad:** `block` extends the invisible-text period to ~3s. If the LCP element is a heading, LCP is delayed by the full FOIT duration. Use `swap` or `optional`.

### Fallback stack ending in a generic family only

```css
/* Bad */
body { font-family: 'Brand', sans-serif; }
```

**Why this is bad:** the generic resolves differently on every OS, so the swap target — and therefore the shift — differs per platform, and a size-adjusted fallback can't be tuned against it. Insert a specific web-safe font before the generic.

### Size-adjusting with guessed values

```css
/* Bad */
@font-face {
  font-family: 'Brand-Fallback';
  src: local('Arial');
  size-adjust: 100%;       /* guess */
  ascent-override: 90%;    /* guess */
}
```

**Why this is bad:** wrong metric values don't eliminate the layout shift — they move it to a different moment and shape. Use a generator, or skip this fix entirely (fixes 1 and 2 are still worth shipping alone).

### WOFF listed before WOFF2

```css
/* Bad */
src: url('/fonts/brand.woff') format('woff'),
     url('/fonts/brand.woff2') format('woff2');
```

**Why this is bad:** browsers stop at the first supported format. WOFF support is universal, so WOFF2 is never reached and the larger file ships every time.

### Preloading fonts as a default FOIT/CLS fix

```html
<!-- Bad — preload added because "fonts are slow", while @font-face uses swap -->
<link rel="preload" href="/fonts/brand-regular.woff2" as="font" type="font/woff2" crossorigin>
```

**Why this is bad:** with `swap` + a size-adjusted fallback in place, preloading removes no user-visible delay — the fallback was already covering the gap — while stealing bandwidth from the LCP image during the most contention-prone window. Apply fixes 1–3 first; reach for preload only when `font-display: optional` is in play or a human has flagged a brand-critical face.

### Preloading without `crossorigin`, or with a cache-busted URL

```html
<!-- Bad -->
<link rel="preload" href="/fonts/brand.woff2" as="font" type="font/woff2">
<link rel="preload" href="/fonts/brand.woff2?v=a1b2c3" as="font" crossorigin>
```

**Why this is bad:** without `crossorigin`, the preload response can't be reused for the CORS-mode font request — the font downloads twice. With a build hash in the URL, the static href silently stops matching after the next deploy and the preload misses without any error.

### `font-display` on a `local()`-only fallback

```css
/* Bad — meaningless */
@font-face {
  font-family: 'Brand-Fallback';
  src: local('Arial');
  font-display: swap;
}
```

**Why this is bad:** `font-display` controls behavior *while a remote font loads*. A `local()`-only face has no loading window, so the descriptor does nothing except mislead readers.

## References

- https://web.dev/articles/css-size-adjust
- https://web.dev/articles/font-best-practices
- https://www.debugbear.com/blog/web-font-layout-shift
- https://seek-oss.github.io/capsize/
