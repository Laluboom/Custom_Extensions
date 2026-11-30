# TODOs

_Ranked 2026-11-30. Last cycle's #1 — the Chrome waitlist click-trap — is **done** (`0f3f633`):
`pointer-events: none` is on the base rule at `Waitlist_Display_Chrome/content.js:42` and the
`display = "none"` timeout is live at `:134-136`. Both symptoms (the invisible click-trap and the
permanently-defeated `innerText` fast path) are genuinely gone. The `WAIT_REGEX` comment request
was not done, and still can't be done from here — see task 4._

_All 7 JS files pass `node --check` (re-verified today). No syntax rot, no dependency rot — these
are unbundled content scripts with no toolchain, which is why this repo keeps working._

_**New this cycle, and it displaces everything else:** `Ctrl_Click_New_Tab` has never actually
worked for the one case it exists for. Five reviews walked past it. Details in task 1._

---

### 1. `[DONE 2026-11-30]` `Ctrl_Click_New_Tab` opens the new tab *and* navigates the current one — it never cancels the original click

This is the extension's entire purpose and it is half-broken on every site (`manifest.json:8` is
`<all_urls>`). Read `Ctrl_Click_New_Tab/content.js:60-78`:

```js
function openInNewTab(url) {
  const popup = window.open(url, "_blank", "noopener,noreferrer");
  return Boolean(popup);                 // :62
}
...
const opened = openInNewTab(url);
if (!opened) return;                     // :74  <- always returns
event.preventDefault();                  // :76  <- never reached
event.stopImmediatePropagation();        // :77
event.stopPropagation();                 // :78
```

**`window.open()` returns `null` whenever the feature string contains `noopener`.** That is
specified behaviour (WHATWG HTML `window.open()`: "if noopener is true, then return null"), not a
quirk — MDN documents it explicitly, and Chrome/Firefox/Safari have all done it since the
`noopener` feature shipped. So `Boolean(popup)` at `:62` is `Boolean(null)` → `false`, forever,
*even on the success path*. The tab opens fine; only the handle is withheld.

Consequence: the guard at `:74` reads as "don't swallow the click if we couldn't open a tab," which
is the right intent, but it fires unconditionally. The listener is `click` in **capture** phase at
`document` (`:65-80`), so it runs before the element's own handler — meaning those three
`preventDefault`/`stop*` calls are the only thing standing between you and a double navigation.
With them dead, Ctrl+clicking an SPA button runs the extension's `window.open` **and** the site's
own `onclick="location.href=..."`. You get the new tab and you lose the page you were on.

Note this only bites the button/SPA path: `extractNavigationUrl` deliberately returns `null` for
real navigable anchors (`:39-43`) because the browser already handles those natively. So the bug
lives exactly in the case the extension was written for, which is why it reads as "sort of works."

**Fix — pick one:**
- Drop `noopener,noreferrer` from `:61`, keep the `null` check (it then correctly detects a blocked
  popup), and null the opener yourself: `const w = window.open(url, "_blank"); if (w) w.opener = null;`
- Or keep `noopener` and `preventDefault()` unconditionally, accepting that a blocked popup becomes
  a swallowed click.

The first is better — it preserves the guard's intent. ~15 min including a real-tab check.

**Verify it in one keystroke before you touch anything:** open devtools on any page and run
`window.open('about:blank','_blank','noopener') === null`. I could not confirm this live today —
launching Chrome needs an interactive approval this run didn't have — so the spec and the code path
are confirmed, the live observation is not. That console line closes the gap in five seconds.

### 2. [DESIGN] Delete the Goku half — `goku.sx` has now failed six consecutive reviews

`goku.sx` timed out from this machine again today: 12 s, `http_code 000`, zero bytes. That is
**2026-09-15, 09-27, 10-10, 10-26, 11-09 and 11-30**. Six data points. Earlier cycles framed this
as a fork and then as a recommendation; it has not been decided in five sittings, so treating it as
an open question is no longer useful. **Delete it.** If the site loads fine in your browser, say so
and this collapses to the one-line branch below — but absent that, the default should be removal.

The bug it is sheltering is real. `Auto_Scroll_shorts/content.js:284` calls
`tryClickNextOverlayButton("overlay-poll")` from a bare `setInterval` every
`GOKU.overlayClickRetryMs` = 1300 ms (`:17`, `:275-285`). Read the function at `:194-212`: its only
guards are `enabled`, `isGokuSeriesPage()` and `debounceReady()`. **Nothing checks playback
position** — not `currentTime`, not `duration`, not `ended`. It takes the first visible node
matching `.next-episode, .btn-next, button[title*="Next" i], …` whose `textContent` matches
`/next|episode/i` and clicks it. And `debounceReady()` wants 1200 ms (`:6`) against a 1300 ms poll,
so the debounce **can never fire**. On any series page with a visible "Next Episode" control this
clicks ~1.3 s after arrival and repeats — walking the whole series in seconds. The `ended` /
near-end listeners at `:225-231` are the correct mechanism and this poll actively undermines them.

- **Deleting (recommended):** drop roughly `:121-286`, the `https://goku.sx/*` match in
  `manifest.json:8`, the `GOKU` block at `:16-19`, and `gokuIframeWatcherAttached` / `gokuLastUrl`
  at `:23-24`. That leaves a clean ~140-line Shorts auto-advancer, drops a host permission you
  can't reach, and retires this item permanently. It also removes the undebounced MutationObserver
  at `:269-273`, which re-runs `querySelectorAll("video")` on every mutation batch with no
  throttle.
- **Keeping:** delete only the `:284` call, leaving `onPlaybackEnded` (`:214-218`) as the sole
  caller — it already sits there correctly as the fallback after `clickNextEpisode`. Keep the rest
  of the interval; the re-binding at `:282-283` still does work.

~45 min for the deletion, 1 min for the other branch.

### 3. [IMPROVEMENT] The speed controller forgets its setting on every YouTube navigation, and floats over pages with no video

Two halves of one idea: follow the actual video.

**It forgets.** `playback_speed_controller/content.js:344-358` applies `yts-saved-speed` exactly
once per script injection, via a 500 ms `setInterval` that `clearInterval`s itself the moment it
finds a `<video>` (and gives up after 10 s at `:356`). YouTube navigates by History API, so the
content script does not re-run — the restore fires for the first video of the session and never
again. The 1 s interval at `:328-341` is the other half: it reads `video.playbackRate` *into* the
number input (`:336`) but never writes the saved speed *back*. Net effect: set 2x on a lecture,
click the next video, and the panel dutifully updates itself to display `1.00`. It watches your
speed get reset instead of preventing it.

**It floats everywhere.** `createUI`'s only guard is `if (document.getElementById(PANEL_ID)) return;`
(`:180`), and `manifest.json:17` matches `*://*.youtube.com/*` with no path restriction — so the
glass panel is appended (`:274`) and rendered visible (`:195` defaults `isVisible` true) over the
homepage, search, subscriptions, history, **and `music.youtube.com` / `studio.youtube.com`**, which
that wildcard also covers. Compare `Auto_Scroll_shorts`, which correctly gates on
`location.pathname.startsWith("/shorts/")`.

**Fix:** in the `:328` interval, track the last `<video>` element seen; when it changes, write
`yts-saved-speed` to the new one instead of reading from it. Gate `createUI` on a `<video>`
existing. ~40 min.

Caveat worth five seconds first: YouTube sometimes reuses the same `<video>` node across watch
pages. If the speed does *not* actually reset for you in a real tab, this collapses to just the
`<video>` gate (one line) — do that and close it.

### 4. [IMPROVEMENT] Finish converging the two waitlist copies, and fix the probe that isn't cheap

`8cf9e9f` unified the scraper and `0f3f633` fixed the Chrome hide path. What's left:

- **Firefox clobbers the site's own title.** `Waitlist_Display_Firefox/content.js:29-35` writes
  `ORIGINAL_TITLE` back unconditionally whenever no number is found. Chrome guards exactly this with
  `lastTitle` (`:97`, `:126-128`) — it only restores if *it* was the one who last set the title.
  `mindvideo.ai` is a Next.js SPA that sets `document.title` on route change, so the Firefox copy
  pins the tab to whatever the title was at `document_idle` and re-asserts it every 5 s (`:60`) and
  on every mutation. Port Chrome's three lines across. **This is the user-visible half — do it
  first.**
- **The "quick check" is the expensive part.** Both copies probe with
  `document.body.innerText.toLowerCase().includes("wait:")` (Chrome `:73`, Firefox `:10`) and the
  comment above it says "Quick check before expensive DOM traversal." Backwards: `innerText` is
  layout-aware and forces a synchronous reflow of `<body>`, while the `querySelectorAll` walk it is
  guarding is pure tree traversal. So the fast path costs a full-page reflow every 1500 ms (Chrome
  `:155`) / 5000 ms (Firefox `:60`) plus once per debounced mutation batch, on a Next.js app.
  `textContent` does the same substring job with no layout. The catch is that `textContent` includes
  hidden text, so the badge's own `" Est. Wait: "` node (Chrome `:20`) would match the probe even
  while the badge is `display: none` — reintroducing the never-short-circuits bug `0f3f633` just
  fixed. Cleanest fix: append the badge to `document.documentElement` instead of `document.body`
  (`:25`), so `document.body.textContent` can never contain it. `position: fixed` is unaffected
  (containing block is the viewport) and it retires this whole class of self-reference bug. If
  living outside `<body>` bothers you, the fallback is renaming the badge's visible label so it
  can't contain the probe string.
- **Chrome ships a dead service worker.** `Waitlist_Display_Chrome/service_worker.js` is two comment
  lines saying it isn't needed, and `manifest.json:17-19` registers it anyway. MV3 does not require
  a background entry. *(Covered by task 5.)*
- **The manifests disagree on scope.** Chrome matches all of `https://www.mindvideo.ai/*`
  (`manifest.json:12`), Firefox only `/text-to-video/*` (`:11`). Both answered 200 today (197 KB
  and 363 KB). Pick one — if the queue only ever appears on `/text-to-video/`, Chrome's broader
  match is just extra injections.
- **Placeholder Gecko id.** `Waitlist_Display_Firefox/manifest.json:18` is still
  `queue-wait-tab-title@your-domain.com`. Harmless for a temporary add-on, blocks a signed build.

~30 min for all of it.

**Still unverified after four attempts: the regex itself.** `/Est\.\s*wait:\s*(\d+)\s*(?:person|people)/i`
(Chrome `:6`, Firefox `:5`) needs the period *and* the colon *and* a trailing `person|people`. The
served HTML for `/text-to-video/` is 363 KB today and contains no "wait", "queue", "people ahead" or
"person ahead" string anywhere — the queue UI is client-rendered behind auth, so this cannot be
checked from outside. **Next time you are sitting in a real queue, paste the actual node text into a
comment above `WAIT_REGEX`.** This extension's entire function rests on one string nobody has ever
confirmed against the live DOM. Thirty seconds of copy-paste is the only way it stays debuggable.

### 5. `[QUICK WIN ~15min]` [CHORE] Two manifest-level wrongnesses you can see in `chrome://extensions`

Both are one-line, both are visible the moment you reload the extensions page, neither overlaps any
task above:

- **`Auto_Scroll_shorts/manifest.json` has no `description`** — the only one of the five without
  one, so it renders as a blank line in `chrome://extensions`. The other four all have a sensible
  string; copy the house style.
- **Delete `Waitlist_Display_Chrome/service_worker.js` and the `"background"` block at
  `manifest.json:17-19`.** The file is two comments explaining it isn't needed. MV3 has not required
  a background entry since launch, and shipping an empty worker means Chrome spins one up for
  nothing.

---

## Also confirmed, not scheduled

- **`Ctrl+Shift+Y` doesn't propagate across tabs.** `Auto_Scroll_shorts/content.js:294` reads
  `enabled` from `chrome.storage.local` exactly once at startup; the keydown handler at `:302-309`
  flips the local variable and writes storage. There is no `chrome.storage.onChanged` listener
  anywhere in the repo (grepped today). So turning auto-advance off in one Shorts tab leaves every
  other already-open Shorts tab merrily advancing, and nothing surfaces which state you're in.
  ~5 lines; pairs naturally with the popup idea below.
- **The slider lies above 4x.** `playback_speed_controller/content.js:285` only writes
  `rangeInput.value` when `speed <= 4` (same at `:337`), so past 4x the thumb silently shows a stale
  position. Clamp to the max instead of skipping the write.
- **`background.js:5` accepts `notyoutube.com`.** `url.hostname.endsWith("youtube.com")` matches it,
  and the failure path at `:11-20` calls `chrome.scripting.executeScript`, so a toolbar click on
  such a page injects `content.js` there. `=== "www.youtube.com" || endsWith(".youtube.com")` fixes
  it.
- **Typing past 16x throws.** `numberInput.max = '16.0'` (`:228`) is not enforced on input — `max`
  only gates form validation — and Chrome throws `NotSupportedError` for a `playbackRate` outside
  its supported range. The throw lands at `:281`, so `:282-285` never run and the input keeps the
  bad value. Clamp in `applySpeed`.
- **Dead host check, `Auto_Scroll_shorts/content.js:31`** — the second clause
  `location.hostname !== "www.youtube.com"` is unreachable; `/youtube\.com$/i` already matches it.
  `:36`'s `(^|\.)goku\.sx$` also accepts subdomains the manifest never injects into
  (`manifest.json:8` is `https://goku.sx/*` only). Moot if you take task 2's deletion.
- **Redundant `[href]`** in the fallback selector at `Ctrl_Click_New_Tab/content.js:45` — `a[href]`
  is consumed at `:39-43`, so that token only ever catches non-anchor elements carrying an `href`.
  Reads as though it does more than it does.
- **`createUI()` can in principle build two panels** — it guards existence at
  `playback_speed_controller/content.js:180`, awaits `chrome.storage.local.get` at `:186`, and
  doesn't `appendChild` until `:274`, so two calls inside that await window both pass the guard. The
  only callers are a 1 s interval (`:329`) and the toolbar message (`:322`), so the collision window
  is the ~1 ms of one storage read. Consequences are real if it ever lands (two `document` keydown
  listeners from `:293`, so `]` steps 0.2x; and `getElementById` returns the first panel, so the
  toolbar toggle at `:312-320` can never dismiss the duplicate). A module-level
  `let creatingUI = false` around the `:186` await fixes it in ~15 min — fold it in if you're
  already in the file for task 3.
- **The speed panel can be dragged off-screen permanently** — `makeDraggable` (`:144-176`) clamps
  nothing and `closeDragElement` persists `top`/`left` to `yts-panel-pos` (`:174`). Drag it past the
  viewport edge and it's gone across every reload, with no reset in the UI; the toolbar button only
  toggles `hidden`. A clamp to `window.inner*` on restore (`:188-192`) would do it.
- **All 7 JS files pass `node --check`** (2026-11-30). Everything above is logic, config or docs.
- **`mindvideo.ai` answered 200 today** on both `/` and `/text-to-video/`; `goku.sx` did not.

## Future ideas

- **`Ctrl_Click_New_Tab` ignores middle-click** — `isCtrlLeftClick` (`:4-6`) requires `button === 0`
  and the listener is on `click` (`:65`); middle-click fires `auxclick` with `button === 1` and no
  modifier. Middle-click is the more common new-tab gesture, and the extraction pipeline at `:36-58`
  already does the work — including the right thing here, since `extractNavigationUrl` returns
  `null` for real navigable anchors the browser handles natively. One `auxclick` capture listener
  and one predicate, ~20 min. Ctrl+Shift+Click is excluded too (`!event.shiftKey` at `:5`), which is
  the "new tab and switch to it" gesture. **Do task 1 first** — there is no point extending a
  dispatch path whose cancel step never runs.
- **Popup toggle for `Auto_Scroll_shorts`** — `Ctrl+Shift+Y` (`:302-309`) is the only off switch and
  nothing surfaces the current state. `enabled` already persists in `chrome.storage.local`, so this
  is ~10 lines of HTML, and it would also give the cross-tab sync item above somewhere to show.
- **Per-site speed memory** — one global `yts-saved-speed` (`:4`), so the 2x you set for a lecture
  follows you into Shorts. Pairs with task 3.
- **SponsorBlock skip** — the old `Remove_Sponsors` placeholder idea. Nothing exists; the public
  SponsorBlock API is the research pointer if you ever want it.
- ~~Unified extension manager popup~~ — dropped. Five independent extensions that each do one thing
  don't need a shared messaging contract.
- ~~Chrome waitlist click-trap / `innerText` regression~~ — **done**, `0f3f633`.
- ~~README install path / phantom fifth extension / undocumented controls~~ — **done**, `8f538dd`.
- ~~`Ctrl_Click_New_Tab` anchor branch~~ — **done**, `2d8b09f`.
- ~~Chrome waitlist regex / debounce / leaf-skip~~ — **done**, `8cf9e9f`.
