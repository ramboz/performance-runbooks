# Third parties

> **Metrics:** [LCP](../lcp.md), [INP](../inp.md), [TBT](../tbt.md), [CLS](../cls.md)
>
> Companion to the [MarTech](../martech.md) runbook — that one catalogs the ecosystem and the measurement tools; this one is the decision procedure for *when deferring is safe* and the loading patterns that follow from it.

## What this addresses

Third-party scripts (analytics, tag managers, consent, A/B testing, chat, ads, social) compete with first-party resources for bandwidth and main-thread time. The fix is to defer or async **safely** — not to blanket-defer everything. Some third parties are unconditionally defer-safe, some are conditionally safe depending on the surrounding architecture, and a small set must stay synchronous no matter what.

## Deferral-safety classification

Classify every third-party script into one of three buckets *before* touching its loading:

| Unconditionally defer-safe | Conditionally defer-safe (architecture-dependent) | Do NOT defer |
|---|---|---|
| Late-loaded marketing pixels (newsletter, social) | **Consent managers** — defer-safe *if* all tracking is consent-gated (queued behind a consent event). If any tracker fires regardless of consent state, consent must run synchronously first. | **A/B testing & personalization** without anti-flicker handling (Optimizely, VWO, Adobe Target, AB Tasty, …) — variants applied after paint cause a visible content flash and CLS |
| Social share widgets (facade- or lazy-loaded) | **Analytics** — defer-safe *if* consent-gated (or no consent requirement applies) | Anti-fraud / bot-detection scripts the vendor requires to be synchronous |
| Session replay, heatmaps | **Live chat** — most modern widgets tolerate late init; check vendor docs for session-state caveats | |

Two structural caveats before editing anything:

- **Tag-manager-injected scripts can't be fixed in markup.** If the script tag is created at runtime by a tag manager (GTM, Adobe Launch, Tealium), editing the rendered markup does nothing — the fix is a rule change inside the tag manager.
- **Unfamiliar script?** Don't guess its bucket — a wrong defer on a consent or personalization script is a compliance or UX incident, not just a perf regression.

## When to apply / when to skip

**Apply when:**

- The script is classified defer-safe (unconditionally, or its architectural condition is verified)
- The script is loaded from markup or code you control

**Skip when:**

- The script is in the "do NOT defer" bucket
- It's injected by a tag manager — route the change through the tag manager instead
- Its behavior under late init is unknown — verify with vendor docs first

## Recommended approaches

### Defer or async independent scripts

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=..."></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

The async SDK is fully independent; the inline initializer only pushes into a queue (`dataLayer`) that the SDK drains when ready. This queue-first shape is what makes async safe — it's the pattern to look for (or to build) whenever ordering matters.

### Delay below-the-fold and non-UI third parties past load

```html
<script>
  window.addEventListener('load', () => {
    setTimeout(() => {
      const s = document.createElement('script');
      s.src = 'https://chat.example.com/widget.js';
      document.body.appendChild(s);
    }, 3000);
  });
</script>
```

Chat widgets, session replay, and marketing pixels don't need to compete with the LCP image. A load-plus-delay (or first-interaction/idle trigger) keeps them entirely out of the critical window.

### Gate tracking behind consent — queue-and-flush

The compliant *and* fast pattern: trackers wait for the consent manager's event instead of firing immediately:

```html
<script async src="https://consent-vendor.example.com/stub.js"></script>
<script>
  window.consentReady = new Promise((resolve) => {
    window.addEventListener('consent:granted', resolve, { once: true });
  });
  consentReady.then(() => {
    const s = document.createElement('script');
    s.src = 'https://analytics.example.com/analytics.js';
    document.body.appendChild(s);
  });
</script>
```

With gating in place, the consent banner itself can load async/deferred (and be styled so it doesn't become the LCP element or shift content — see [images](./images.md#recognize-the-consent-dialog-as-lcp-situation) and [layout stability](./layout-stability.md)).

### Split the monolithic tag container

A single all-in-one container is the canonical everything-or-nothing anti-pattern: it can't be deferred because *one* tag inside it is consent- or UX-critical, so every tag loads at the most expensive moment. Split by criticality:

```text
container 1: consent + A/B testing        → synchronous, before first paint
container 2: UX essentials (personalization, fonts) → defer
container 3: analytics                    → after load
container 4: nice-to-have (surveys, pixels) → idle / first interaction
```

While splitting, prune: redundant analytics vendors and orphaned tags are the cheapest bytes you'll ever save (see [MarTech](../martech.md)).

### Gate third parties to the pages that need them

Conversion tracking on the checkout funnel only; social widgets off the legal pages; A/B testing only where experiments actually run. Every script dropped from a template is a 100% improvement for that template.

### Self-host or proxy stable third-party SDKs

When an SDK's bytes are stable, serving it from your own origin removes a DNS + TLS + connection-slot cost and puts caching under your control. The trade-off: you own version currency now. Suitable for SDKs that change rarely; not for tag payloads that change per-campaign.

## Anti-patterns

### Deferring A/B testing or personalization scripts

```html
<!-- Bad -->
<script defer src="https://cdn.abtest-vendor.example.com/js/123.js"></script>
```

**Why this is bad:** the variant applies *after* the original content painted — users see the control flash, then the swap (FOOC), which is visible churn and counts toward CLS, and can skew experiment/analytics attribution. These scripts must run before first paint when they control above-the-fold content. If their cost is unacceptable, the fix is reducing what they control (below-fold-only experiments, server-side experimentation) — not a load attribute.

### Deferring the consent banner while tracking fires immediately

```html
<!-- Bad -->
<script async src="https://consent-vendor.example.com/stub.js"></script>
<script src="https://analytics.example.com/analytics.js"></script>
```

**Why this is bad:** the pageview fires while the banner is still loading — before the user could accept or reject. The failure mode is not "consent is async"; it's "tracking isn't gated." With queue-and-flush gating, async consent is fine and compliant. Without it, consent must load synchronously *ahead of* tracking — and your LCP pays for the compliance gap.

### Preconnecting to deferred third-party origins

Covered in [critical rendering path](./critical-path.md#preconnecting-to-deferred-origins-or-everything-on-the-page): if a script is deferred past LCP, warming its connection during the LCP window is pure waste. Deferral safety and preconnect eligibility are two views of the same classification — a script in the defer bucket should never be in the preconnect list.

### Reaching for Partytown as a silver bullet

**Why this is a trap:** sandboxing third-party JS in a Web Worker sounds ideal, but many vendors touch APIs the worker must proxy synchronously (DOM events, `document.cookie` for consent), and the proxy round-trips themselves accumulate into TBT. Worth evaluating per-script; not a default fix. The splitting + gating + delaying patterns above are more reliable — and server-side tagging (see [MarTech](../martech.md)) removes the client cost altogether.

### Editing tag-manager-injected script tags in markup

**Why this is futile:** the tag manager re-injects the script on every page load; your markup edit changes nothing it controls. Route the change through the tag manager's own rules (load trigger, consent condition, priority).

## References

- https://web.dev/articles/optimizing-content-efficiency-loading-third-party-javascript
- https://web.dev/articles/third-party-facades
- https://developers.google.com/tag-platform/tag-manager/server-side
- https://3rdparty.io/
