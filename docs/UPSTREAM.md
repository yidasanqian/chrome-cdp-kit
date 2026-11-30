# Provenance and extension surface

## Where this comes from

- Upstream: <https://github.com/pasky/chrome-cdp-skill>
- Baseline release: **v1.1.0**, commit **`ffea76a2`** (2026-06-28)
- License: MIT, Copyright (c) 2026 pasky

The git history starts from that commit. It is provenance, not a merge target: the skill is
maintained here, on this repository's own version line, and nothing promises that a later upstream
release merges mechanically. The README keeps the single side-by-side comparison; `NOTICE` holds the
attribution the MIT license requires.

## Extension surface

`skills/chrome-cdp/scripts/kit/` holds the additions: auth transfer, launch, doctor, the IPC
helpers and their tests. `cdp.mjs` holds the CLI itself, including the one browser-level daemon that
every command shares. That daemon was rewritten here rather than kept upstream-shaped: one
connection per browser start *is* the consent model, so it cannot live in a side module. Page
commands, the daemon and `stop` moved with it; `kit/client.mjs` is gone with the last direct
connection.

The two hunks marked `chrome-cdp-kit` still mark where project code first attached:

1. **USAGE**: five lines listing `auth`, `launch`, `doctor`.
2. **Dispatch hook** in `main()`:

   ```js
   // chrome-cdp-kit extension hook: additions live in ./kit/cli.mjs (do not move)
   if (cmd && !cmd.startsWith('_')) {
     const { handles, run: runKit } = await import('./kit/cli.mjs');
     if (handles(cmd)) { await runKit(cmd, args, { browserSend: daemonSend }); return; }
   }
   ```

`cdp.mjs` also carries a few marked fix hunks whose comments name the issue they answer (`#19`,
`#24`, `#40`). The marks stay because the reason behind a behaviour difference is worth keeping next
to the code; status and verification commands per issue: `docs/UPSTREAM-FIXES.md`.

## Versioning

- SemVer on this repo's own line: `1.4.0` needs no upstream counterpart.
- The version in `package.json` is the single source; `cdp auth --help` reads it at runtime.

## Release

Packaging is CI-only ([`.github/workflows/release.yml`](../.github/workflows/release.yml)) — nobody runs
`gh release create` by hand:

```bash
# 1. bump package.json + .claude-plugin/marketplace.json + CHANGELOG.md in one commit
git tag v1.4.0 && git push origin v1.4.0
#    -> npm test -> tag/version agreement -> GitHub Release notes from CHANGELOG.md
```

Re-running for an existing tag refreshes the notes without touching tags:

```bash
gh workflow run release.yml -f tag=v1.3.0
```

No credentials are involved: `contents: write` on the default `GITHUB_TOKEN` is enough, because
there is no package to publish. A tag that disagrees with `package.json` fails before anything ships.

**No npm package, on purpose.** The skill is consumed from git:

| Channel | Manifest | Command |
|---|---|---|
| Claude Code plugin marketplace | `.claude-plugin/marketplace.json` (`metadata.version`) | `/plugin marketplace add yidasanqian/chrome-cdp-kit` |
| skills CLI (Codex, Cursor, OpenCode, …) | none — the `skills/<name>/SKILL.md` layout is the contract | `npx skills add yidasanqian/chrome-cdp-kit --skill chrome-cdp` |
| pi | `package.json` (`pi.skills`) | `pi install git:github.com/yidasanqian/chrome-cdp-kit@v1.4.0` |

A registry package would only add a globally installable `cdp` binary, and with it a credential to
rotate plus a version to keep in sync with the tag. Nothing in this repo or in the skill path depends
on one, so the channel is deliberately absent. Add it only if a standalone CLI gets real demand.
Bump `package.json`, `CHANGELOG.md` and the marketplace `metadata.version` in the same commit.

## Stability promise

- Page commands and their arguments stay stable: scripts and agents depend on them.
- New commands are additive, namespaced (`auth …`) or clearly new (`launch`, `doctor`).
- No new runtime dependencies; Node 22+ only.
- Behaviour changes are recorded in `CHANGELOG.md` rather than silently diverging.