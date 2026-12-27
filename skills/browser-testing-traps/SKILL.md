---
name: browser-testing-traps
description: Shows where a live web page, a hidden tab, a sized iframe or a browser tool gives a convincing but wrong reading, and how to prove a probe before believing it. Use this skill before measuring, checking or debugging anything in a real or scripted browser (Claude in Chrome, DevTools, CDP, Playwright, headless Chrome), and when a result there looks odd, such as an animation that seems stuck, a style that seems not to apply, a click, key or focus ring that does nothing, CSS that looks unused, a layout that differs in an iframe, a consent banner that never shows, or a check that finds nothing wrong. Also use it for an accessibility or contrast check, a visual comparison of two versions and a sweep over many pages, even if nobody mentions a trap. Not for writing an end-to-end test suite, scraping a site or building a page.
license: MIT
---

# Browser testing traps

Each trap is a case in which a page, a frame or a tool gave a convincing answer that was wrong. The trap comes first, then its fix.

## Rules for every reading

These rules hold for a quick look too. That a result is plausible is no reason to skip them: every trap below was plausible.

1. **See the probe fail before you trust a clean result.** Plant the fault it looks for and watch it being reported. Otherwise "nothing found" and "nothing inspected" look the same.
2. **Compare a version with itself first (A/A).** Whatever differs there is noise of the setup, not an effect of the change.
3. **Undo each change to the page and assert that the reading is back where it began.** If it is not, the run is void: measure again in isolation instead of explaining the result.
4. **Say what was observed and what is inferred.** Name a cause only after that one thing was varied alone.

## Before the first reading

Run this in the page, and again after a long pause:

```js
(async () => {
  let frames = 0;
  let next = requestAnimationFrame(function count() {
    frames += 1;
    next = requestAnimationFrame(count);
  });
  await new Promise((resolve) => { setTimeout(resolve, 1000); });
  cancelAnimationFrame(next);
  return {
    visibility: document.visibilityState,
    focused: document.hasFocus(),
    framesPerSecond: frames,
    mediaWidth: innerWidth,
    layoutWidth: document.documentElement.clientWidth,
  };
})();
```

- **`hidden`, or only a few frames a second**: nothing that depends on a frame is valid. Ask the user to bring the window to the front.
- **`focused` is false**: no reading of focus is valid.
- **A width you did not expect**: you are measuring another breakpoint.

Put `document.hasFocus()` into the same call as each focus reading and a frame count into each arm of anything timed, since the user goes on working in other windows.

**Words used here.** The *extension lane* is Claude in Chrome, in the user's own browser and profile. The *CDP lane* is a separate Chrome, mostly headless, driven over the DevTools Protocol, also through Playwright or Puppeteer. An *arm* is one side of a comparison. A *tier* is the range between two breakpoints. An *opponent* is another rule that sets the same property on the same element. A declaration *lands* when it decides the computed value, and it is *free* when nothing changes without its `!important`. *De-importanting* is taking the `!important` away to test that. A *kill* is a rule added for the test that switches something off, such as every transition. A *census* reads one property off every element.

## Traps by task

Each section names a file. Read it before you start on such a task, and when a reading does not fit: it holds the other traps of its kind and the mechanism behind all of them.

### Tab, frames and transitions

Read [tab-and-timing.md](references/tab-and-timing.md) before timing or sampling an animation, a transition, an observer or a paint. It also explains two identical animations a frame apart, a `matchMedia` listener that comes late and an image slot that flashes empty.

- **A tab the extension opens itself starts unfocused in the background, where frames, observers and focus stand still** → measure in the tab that is in front, and let only one agent drive a tab at a time.
- **A hidden tab never fires `requestAnimationFrame` and reports no `ResizeObserver`, so what a library schedules on a frame never happens and the page looks finished** → read `visibilityState` first, and again after a few seconds before calling anything unmeasurable.
- **A tab can read `visible` and focused while its window is not in front, and then draws about two frames a second, so an animation reads stuck** → count the frames before timing anything.
- **A transitioned property reads its pre-change value right after a change, and in a hidden tab however long you wait** → `el.getAnimations({subtree: true}).forEach(a => a.finish())`, and assert that nothing is still `running` before reading.
- **Text is measured before the fonts load** → `await document.fonts.ready`.

### Focus, keys, touch and dialogs

Read [focus-and-input.md](references/focus-and-input.md) before judging a focus ring, a key, a tap, a hover, a form field or an open dialog. It also explains an Escape that looks dead, a dropdown that Tab skips and a press colour that never shows.

- **`:focus` and `:focus-visible` match only while the window has system focus, though `.focus()` sets `activeElement` either way** → discard a focus reading without `document.hasFocus()`; in the CDP lane use `Emulation.setFocusEmulationEnabled`.
- **A CDP `keyDown` for Enter without `text` activates nothing, so the control seems to ignore the key** → send `text: '\r'` with it, and assert the change the key was to make.
- **A tap sent while the page still glides from a swipe is a `touchstart` without a `click`, so the control seems dead** → wait until `scrollY` holds still.
- **An accessibility tree read under a modal dialog shows everything outside it as role `none`** → assert that no `dialog:modal` is open before reading names or roles.

### Caches, cookies, history and fonts

Read [network-and-state.md](references/network-and-state.md) before reading a reload, a Back, a header, a redirect, a font request or a state that a cookie decides. It also explains a Back that lands in the wrong place and `Loading chunk failed`.

- **A Back that the page cache did not restore can load a days-old body from the HTTP cache** → read `transferSize` and `deliveryType`, and set a marker on `window` before leaving to detect a restore.
- **A same-origin `fetch()` sends the preference cookies, so it returns the user's variant and not the default** → fetch with `credentials: 'omit'` and `cache: 'no-store'`.
- **A probe that parks state in `localStorage` leaves it in the user's profile for good** → keep it on `window`, or remove every key before navigating away.

### Consent banners and ads

Read [consent-and-ads.md](references/consent-and-ads.md) before opening, answering or bypassing a consent banner, and before any reading on a page with ads. **Never click an ad, in any lane.**

- **A consent given on a page that prints an ad loader sends real ad requests, with no ad slot in sight too** → consent on a page without the loader and read the others through `fetch()`.
- **A script that detects bots takes headless Chrome for a crawler, so the consent dialog never opens and its services load as if consented** → override the user agent with `HeadlessChrome` replaced by `Chrome`, and assert `dialog:modal` first.
- **An ad blocker in the user's profile hides common ad classes such as `.ad-slot`, so an ad reading there measures a page without ads** → measure in a clean profile.

### Browser tools

Read [tools.md](references/tools.md) before building a scripted run, and when a call fails or answers something odd. It also explains a renderer that seems frozen, a tab id that changes with each call and a window that opens in the user's own Chrome.

- **A native `alert()` blocks every later call** → in the CDP lane answer `Page.javascriptDialogOpening` with `Page.handleJavaScriptDialog`; never click such a control in the user's profile.
- **`resize_window` reports success on a maximised window and resizes nothing** → read `innerWidth` back after every resize.
- **The extension's screenshot is a JPEG, which softens a thin line like a real defect** → judge fine lines from a `zoom` crop saved with `save_to_disk`, which is a PNG.
- **`read_console_messages` shows only what scripts log after its first call, never a line the browser writes itself, such as a failed resource** → read those from `Log.entryAdded` in the CDP lane.
- **A result that looks like a cookie, a query string or a dotted version number comes back as `[BLOCKED: …]`, and any result is cut at 1,000 characters** → return lengths, booleans or cleaned values, and fetch a long reading in parts.

### Sized frames and the viewport

Read [frames.md](references/frames.md) before using an iframe or an emulated viewport to stand in for a phone or another window. It also explains a menu that overlaps the logo, a wrong tier right after `load` and a control that looks huge.

- **The window is as wide as the user's browser happens to be** → test what depends on a breakpoint in a sized same-origin iframe.
- **An iframe with a plain `width` is still cut to its container** → set `width`, `max-width: none` and `min-width`, all `!important`.
- **An iframe narrows the width features only; `hover` and `pointer` stay the desktop's** → test a touch gate with `Emulation.setTouchEmulationEnabled`, or read it from the stylesheet.
- **A short frame lands in another height tier without a sign** → give it the height of the window it stands for.
- **A frame parked off-screen never intersects and never lazy-loads** → keep it on-screen, or pass the frame's own document as the observer's `root`.
- **Two frames of the same page can disagree on computed values until they are laid out again** → run A/A and force a full relayout before comparing them.
- **Headless `--window-size` sets the outer window, not the viewport** → use `Emulation.setDeviceMetricsOverride` and assert `innerWidth`.

### CSSOM and the cascade

Read [cssom.md](references/cssom.md) before editing rules in the page, staging a state, comparing computed styles or testing whether a declaration does anything. It also explains a shorthand that vanishes when it is set again and a margin that reads `0px` although it moves the box.

- **Every `CSSStyleRule` has a `cssRules` list, truthy even when empty, so a walk that recurses and continues skips all style rules** → visit rules with `selectorText` first, then recurse only into a non-empty `cssRules`.
- **`querySelectorAll` ignores `@media`, and returns nothing for a selector with `::before`, without an error** → test the media condition apart, and query the host and pass the pseudo-element to `getComputedStyle`.
- **Setting `rule.mediaText` changes nothing and throws nothing** → write `rule.media.mediaText` and read `conditionText` back.
- **`getComputedStyle(el).cssText` is an empty string in Chrome, so a comparison of it passes every element** → compare the properties one by one.
- **Staging `:focus-visible` without `:focus` can show a ring that no user sees** → stage both, finish the animations, and confirm a defect with real focus.

### Geometry

Read [geometry.md](references/geometry.md) before checking clipping, overflow, overlap, fit, painted colour or a layout shift. It also explains a cut corner that reads as fitting and a crop of the wrong part of the page.

- **`content-visibility: auto` leaves an off-screen block without layout, so all in it seems to overflow** → switch it to `visible` for a geometry sweep or a comparison.
- **`scrollWidth > clientWidth` on the root misses an overflow that a wrapper with `overflow: clip` cuts** → walk the elements for boxes past the right edge.
- **An element inside a closed `<details>` has a non-zero box** → test `checkVisibility()` before counting it as rendered.

### Local files on live markup

Read [offline.md](references/offline.md) before running an undeployed script or stylesheet against a live page, through a frame, a mirror or interception. It explains a component that never starts, a fragment link that replaces the whole document and a race that shows in no run.

### Sweeps, audits and accessibility checks

Read [coverage.md](references/coverage.md) before a sweep, an audit, a search for unused CSS or an axe-core run. It names the widths, text sizes, states and pages without which "no problems" means little.

- **A search for unused CSS over the obvious pages reports live rules as dead** → add an empty result, each template that alone serves some selectors, a page with each rare component, and a wide control run.
- **A sweep at familiar widths misses whole tiers** → derive the widths from the media queries of the served stylesheets.
- **axe reports `color-contrast` violations that are not there for off-screen content** → run it again on one element in full view and check the computed colours.

### Finding the cause and comparing fixes

Read [candidates.md](references/candidates.md) before choosing between fixes for something a visitor sees, or trying one on the page. It shows how to find the first step at which the state is wrong and how to try every fix on the page before ruling one out.

## What a project adds

If the project has `.claude/skill-notes/browser-testing-traps.md`, read it now. A trap that only this project meets, such as one of its own widgets, plugins or pages, belongs there and not into this skill.
