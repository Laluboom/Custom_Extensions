# Custom_Extensions — 2026-11-30

Read all seven JS files end to end this time, plus all five manifests, the README and the previous
review's notes. `node --check` passes on all seven. `mindvideo.ai` answered 200 on both `/` and
`/text-to-video/`. `goku.sx` timed out at 12 seconds with zero bytes.

**Last cycle's #1 is genuinely done.** `0f3f633` fixed the Chrome waitlist click-trap — I verified
both halves in the file: `pointer-events: none` is on the base rule at
`Waitlist_Display_Chrome/content.js:42`, and the `display = "none"` timeout is live at `:134-136`.
The `WAIT_REGEX` comment half of that task wasn't done, and still can't be from here.

## The thing that displaces everything else

`Ctrl_Click_New_Tab` has never worked for the one case it exists for, and five reviews walked past
it. The whole extension is 82 lines; the bug is in three of them.

`openInNewTab` at `content.js:60-63` returns `Boolean(window.open(url, "_blank", "noopener,noreferrer"))`.
**`window.open` returns `null` whenever the feature string contains `noopener`** — that's specified
behaviour, not a quirk ("if noopener is true, then return null" in the WHATWG `window.open` steps),
and every major engine has done it since the feature shipped. So `opened` at `:73` is `false` on the
*success* path too, the guard at `:74` returns, and `preventDefault()` / `stopImmediatePropagation()`
/ `stopPropagation()` at `:76-78` never execute.

Those three lines were the point. The listener is capture-phase on `document` (`:65-80`), so it runs
before the element's own handler — with the cancel dead, Ctrl+clicking an SPA button fires the
extension's `window.open` *and* the site's own `onclick="location.href=..."`. New tab opens, current
tab navigates away. And because `extractNavigationUrl` deliberately returns `null` for real anchors
(`:39-43`), this hits exactly the button/SPA case the extension was written for — which is why it
has always read as "sort of works" rather than "broken."

Honest caveat: I could not confirm this in a live browser. I wrote a `window.open` probe page and
tried to run it under headless Windows Chrome, but the Chrome invocation needed an interactive
permission approval that this cron run couldn't give. So the code path and the spec are confirmed;
the live observation isn't. The todo says so and includes the one-line devtools check
(`window.open('about:blank','_blank','noopener') === null`) that closes it in five seconds. The fix
is ~15 minutes either way.

## What's proposed

1. **[BUG]** the `Ctrl_Click_New_Tab` cancel path above — the only thing between this repo and done.
2. **[DESIGN] Delete the Goku half.** Sixth consecutive unreachable review (09-15, 09-27, 10-10,
   10-26, 11-09, 11-30). Previous cycles framed this as a fork, then as a recommendation; it hasn't
   been decided in five sittings, so I've stopped treating it as an open question. It also shelters
   a genuine foot-gun: `Auto_Scroll_shorts/content.js:284` polls `tryClickNextOverlayButton` every
   1300 ms with no playback-position check at all, against a 1200 ms debounce that therefore can
   never fire. On a reachable series page it would walk the whole thing in seconds.
3. **[IMPROVEMENT] Make the speed controller follow the video.** It restores `yts-saved-speed` once
   per injection (`:344-358`) and YouTube navigates by History API, so the panel watches your 2x get
   reset and updates itself to display `1.00`. New detail this pass: the `*://*.youtube.com/*`
   wildcard at `manifest.json:17` also covers `music.` and `studio.youtube.com`, so the glass panel
   floats over YouTube Studio.
4. **[IMPROVEMENT] Finish the waitlist convergence.** The Firefox copy still clobbers the SPA's own
   title (`:29-35` restores unconditionally where Chrome guards with `lastTitle`). Also new: the
   "quick check before expensive DOM traversal" comment on both copies is backwards — `innerText`
   is layout-aware and forces a reflow, while the `querySelectorAll` walk it guards doesn't. Fixing
   it means moving the badge off `document.body` so `textContent` can't see the badge's own
   "Est. Wait:" text and reintroduce the bug `0f3f633` just closed.
5. **[QUICK WIN ~15min]** `Auto_Scroll_shorts/manifest.json` is the only one of five with no
   `description` (blank line in `chrome://extensions`), and `Waitlist_Display_Chrome` ships a
   two-comment-line service worker that `manifest.json:17-19` registers for nothing.

## Read

The no-toolchain choice keeps paying off — six review cycles, zero dependency rot, all seven files
still parse, no maintenance tax. But I'd retract the implicit verdict of the last five reviews that
this is "five extensions that each work." Four work. The fifth opens your tab and then throws away
the page you were on. Fix task 1 and this is a finished personal toolkit; the rest is polish and one
long-overdue deletion.

Also worth noting, not scheduled: nothing in the repo listens for `chrome.storage.onChanged`
(grepped), so `Ctrl+Shift+Y` only disables auto-advance in the tab you pressed it in — every other
open Shorts tab keeps going. That one surprised me.
