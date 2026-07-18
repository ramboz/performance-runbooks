# Layout stability

> **Metrics:** [CLS](../cls.md)

## What this addresses

CLS is caused by elements that change size or position after first render. This runbook is a **router**: identify the shifting element from attribution data (Lighthouse element attribution, `layout-shift` entries' `sources`, RUM `largestShiftTarget`), classify its root cause, then apply the matching fix:

| Root cause | Fix |
|---|---|
| Unsized image | [Images](./images.md) — `width`/`height` attributes |
| Web font swap (FOIT/FOUT) | [Fonts](./fonts.md) — `font-display` + size-adjusted fallback |
| Dynamically inserted content (banners, ads, embeds) | Reserve the container's space (below) |
| Async third-party widget injected into an unsized container | Reserve the embed container (below) |
| Content revealed/expanded by JS (consent banner, accordion, menu) | Render at final size, animate compositor-only properties (below) |
| Hydrated default state differs from the static/SSR layout | Align the initial state with the hydrated default (below) |
| Sticky header/nav that detaches on scroll | Reserve the collapsing wrapper's height (below) |
| Scrollbar appearing when async content makes the page scrollable | `scrollbar-gutter: stable` (below) |

If the shifting element can't be identified, **don't guess** — a reservation on the wrong element is causally inert. Capture attribution first (see [debug layout shifts](https://web.dev/articles/debug-layout-shifts)).

### Diagnostic trap: the amplifier is not the cause

Attribution often blames the *biggest* shifted element, not the one that moved first. A huge decorative element (a full-bleed section background, an oversized absolutely-positioned pseudo-element) that gets pushed down by late-arriving content above it scores an enormous shift area — but it's the **amplifier, not the cause**. Reserving space on *it* does nothing. Find what pushed its container (a lazy image, an async embed, a hydrating panel above it), reserve *that* upstream space, and the amplifier stops moving.

Similarly, when the blamed element's before/after rects look nearly identical but a shift still scores, the mover is usually a *wrapper* changing height somewhere above — diff element box metrics between the two states to find it.

## When to apply / when to skip

**Apply when:**

- Attribution identifies a specific shifting element, and its root cause matches a category above

**Skip when:**

- No element attribution — CLS score known but no element identified; capture attribution first
- Root cause is a diffuse "complex layout reflow" with no single offending element — investigate manually rather than shimming

## Recommended approaches

### Reserve space for dynamically inserted content

```css
.banner-slot { min-height: 90px; }
@media (min-width: 768px) { .banner-slot { min-height: 120px; } }
```

Use the actual rendered height per breakpoint — a partial reservation still shifts by the difference, and `min-height: 0` reserves nothing at all. For embeds with a fixed ratio, `aspect-ratio` works too:

```css
.video-embed { aspect-ratio: 16 / 9; width: 100%; }
```

### Reserve the container of async third-party widgets

A vendor script (reviews carousel, social feed, chat, booking iframe) that injects its full height late shifts everything below it. The fix is to **reserve the host container's height** in your own CSS so the space exists before the widget arrives — not to block the widget:

```css
/* The embed host div is in your markup; the vendor fills it late → reserve its box */
.reviews-widget-host { min-height: 376px; } /* ≈ rendered height; tune per breakpoint */
```

### Reveal or expand content without shifting layout

Hiding content and revealing it later — a consent banner, tab panel, accordion, menu — is the most common post-load CLS source after images. Two flavors of the same mistake:

- **Animated grow-open** (jQuery `.show(duration)` / `.slideDown()` / anything tweening `height`/`width` from 0) — the box grows over many frames, each frame a layout shift
- **A bare `display: none → block` swap** on hydration or interaction — one shift of the element's full height

**The fix: render at final size, reveal with compositor-only properties.** Keep the element in layout at its final size (or take it out of flow with `position: fixed/absolute` so it never displaces siblings), and toggle visibility with a class that animates only `opacity`/`transform`:

```css
.cookie-banner {
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 200ms ease, transform 200ms ease;
}
.cookie-banner.is-visible { opacity: 1; transform: none; }
```

```js
banner.classList.add('is-visible');   // Good — class toggle, compositor-only animation
$('.cookie-banner').show(400);         // Bad  — tweens the box open from 0 (CLS every frame)
```

**The `display` gotcha:** you can't transition `display: none ↔ block` (a discrete property) — which is *why* developers reach for JS height tweens, and why those tween layout. Modern browsers can transition it declaratively with `@starting-style` + `transition-behavior: allow-discrete`:

```css
.panel { display: none; opacity: 0; transition: opacity 200ms, display 200ms allow-discrete; }
.panel.open { display: block; opacity: 1; }
@starting-style { .panel.open { opacity: 0; } }
```

The element must still reserve its space (or be out of flow) so revealing it doesn't push siblings.

**Can't rebuild the vendor code yet?** The minimal interim fix is dropping the animation duration so the element paints at final size in one frame — e.g. `.show(400)` → `.show()`. That alone can zero out a consent banner's CLS contribution.

### Align the hydrated default state with the static layout

Tabbed modules, accordions, and "default choice" UIs often render one static state and hydrate into another: the default panel ships at `height: 0` or `display: none`, hydration selects it, and it grows to full size, pushing everything below. The blamed element is usually the *victim* below it; the panel growing from `0` in the shift's `sources` is the real cause.

Treat it as an initial-state contract bug: render the default active panel in the initial HTML at final geometry, or reserve its slot before first paint:

```html
<section class="tabs" data-default-panel="first">
  <div id="first" class="tab-panel is-active">…</div>
  <div id="second" class="tab-panel" hidden>…</div>
</section>
```

```css
.tabs { min-height: 392px; } /* the active panel's rendered height, per breakpoint */
.tab-panel[hidden] { display: none; }
```

Don't rely on a DOMContentLoaded-time reservation — that mutation lands after first paint and can *create* the shift you're trying to remove. If the panel must wait for data, ship a same-size skeleton and animate only `opacity`.

### Reserve the wrapper of a sticky/fixed header

A nav that switches to `position: fixed` on scroll (or toggles a `sticky` class) is a distinct, easily-missed CLS source. The trap is a **two-step, two-frame swap**:

1. The nav goes `fixed`, leaving normal flow — its in-flow wrapper collapses from full height to 0, and everything below jumps **up**
2. A compensating `padding-top` is added a frame later, and everything jumps back **down**

Each step is a separate shift of roughly the header height, it recurs on every scroll-threshold crossing (scroll shifts are *not* excluded by `hadRecentInput`), and the obvious fixes — removing the padding, hiding the fixed nav — are all inert, because the mover is the **wrapper collapsing**, not the padding.

```css
/* Reserve the wrapper's height so the nav detaching is layout-neutral */
.site-header-wrapper { min-height: 132px; }  /* = the nav's rendered height */
/* Remove the now-redundant scroll-toggled compensation */
.main-content { padding-top: 0; }
```

Better still: `position: sticky; top: 0` instead of `fixed` + a JS spacer — sticky keeps its space in normal flow, so sticking never reflows.

### Stabilize the scrollbar

```css
html { scrollbar-gutter: stable; }
```

When async content makes the page scrollable, the classic scrollbar consumes ~15px and every element shifts left. [`scrollbar-gutter: stable`](https://developer.mozilla.org/en-US/docs/Web/CSS/scrollbar-gutter) reserves the space at first paint — a cheap, universal fix for a class of CLS that's otherwise hard to attribute.

## Anti-patterns

### `min-height: 0` (or a guessed partial value) on a dynamic container

```css
/* Bad */
.banner-slot { min-height: 0; }
.other-slot  { min-height: 30px; } /* actual content is 90px */
```

**Why this is bad:** zero reserves nothing; a partial value still shifts by the difference. The whole point is to claim the *actual* space before the content arrives — measure the rendered height.

### Animating layout properties

```css
/* Bad — every frame re-runs layout and scores as a shift */
.menu { position: absolute; top: -100%; transition: top 300ms ease; }
.menu.open { top: 0; }
```

**Why this is bad:** `top`/`left`/`width`/`height` are layout-affecting — animating them forces re-layout every frame, counting toward CLS *and* burning main-thread time. Use `transform` (translate/scale), which runs on the compositor:

```css
.menu { transform: translateY(-100%); transition: transform 300ms ease; }
.menu.open { transform: translateY(0); }
```

See [MDN's animation-type data](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animated_properties) for which properties trigger layout.

### Shimming the amplifier instead of the cause

Reserving space on the big element that *scored* the shift, when it was pushed by late content above it. The shim is causally inert — the reservation must land on the element that actually changes size/position first. Re-read the diagnostic trap above.

### Fixing a loading-sequence bug with per-element shims

When whole page sections grow from placeholder height because a loading/reveal gating contract broke (sections meant to stay hidden until styled/decorated now sit in flow and grow as they load), a `min-height` shim on one container fixes nothing — and gating sections back with CSS alone can hide the LCP element and regress LCP instead. Fix the loading sequence itself: reveal the above-the-fold section only when it's fully decorated, keep below-fold sections gated until loaded. This is an architecture fix on the shared frontend, not a per-page patch.

## References

- https://web.dev/articles/optimize-cls
- https://web.dev/articles/debug-layout-shifts
- https://developer.mozilla.org/en-US/docs/Web/CSS/scrollbar-gutter
- https://developer.chrome.com/blog/entry-exit-animations (discrete-property transitions / `@starting-style`)
