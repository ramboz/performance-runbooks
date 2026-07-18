# Chrome Performance Audit

This document is meant as a quick overview of how to leverage the tools built directly into your Chrome browser to debug performance issues and identify opportunities of optimizations in your website code.

> **Note:** the Performance panel was significantly redesigned in 2024/2025. It absorbed the old _Lighthouse_-style insights and the _Web Vitals_ extension functionality, and its landing page now shows your Core Web Vitals live. If you last used it a few years ago, it's worth re-reading this walkthrough.

## The "Performance" panel

The most common tool to use is the "Performance" panel in the Developer Tools. This will give you a comprehensive overview of how your page loads and highlight the different key events and areas of concern for you.

### How to access the feature?
To access it:
1.	Open your developer tools
2.	Click the "Performance" tab

<!-- TODO(screenshot): recapture with the current DevTools UI -->
![Chrome DevTools Performance Audit](./assets/devtools-performance.png)

## Live Core Web Vitals (no recording needed)

Before recording anything, the Performance panel landing page now shows a [live view of your local Core Web Vitals](https://developer.chrome.com/blog/devtools-realtime-cwv) — LCP, CLS and INP update in real time as you load and interact with the page:

- Your **local** values are shown next to the **field data** for the page and origin (pulled from the public CrUX API), so you immediately see whether your machine's experience matches what real users get.
- Interact with the page and watch the INP value update per interaction — this is the quickest way to reproduce a bad interaction that the field data flags.
- This replaces the deprecated standalone [Web Vitals extension](https://developer.chrome.com/blog/web-vitals-extension).

<!-- TODO(screenshot): capture the live metrics landing page (local + field CWV side by side) and save as assets/devtools-performance-live-metrics.png, then uncomment:
![Live Core Web Vitals in the Performance panel](./assets/devtools-performance-live-metrics.png)
-->

## Network and CPU throttling
We typically focus on mobile performance for PageSpeed Insights, so in order to obtain similar results, we usually need to "simulate" a slower device by throttling the CPU and network speeds.
1.	Go to the "Performance" tab
2.	Click the cogwheel icon on the right side below the close icon for the Dev Tools
3.	Change the throttling settings in the CPU and Network

For the CPU, prefer the **calibrated presets** ("Low-tier mobile" / "Mid-tier mobile"): DevTools benchmarks your machine and computes the right multiplier for you, instead of you guessing whether 4x or 6x matches a real device. If the calibrated presets are not offered, a fixed 4x–6x slowdown remains a reasonable approximation of what PageSpeed Insights simulates.

For the network, use **Slow 4G** (this is the preset formerly named "Fast 3G" — it was renamed, the behavior is the same).

<!-- TODO(screenshot): recapture showing the calibrated CPU throttling presets and renamed network presets -->
![Configuring the Performance Audit](./assets/devtools-performance-config.png)

## Running an audit
Once you have the audit configured with throttling (if needed), you can go ahead and run it.
1.	Open a new incognito window (so you avoid performance noise from various extensions, etc.)
2.	Click the round arrow icon on the top left (i.e. Start profiling and reload page)
  ![Running the Performance Audit](./assets/devtools-performance-run.png)
3.	Wait for the profiler to finish capturing the page load

If the profiler finishes before your page is fully loaded, your page likely takes too long to load. You can then instead:
-	manually start a new audit using the record button on the left of the one above
-	manually force reload your page
-	once the page is done loading, click the button again to stop the profiler

After the run is done, you should have something like this:

<!-- TODO(screenshot): recapture with the current DevTools UI (incl. the Insights sidebar) -->
![Performance Audit Results](./assets/devtools-performance-results.png)

Here are the relevant bits in a nutshell:

![Performance Audit Highlights](./assets/devtools-performance-highlights.png)

## The Insights sidebar

The recorded trace now comes with an **Insights** sidebar that automates a lot of the analysis below. The most useful ones:

- **LCP by phase**: breaks the LCP down into TTFB / resource load delay / resource load duration / render delay, and points at the LCP element (see [LCP](./lcp.md))
- **LCP request discovery**: tells you if the LCP image was discovered late, lazy-loaded, or missing `fetchpriority=high`
- **Render blocking requests**: lists the resources that delayed first paint
- **Layout shift culprits**: points at the elements that shifted and their likely cause (see [CLS](./cls.md))
- **INP by phase**: input delay vs. processing vs. presentation delay for the slowest interaction (see [INP](./inp.md))
- **3rd parties**: main-thread and network cost per vendor (see [MarTech](./martech.md))
- **Forced reflow**: JS that repeatedly forces synchronous layout

Clicking an insight highlights the relevant events in the flame chart, which makes the manual analysis below considerably faster. Still, knowing how to read the raw trace remains essential for anything the insights don't cover.

<!-- TODO(screenshot): capture the Insights sidebar on a recorded trace and save as assets/devtools-performance-insights.png, then uncomment:
![Insights sidebar in the Performance panel](./assets/devtools-performance-insights.png)
-->

## Analyzing the results

### FCP/LCP
Zooming in on the report above, we can see the FCP (_First Contentful Paint_) and LCP (_Largest Contentful Paint_) events in the Timings section, as well as a green bar in the timeline at the top:

![FCP in Performance Audit](./assets/devtools-performance-fcp.png)

Anything to the left of this should be what is happening in the "eager" phase of the page load, and this is where we'd need to put our focus to improve that particular metric in the PageSpeed report.

Let us look at a different example to see how we'd identify optimization opportunities:

![Bad FCP example](./assets/devtools-performance-fcp-bad.png)

Here we can see that we have a long running request for `/categories` that is render-blocking for the LCP. If we go to the "Network" tab, find the request and check its timings, we see the following:

![Render-blocking API call](./assets/devtools-performance-fcp-bad2.png)

That particular request is to a reverse-proxy to a different origin than the AEM site, essentially a non AEM service running on the same hostname but different path name. We can see from the details that the TTFB (_time to first byte_) is 1.9s. So the browser is essentially just waiting for that request to complete before it can render the LCP and the rest of the page.
We have several possible approaches to explore:
1.	Can we move up the call to that resource in the page load cycle, possibly downloading it in parallel with the previous set of other JSON requests (the other small gray boxes that precede it)?
2.	Most of the time spent on the request is waiting on the server to respond as can be seen in the Network tab when we select that particular request.
    - Can we speed up that request on the server-side?
    - Can we leverage some caching on the server to speed up follow-up requests?
    - Can we maybe even cache this request directly on the AEM infrastructure?
    - Can we cache it client-side for the duration of the user session?

### TBT
_Total Blocking Time_ is triggered when any JavaScript execution time takes longer than 50ms. And any time spent above that threshold is counted toward TBT (i.e. a 51ms task thus accounts for 1ms of TBT).

Zooming in on the initial report above, we can see the TBT as red bars in the timeline at the top, as well as red corners on the bars for the JS executions:

![TBT in Performance Audit](./assets/devtools-performance-tbt.png)

Zooming in even further, we'll notice that this particular "long task" is spent on doing page layout.

![Long Layout Task in Performance Audit](./assets/devtools-performance-tbt2.png)

These are usually more complex to tackle, so let us look at a different example to see how we'd identify optimization opportunities:

![TBT in Performance Audit](./assets/devtools-performance-tbt3.png)

Most of the TBT that impacts the PageSpeed is usually located before the delayed phase. In the example above, this gives us 3 possible TBTs reported, with the 2nd one being on layout tasks (purple bar), so we'll ignore it. This leaves us with 2 opportunities, and we'll focus on the 1st one:

![Long JS Task in Performance Audit](./assets/devtools-performance-tbt4.png)

You can click any of the bars to get a reference to the method that it represents and then jump directly to its source. From there you can:
1.	Try to identify if you see repeating patterns of execution that could be simplified or where you could possibly cache the result instead of repeatedly run complex computations
2.	Identify if there is any long method execution at the bottom of the stack which would represent a single "leaf" method that accounts for a long execution and could be potentially optimized
3.	Consider moving that particular CPU intensive task to a worker to offload the main thread, or breaking it up with `scheduler.yield()` (see [TBT](./tbt.md))

Here is another example:

![Long JS Task in Performance Audit](./assets/devtools-performance-tbt5.png)

Here we can see 2 long tasks happening right before the LCP.

Zooming in a bit, we can see that the source of the long JS tasks is gtm.js (Google Tag Manager), which is typically part of the marketing technological stack. These are typically not relevant for the immediate page rendering and can be deferred to after the LCP. So the recommendation here would be to move the gtm instrumentation to the end of the lazy phase or even better in the delayed phase.

![MarTech TBT in Performance Audit](./assets/devtools-performance-tbt6.png)

### INP

TBT tells you the main thread was busy; INP tells you a real interaction was slow. To debug interactions:

1.	Start a recording (without the page-reload option)
2.	Perform the slow interaction (click, tap, keypress)
3.	Stop the recording and look at the **Interactions** track: each interaction shows its total duration, broken into input delay (waiting for the main thread), processing (your event handlers) and presentation delay (layout + paint)
4.	The **INP by phase** insight points you at the slowest interaction directly; the flame chart below the interaction shows exactly which scripts ran

See the [INP runbook](./inp.md) for the fixes matching each phase.

<!-- TODO(screenshot): capture the Interactions track with an expanded slow interaction and save as assets/devtools-performance-inp.png, then uncomment:
![Interactions track in the Performance panel](./assets/devtools-performance-inp.png)
-->

### CLS

_Cumulative Layout Shift_ happens when an element is rendered on the page and it forces the next elements to be pushed around to make space for it. This can be for instance an image that is loaded inside a paragraph of text and pushes the text down, or a block/widget that is injected asynchronously inside the page above the content that is currently rendered. Loading of custom fonts also have a tendency to change the text length and paragraph heights and usually lead to CLS if no specific optimization is done.

Here is an example of CLS:

![CLS in Performance Audit](./assets/devtools-performance-cls.png)

The CLS is shown as vertical purple bars on the Layout Shifts axis. And if you click it, you'll have some more details in the summary panel at the bottom. The **Layout shift culprits** insight will also directly list the shifting elements and their likely root cause (unsized image, injected element, web font). Typically, any score >0.01 is something we'd want to look at to reduce the impact on the PageSpeed score.

![CLS Details in Performance Audit](./assets/devtools-performance-cls-details.png)

Clicking the purple bar should also highlight the actual element that was moved around on the page.

Finally, you can also hover the screenshot timeline at the top to visually see what changed before and after the CLS.

![CLS Screenshot in Performance Audit](./assets/devtools-performance-cls-screenshot.png) ![CLS Screenshot in Performance Audit](./assets/devtools-performance-cls-screenshot2.png)

Here we see that we had a lazy-loaded list that returned no results, but the fallback content is taking less vertical space than the loading animation, so the content that follows ends up shifting up. If this had a call-to-action button for instance, we'd risk the button moving under the user's finger before it was clicked.

Some techniques that can be used to mitigate this:
1.	Reserve the vertical space via CSS so that lazy-loaded elements don't cause the content below it to be repositioned.
2.	Make sure fallback content uses the same real estate as the expected regular content
3.	If using custom fonts, use proper font-sizing on a fallback font to reserve the space before the new font is applied.
4.	Leave enough free space horizontally so that injected buttons, icons, etc. don't force text to wrap to the next line


## Resources to dig deeper

-	Chrome DevTools Performance panel
  - https://developer.chrome.com/docs/devtools/performance
  - https://developer.chrome.com/blog/devtools-realtime-cwv
  - https://www.debugbear.com/blog/devtools-performance
- [TTFB](./ttfb.md)
- [FCP](./fcp.md)
- [LCP](./lcp.md)
- [TBT](./tbt.md)
- [INP](./inp.md)
- [CLS](./cls.md)
