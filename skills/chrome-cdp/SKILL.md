---
name: chrome-cdp
description: Interact with the local Chrome/Edge session over CDP — list tabs, screenshot, snapshot, drive canvas drags, and transfer cookies plus localStorage into an independent browser profile. Trigger when asked to inspect, debug, or interact with a page open in the live browser, or when a task needs the login state of the system default browser reused in a separate profile; reading a logged-in session needs explicit user approval first.
---

# Chrome CDP

Lightweight Chrome DevTools Protocol CLI. Connects directly via WebSocket — no Puppeteer, works with 100+ tabs, instant connection.

## When to use

Two triggers, one consent rule:

1. **Live page work.** The user asks what is on a page they already have open, or asks you to click, type, navigate, screenshot, or debug it.
2. **Login-state reuse.** The task needs the session the user already holds in their system default browser — an authenticated page to keep driving, or a separate profile to run in — so the state moves instead of the user logging in again.

Both start by asking once. Enabling remote debugging is the user's action, not something the CLI can do, and the "Allow remote debugging?" dialog is answered by them too. Then either `list` finds the tabs, or the login-state commands below move cookies plus `localStorage`.

## Prerequisites

- Chrome (or Chromium, Brave, Edge, Vivaldi) with remote debugging enabled: open `chrome://inspect/#remote-debugging` and toggle the switch
- Node.js 22+ (uses built-in WebSocket)
- If your browser's `DevToolsActivePort` is in a non-standard location, set `CDP_PORT_FILE` to its full path

## Commands

All commands use `scripts/cdp.mjs`. The `<target>` is a **unique** targetId prefix from `list`; copy the full prefix shown in the `list` output (for example `6BE827FA`). The CLI rejects ambiguous prefixes.

### List open pages

```bash
scripts/cdp.mjs list
```

### Take a screenshot

```bash
scripts/cdp.mjs shot <target> [file]    # default: screenshot-<target>.png in runtime dir
```

Captures the **viewport only**. Scroll first with `eval` if you need content below the fold. Output includes the page's DPR and coordinate conversion hint (see **Coordinates** below).

### Accessibility tree snapshot

```bash
scripts/cdp.mjs snap <target>
```

### Evaluate JavaScript

```bash
scripts/cdp.mjs eval <target> <expr>
```

> **Watch out:** avoid index-based selection (`querySelectorAll(...)[i]`) across multiple `eval` calls when the DOM can change between them (e.g. after clicking Ignore, card indices shift). Collect all data in one `eval` or use stable selectors.

### Page commands

```bash
scripts/cdp.mjs html    <target> [selector]   # full page or element HTML
scripts/cdp.mjs nav     <target> <url>         # navigate and wait for load
scripts/cdp.mjs net     <target>               # resource timing entries
scripts/cdp.mjs click   <target> <selector>    # click element by CSS selector
scripts/cdp.mjs clickxy <target> <x> <y>       # click at CSS pixel coords
scripts/cdp.mjs drag    <target> <x1> <y1> <x2> <y2> [steps]  # press -> move -> release (canvas drag)
scripts/cdp.mjs type    <target> <text>         # Input.insertText at current focus; works in cross-origin iframes unlike eval
scripts/cdp.mjs loadall <target> <selector> [ms]  # click "load more" until gone (default 1500ms between clicks)
scripts/cdp.mjs evalraw <target> <method> [json]  # raw CDP command passthrough
scripts/cdp.mjs open    [url]                  # open new tab (reuses the one browser connection)
scripts/cdp.mjs stop    [target]               # stop the browser daemon
```

### Login state

Move cookies and `localStorage` from the browser you are using into another profile. These commands run on the same single browser connection as every other command, so they add no consent dialog of their own.

```bash
# what is visible; no secrets printed
scripts/cdp.mjs doctor

# read the live browser on the existing connection (no new Allow prompt)
scripts/cdp.mjs auth export --out auth.json --origin https://github.com

# write into an already running browser
scripts/cdp.mjs auth import --auth auth.json --port-file "$TEMP/target-profile/DevToolsActivePort"

# export -> launch a dedicated profile -> import, keeping the payload in memory
scripts/cdp.mjs auth sync --browser edge --profile "$TEMP/cdp-profile" --origin https://github.com

# start an independent browser, optionally importing a payload
scripts/cdp.mjs launch --profile "$TEMP/cdp-profile" --auth auth.json --url https://github.com
```

`launch` starts a separate browser that keeps running after the CLI exits. Notes:

- `--profile` must be a **dedicated** directory; never the user's daily profile.
- The source browser is auto-detected as the newest default-profile `DevToolsActivePort`. When the system default browser must be the source and another debuggable browser is also running, pass `--port-file` or `--source-profile` instead of relying on the guess.
- `auth.json` is plaintext credentials. Prefer `auth sync`; delete exports; never commit or paste them.
- The browser may ask "Allow remote debugging?" (source and, for a profile with data, the target). Ask the user to approve once; do not loop.
- After launch/sync, point other clients at the new instance with `CDP_PORT_FILE="$TEMP/cdp-profile/DevToolsActivePort"`.
- Device-bound sessions and 2FA may still require re-verification; report that instead of retrying.
- Only `localStorage` for origins passed with `--origin` moves; `sessionStorage`/IndexedDB do not.

## Coordinates

`shot` saves an image at native resolution: image pixels = CSS pixels × DPR. CDP Input events (`clickxy` etc.) take **CSS pixels**.

```
CSS px = screenshot image px / DPR
```

`shot` prints the DPR for the current page. Typical Retina (DPR=2): divide screenshot coords by 2.

## Tips

- Prefer `snap --compact` over `html` for page structure.
- Use `type` (not eval) to enter text in cross-origin iframes — `click`/`clickxy` to focus first, then `type`.
- One Chrome approval covers the whole session: a single browser-level daemon holds the only CDP connection, and `list`, `open`, page commands and `auth` all share it, including tabs opened later. It exits after 20 idle minutes; set `CDP_DAEMON_IDLE_MIN` to widen that for a long session, and `cdp stop` to drop it now.
- The Chrome modal belongs to the `chrome://inspect` toggle path: a browser started with a debugging flag — what `launch` / `auth sync` produce — accepts connections without asking, even when its profile holds data (verified on Chrome 157). The dialog appears for an already-running browser where debugging was switched on after the fact.

## Troubleshooting

- `WebSocket error: error` / `WebSocket rejected ...`: Chromium 128+ origin allowlist. Relaunch the browser with `--remote-allow-origins=*`; `launch` / `auth sync` already pass it.
- `listen EPERM ... cdp-*.sock`: the sandbox denies Unix socket `bind()`. Set `CDP_DAEMON_TCP=1`; the daemon then uses a loopback port published with a token in `<runtime>/cdp-<id>.port`.
- Canvas drag does nothing: use `drag`, not `clickxy` — a click sends no intermediate `mouseMoved` events with `buttons: 1`.
- An Allow prompt on every command: one daemon per browser start now serves every command, so a repeated prompt means new connections are being made. Check for `cdp stop` between commands, a browser restart (new daemon id), a second port file, or `CDP_DAEMON_IDLE_MIN` expiry. `CDP_DAEMON_DEBUG=1` keeps the daemon's stderr visible when it dies.