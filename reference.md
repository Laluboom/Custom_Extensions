# Custom_Extensions — reference

Five unpacked browser extensions, hand-written, no build step. Plain content scripts loaded via
developer mode. Last reviewed 2026-11-30.

## What's here

| Folder | Does | Injects on |
|---|---|---|
| `playback_speed_controller/` | Draggable glass panel: number input (0.1–16x), slider (0.25–4x), preset pills, `[` / `]` hotkeys. Toolbar button toggles it. | `*://*.youtube.com/*` |
| `Auto_Scroll_shorts/` | Auto-advances YouTube Shorts at 99% progress, skips sponsored shorts. Also a Goku series auto-next half. `Ctrl+Shift+Y` toggles. | `www.youtube.com`, `goku.sx` |
| `Ctrl_Click_New_Tab/` | Makes `Ctrl` + left click open SPA/button "links" in a new tab. | `<all_urls>` |
| `Waitlist_Display_Chrome/` | Puts `⏳ N` in the tab title + a corner badge for the `mindvideo.ai` queue. MV3. | `www.mindvideo.ai/*` |
| `Waitlist_Display_Firefox/` | Same, title only, no badge. MV3 + `browser_specific_settings`. | `www.mindvideo.ai/text-to-video/*` |

~1,400 lines total, of which ~1,000 is JS. No `package.json`, no bundler, no dependencies, no tests.
That is deliberate and it is why this repo has not rotted.

## Install

**Chrome/Edge:** `chrome://extensions` → Developer mode → Load unpacked → pick one folder.
**Firefox:** `about:debugging#/runtime/this-firefox` → Load Temporary Add-on → pick
`Waitlist_Display_Firefox/manifest.json`.

Each folder is independent; load only what you want. Nothing is signed, so Firefox forgets its
add-on on restart.

## Current state

Working, with one real hole.

- **`Ctrl_Click_New_Tab` is half-broken.** `content.js:62` returns `Boolean(window.open(..., "noopener,..."))`,
  and `window.open` returns `null` whenever `noopener` is in the feature string — so the guard at
  `:74` always bails and `preventDefault()` at `:76` never runs. Ctrl+clicking an SPA button opens
  the new tab *and* lets the current tab navigate. See `todo.md` task 1.
- **`goku.sx` has been unreachable from this machine for six consecutive reviews** (2026-09-15
  through 2026-11-30: 12 s timeout, `http_code 000`). The Goku half of `Auto_Scroll_shorts` is
  dead weight and harbours a runaway `setInterval` at `content.js:284` that clicks "Next Episode"
  every 1.3 s with no playback-position check. Recommendation is deletion.
- **`mindvideo.ai` is live** (200 on `/` and `/text-to-video/`). The waitlist extensions still work,
  but `WAIT_REGEX` has never been confirmed against the live DOM — the queue UI is client-rendered
  behind auth, so it can't be checked from outside. Four attempts, four failures.
- **The speed controller doesn't survive YouTube navigation** and floats over pages with no video
  (including `music.` and `studio.youtube.com`).
- The two waitlist copies have converged but not fully; Firefox still clobbers the SPA's own title.

All 7 JS files pass `node --check`. Verification here is `node --check` plus `curl` against the
target hosts — there is no test suite and nothing to build.

## Conventions

- Every content script is an IIFE with `"use strict"`.
- DOM built with `createElement`/`textContent`, never `innerHTML`.
- State in `chrome.storage.local`. Keys: `yts-saved-speed`, `yts-panel-pos`, `yts-is-visible`,
  `enabled`. Nothing listens for `chrome.storage.onChanged`, so settings don't sync across tabs.
- Manifest V3 everywhere. Only `playback_speed_controller` genuinely needs a service worker.
- Folder names are `Snake_Case`; `Waitlist_Display_*` names must stay in sync as a pair.

## Files

`todo.md` — ranked work, best first. `cron_brief_latest.md` — latest review narrative.
`last_run.json` — machine-readable review record. `README.md` — user-facing install guide.
