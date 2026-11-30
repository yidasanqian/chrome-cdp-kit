# chrome-cdp-kit

[English](README.md) · [简体中文](README.zh-CN.md)

[![CI](https://github.com/yidasanqian/chrome-cdp-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/yidasanqian/chrome-cdp-kit/actions/workflows/ci.yml)
[![Node 22+](https://img.shields.io/badge/node-%E2%89%A522-3c873a)](https://nodejs.org)
[![MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A Chrome DevTools Protocol toolkit for agents and humans:

- drive the **live browser you already use** — open tabs, logged-in sessions, current page state;
- hand that **login state to a new, independent browser profile** — without closing the first browser, without copying its profile directory.

On the agent side it triggers in two cases: a page you already have open needs inspecting or driving, or the task needs the login state held by your **system default browser** so you do not sign in again. Both ask for consent once — see [SKILL.md](skills/chrome-cdp/SKILL.md#when-to-use).

Started as a fork of [chrome-cdp-skill](https://github.com/pasky/chrome-cdp-skill) v1.1.0 and now maintained on this repo's own release line; attribution in [NOTICE](NOTICE).

## Compared with the original

| | [chrome-cdp-skill](https://github.com/pasky/chrome-cdp-skill) | chrome-cdp-kit (this repo) |
|---|---|---|
| Drive the live browser / open tabs | yes | yes — same commands and arguments |
| Daemon model, 20 min idle | one per tab | one per browser start, shared by every command (`CDP_DAEMON_IDLE_MIN`) |
| Login-state transfer (cookies + `localStorage`) | — | `cdp auth export / import / sync` |
| Launch an independent profile | — | `cdp launch --profile DIR` |
| Diagnostics | — | `cdp doctor` |
| Automated tests | none | 24 (`node --test`) |
| CI | none | GitHub Actions, Ubuntu + Windows |
| Docs | README + SKILL | + auth-transfer design, roadmap, changelog |
| Runtime dependencies | none, Node 22+ | same |
| Consent model | one prompt per tab + one per browser start (daemons) | one prompt per browser start, reused by every command and tab until idle |
| License | MIT | MIT, attribution in NOTICE |

## What this repo adds

| Addition | Why it matters |
|---|---|
| `cdp auth export/import/sync` | Move cookies and `localStorage` from the live browser into another profile. The source browser decrypts its own cookies, so App-Bound Encryption is irrelevant. |
| `cdp launch --profile DIR` | Start a detached, independent browser on a dedicated profile with its own debugging port. |
| `cdp doctor` | Show detected browsers and `DevToolsActivePort` files, without printing secrets. |
| Tests and CI | Pin the behaviour with `node --test` and GitHub Actions. |
| Maintenance docs | Extension surface, release process and roadmap. |

## Install

**Claude Code — plugin marketplace** (the standard route for agent skills):

```bash
/plugin marketplace add yidasanqian/chrome-cdp-kit
/plugin install chrome-cdp@chrome-cdp-kit
```

**Any agent supported by the skills CLI** (Codex, Cursor, OpenCode, Copilot, …):

```bash
npx skills add yidasanqian/chrome-cdp-kit --skill chrome-cdp
```

Add `-g` to install for every project instead of the current one, and `-a <agent>` to pick the agent.

**pi:**

```bash
pi install git:github.com/yidasanqian/chrome-cdp-kit@v1.3.0
```

Both main routes install `skills/chrome-cdp/` as it is in the repo: no build step, no `npm install`, no global state. If the original `chrome-cdp` skill is installed, remove it first — both use the skill name `chrome-cdp`.

### Uninstall

```bash
/plugin uninstall chrome-cdp@chrome-cdp-kit
/plugin marketplace remove chrome-cdp-kit

npx skills remove chrome-cdp
```

Nothing else is left behind: no autostart, no global config, no PATH entry. The browser daemon exits after 20 idle minutes, or right away with `cdp stop`. Installed through pi? Remove it with pi's own package command.

### CLI only

The repo ships the `cdp` binary; installing the skill already gives you the same file at
`skills/chrome-cdp/scripts/cdp.mjs`. Want it on your PATH? There is no build step:

```bash
git clone https://github.com/yidasanqian/chrome-cdp-kit
cd chrome-cdp-kit
npm link            # optional: puts `cdp` on PATH
cdp doctor
```

There is no npm package, by design — the rationale is in [docs/UPSTREAM.md](docs/UPSTREAM.md#release).


## Enable debugging once

Chrome: `chrome://inspect/#remote-debugging` → turn the switch on.
Edge: `edge://inspect` → the remote-debugging switch (where the version provides it).

If the browser writes `DevToolsActivePort` somewhere non-standard, set `CDP_PORT_FILE` to its full path.

**Chromium 128+** enforces a WebSocket Origin allowlist that this toggle does not populate. A browser you start yourself needs `--remote-allow-origins=*` (or one specific origin) on its command line; browsers started by `cdp launch` / `cdp auth sync` already get the flag. The CLI now names this cause instead of printing a bare handshake error — see [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

**Sandboxed environments** that deny `AF_UNIX` `bind()` (containers, cloud IDEs) fail with `listen EPERM`: set `CDP_DAEMON_TCP=1` and the daemon uses a loopback port instead.


## Page commands

```bash
cdp list                              # open tabs + unique target prefixes
cdp snap   <target>                   # accessibility tree
cdp eval   <target> "expression"
cdp shot   <target> [file]            # viewport screenshot + DPR/coordinate hint
cdp html   <target> [selector]
cdp nav    <target> https://...
cdp net    <target>
cdp click  <target> "selector"
cdp clickxy <target> <x> <y>
cdp drag   <target> <x1> <y1> <x2> <y2> [steps]   # press → move → release (canvas)
cdp type   <target> "text"
cdp loadall <target> "selector" [ms]
cdp evalraw <target> <method> [json]
cdp open   [url]                      # new tab; reuses the one browser connection
cdp stop   [target]
```

## Login-state commands

```bash
# what is visible; no secrets printed
cdp doctor

# read the live browser (one CDP connection, one Allow prompt)
cdp auth export --out auth.json --origin https://github.com --origin https://app.example.com

# write it into a running browser
cdp auth import --auth auth.json --port-file "$TEMP/target-profile/DevToolsActivePort"

# or all three in one run, keeping the payload in memory
cdp auth sync --browser edge --profile "$TEMP/cdp-profile" \
  --origin https://github.com --url https://github.com

# start an independent browser and optionally import
cdp launch --browser edge --profile "$TEMP/cdp-profile" --auth auth.json --url https://github.com
```

After `launch` / `sync`, `CDP_PORT_FILE=<profile>/DevToolsActivePort` points any CDP client at the new instance. The launched browser is detached and keeps running after the CLI exits.

| Option | Applies to | Meaning |
|---|---|---|
| `--out FILE` | `auth export` | required; plaintext credentials, mode `0600` on POSIX |
| `--auth FILE` | `auth import`, `launch` | payload to write |
| `--origin URL` | `auth export/sync`, `launch`, `import` | also carry `localStorage` for this origin (repeatable) |
| `--domain DOMAIN` | `auth export/sync` | only cookies for this domain (repeatable, suffix match) |
| `--port-file FILE` | export/import | use this `DevToolsActivePort` instead of discovery |
| `--source-profile DIR` | export/sync | use `DIR/DevToolsActivePort` as the source |
| `--profile DIR` | launch/sync/import | target profile (dedicated only; never the daily profile) |
| `--browser NAME` | launch/sync | `chrome`, `edge`, `chromium`, `brave`, `vivaldi`, or a path |
| `--url URL` | launch/sync | page to open, default `about:blank` |
| `--headless` | launch/sync | run headless |
| `--close-after-import` | launch/sync | close the new browser when done |
| `--json` | new commands | machine-readable summary |
| `--timeout MS` | new commands | connect/navigation timeout, default 15000 |

Source discovery picks the **newest** existing default-profile `DevToolsActivePort`. When several browsers are running, pass `--port-file` explicitly.

## Consent, daemons, and what cannot be avoided

Chrome/Edge ask **"Allow remote debugging?"** when a new CDP connection attaches to an already-running profile whose debugging was switched on in `chrome://inspect`. That is a security boundary, not a bug:

- a fresh profile has no data and no logins, and a browser started with `--remote-debugging-port` — what `launch` / `auth sync` produce — accepts the connection without asking even after data is written into it (verified on Chrome 157);
- the dialog belongs to the **`chrome://inspect` toggle path**: an already-running browser where debugging was switched on after the fact. That is the daily browser, and it asks once per connection;
- **one browser-level daemon per browser start** holds the only connection: `list`, `open`, every page command and `auth` share it, so a session pays that one prompt no matter how many tabs it touches;
- that daemon exits after 20 idle minutes — `CDP_DAEMON_IDLE_MIN` widens it for a long session — or immediately with `cdp stop`.

No tool can give you "independent instance + live logins + zero consent" at once. This project documents the trade-off instead of hiding it.

## Security

`auth.json` is plaintext authentication material. Prefer `auth sync` (memory only); delete exported files; never commit or paste them; use a throwaway `--profile` and remove it afterwards. See [SECURITY.md](SECURITY.md).

## Maintenance

- Provenance and the extension surface: [docs/UPSTREAM.md](docs/UPSTREAM.md)
- Auth-transfer design and protocol calls: [docs/AUTH-TRANSFER.md](docs/AUTH-TRANSFER.md)
- Troubleshooting: [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)
- Promotion playbook and post drafts: [docs/TRAFFIC.md](docs/TRAFFIC.md)
- Release: a tag push makes CI write the GitHub Release notes — [docs/UPSTREAM.md](docs/UPSTREAM.md)
- Planned work: [docs/ROADMAP.md](docs/ROADMAP.md)
- Changes: [CHANGELOG.md](CHANGELOG.md)

```bash
npm test        # 24 tests, no dependencies
npm run check   # syntax + tests
```

## License and attribution

MIT. Derived from chrome-cdp-skill, Copyright (c) 2026 pasky; this project Copyright (c) 2026 yidasanqian. See [LICENSE](LICENSE) and [NOTICE](NOTICE).