# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/), SemVer on this repo's own line.

## [Unreleased]

## [1.4.0] - 2026-11-30

### Added

- **One connection per browser start, for everything.** Page commands and `auth` now run through the
  browser daemon instead of opening their own connections, and the per-tab daemon is gone (so is
  `kit/client.mjs`). A session pays one consent dialog no matter how many tabs it touches:
  `list → snap → eval → open → snap (new tab) → auth export` is a single WebSocket upgrade in
  `test/browser-daemon.test.mjs`. `launch` / `auth sync` leave the daemon warm for the instance they
  started, so later commands on it cost no prompt either. The daemon IPC gained `page` and `cdp`
  operations; `CDP_DAEMON_IDLE_MIN` widens the idle window and `CDP_DAEMON_DEBUG=1` keeps the
  daemon's stderr visible when it dies.
- **Browser-level daemon for `list` / `open`.** The consent dialog is per connection, and `list`
  opened one, printed, and closed it — so every session paid a prompt just to find target ids.
  One daemon per browser start (id derived from the browser UUID) now serves both commands,
  reused for 20 idle minutes, until a browser restart, or until `cdp stop`.
- `<runtime>/daemon-<id>.log` plus a spawn lock: a daemon that dies while connecting (rejected
  upgrade, denied consent, listen conflict) reports the real cause instead of the generic "did you
  click Allow?"; concurrent CLIs wait for one spawner instead of each spending a prompt.
- `test/browser-daemon.test.mjs` — a fake CDP endpoint counts WebSocket upgrades to prove
  `list` → `list` → `open` keeps a single connection (24 tests).

### Changed

- **Independent release line.** Nothing here describes itself as a fork that tracks upstream any
  more. The README keeps one comparison table and one attribution sentence; the "no breaking
  changes to upstream commands" line, the upstream/flat command headings and the `upstream`
  consent wording are gone. `docs/UPSTREAM.md` shrinks to provenance plus the extension surface —
  sync procedure, conflict checklist and issue triage are deleted. `CONTRIBUTING.md`,
  `package.json` and `NOTICE` follow.
- Packaging is CI-only (`.github/workflows/release.yml`): a tag push runs the tests, checks the tag
  against `package.json`, and writes the GitHub Release notes from `CHANGELOG.md`
  (`scripts/release-notes.mjs`). No credentials: the default `GITHUB_TOKEN` is enough.
- No npm package, deliberately. The skill installs from git (`/plugin marketplace add`, `npx skills add`),
  so a registry entry would only add a global `cdp` binary plus a credential to rotate and a version to
  keep in sync. The CLI-only section documents the clone route instead.
- `workflow_dispatch` re-runs the release for an existing tag and refreshes its notes.

### Fixed

- **The page cache is per browser and self-heals.** One shared `pages.json` meant a `list` against
  one browser overwrote the target ids used for another — hit for real with the daily browser and a
  launched profile both debuggable — and after an upgrade the running daemon wrote the old path while
  the CLI read the new one. The cache is now `pages-<browser>.json`, and a command that misses it asks
  the daemon for the live list once on the same connection instead of failing.
- **Verified on real Chrome 157** (headless and headed, profile holding an imported cookie):
  `list → snap → eval → snap (second tab) → auth export` keeps exactly **one** established TCP
  connection to the debug port; `cdp stop` drops it to zero. A browser started with
  `--remote-debugging-port` accepts those connections without any dialog, which corrects the earlier
  claim that a data-holding profile always asks — the dialog belongs to the `chrome://inspect` toggle
  path. Docs updated to say so.

### Documentation

- The skill's trigger conditions now cover login-state reuse, not only live-page work: a task that
  needs the session held by the user's system default browser selects this skill too. `SKILL.md`
  gains a **When to use** section that keeps the consent rule next to both triggers, and records
  that the source browser is guessed from the newest `DevToolsActivePort` — `--port-file` /
  `--source-profile` pin it when the default browser must be the source.
- `SKILL.md` reads as a standalone skill now. The baseline-version blockquote, the "Kit additions"
  heading and every provenance note are gone: triggers, one command list, one set of rules. A
  skill file is read by an agent deciding what to do, not by someone checking a fork's history;
  attribution stays in `NOTICE`, the README and `docs/UPSTREAM.md`.
- README keeps the product story only. The per-issue fix mapping lives in `docs/UPSTREAM-FIXES.md`
  and in the GitHub Release notes, which the release workflow generates from this changelog.

## [1.3.0] - 2026-11-18


Upstream baseline unchanged: chrome-cdp-skill **v1.1.0** (`ffea76a2`). This release ports fixes for three open upstream issues.

### Added

- `cdp drag <target> <x1> <y1> <x2> <y2> [steps]` — press -> interpolated `mouseMoved` -> release, for canvas scenes (upstream [#24](https://github.com/pasky/chrome-cdp-skill/issues/24)).
- `CDP_DAEMON_TCP=1` — per-tab daemon over loopback TCP, gated by a token in the port file, for sandboxes that deny `AF_UNIX` bind with `EPERM` (upstream [#19](https://github.com/pasky/chrome-cdp-skill/issues/19)).
- `skills/chrome-cdp/scripts/kit/ipc.mjs` — daemon addressing, endpoint file format, transport switch.
- `docs/UPSTREAM-FIXES.md`, `docs/TROUBLESHOOTING.md`, `docs/TRAFFIC.md`, `docs/traffic/` (issue replies, PR bodies, launch copy).
- `test/upstream-fixes.test.mjs` — 7 tests for the three fixes (22 total).

### Fixed

- Chromium 128+ handshake rejection no longer surfaces as `WebSocket error: error`: the CLI probes `/json/version` and names `--remote-allow-origins=*` (upstream [#40](https://github.com/pasky/chrome-cdp-skill/issues/40)).
- `CDP#connect` rejects when the rejected upgrade arrives as a bare `close`; a handshake that never opens used to leave the promise unsettled, so `cdp list` hung instead of printing the cause.
- `cdp launch` / `cdp auth sync` pass `--remote-allow-origins=*`, so the browsers they start are reachable.

### Changed

- `launchArgs()` exported from `kit/launch.mjs` so launch flags are testable.
- Install and uninstall follow the ecosystem conventions instead of a bespoke flow: `.claude-plugin/marketplace.json` for `/plugin marketplace add`, and `npx skills add/remove` for other agents. Clone-and-copy instructions moved to a CLI-only subsection.
- `docs/UPSTREAM.md` patch surface lists the three `upstream #NN` hunks.

### Compatibility

- Upstream commands keep their behaviour, arguments and daemon model; the TCP transport is opt-in and the default path is unchanged.
- No new runtime dependencies; Node 22+.

## [1.2.0] - 2026-11-18


Upstream baseline: chrome-cdp-skill **v1.1.0** (`ffea76a2`, 2026-06-28).

### Added

- `cdp auth export --out FILE` — read cookies and per-`--origin` `localStorage` from the live browser over one CDP connection.
- `cdp auth import --auth FILE` — write an auth payload into an already running browser.
- `cdp auth sync --profile DIR` — export, launch an independent browser and import, keeping the payload in memory.
- `cdp launch --profile DIR [--auth FILE]` — start a detached browser on a dedicated profile with an ephemeral debugging port.
- `cdp doctor` — list detected browsers and `DevToolsActivePort` files without printing secrets.
- Kit modules under `skills/chrome-cdp/scripts/kit/`, wired through one dispatch hook.
- Tests (`node --test`) for port parsing, cookie mapping/filtering, batched import, options, dispatch and CLI help.
- CI workflow, `docs/UPSTREAM.md`, `docs/AUTH-TRANSFER.md`, `docs/ROADMAP.md`, this changelog.

### Changed

- `package.json` renamed to `chrome-cdp-kit@1.2.0`, exposes a `cdp` bin, keeps the `pi.skills` field.
- `LICENSE` adds the project copyright on top of the upstream MIT notice.
- `README.md` rewritten with a comparison against the original; Chinese mirror added.

### Compatibility

- All upstream commands (`list`, `snap`, `eval`, `shot`, `html`, `nav`, `net`, `click`, `clickxy`, `type`, `loadall`, `evalraw`, `open`, `stop`) keep their behaviour, arguments and daemon model.
- No new runtime dependencies; Node 22+.

## Baseline

- **v1.1.0** (2026-06-28): the chrome-cdp-skill release this repo started from; provenance in `docs/UPSTREAM.md`.