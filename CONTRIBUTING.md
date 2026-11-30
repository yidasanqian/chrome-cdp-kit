# Contributing

An independent skill repo. The bar: page commands stay stable, new behaviour stays in `scripts/kit/`.

## Where changes go

| Change | Location |
|---|---|
| Page command behaviour | keep it stable; scripts and agents depend on the output |
| New kit command | `skills/chrome-cdp/scripts/kit/cli.mjs` + a module in the same directory |
| Shared helper (port discovery, CDP client, auth) | `scripts/kit/` |
| Docs | `docs/`, `README*.md`, `SKILL.md` |
| Tests | `test/` |

Anything that touches `skills/chrome-cdp/scripts/cdp.mjs` beyond the two marked extension hunks needs a reason in the PR: a small page-command surface is what keeps reviews and agent scripts cheap. New behaviour goes under `scripts/kit/`.

## Rules

- Node 22+, no runtime dependencies. Standard library first (`node:util`, `node:crypto`, global `WebSocket`).
- New behaviour gets a test. `npm run check` must pass.
- Never commit an auth payload, a profile directory, or a screenshot that contains personal data.
- A kit command that changes the browser must document its consent behaviour and clean up temporary tabs/processes.
- Keep page command output stable; scripts and agents depend on it.

## Local loop

```bash
npm run check
node skills/chrome-cdp/scripts/cdp.mjs help
node skills/chrome-cdp/scripts/cdp.mjs doctor
```

For a live smoke, use a **dedicated** profile and some harmless origin:

```bash
node skills/chrome-cdp/scripts/cdp.mjs launch --browser edge --profile "$TEMP/cdp-test" --headless --close-after-import --json
```

## Commits and releases

- One logical change per commit; the message says what changed and why.
- Update `CHANGELOG.md` under `Unreleased` or the next version.
- Bump `package.json`, tag `vX.Y.Z`, and summarise the change in the changelog entry.
- Publishing (npm/pi) is an explicit decision per release; check `npm pack --dry-run` first.