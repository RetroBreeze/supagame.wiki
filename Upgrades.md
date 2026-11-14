# Diagnostics and forward-only upgrades

`supagame.config.json` is version-controlled installation intent:
`formatVersion: 1`, selected `projectRef`, installed `modules` and declarative
`leaderboards`. The current bundled inventory uses **module version 0.1.4** for
core, leaderboards and optional live-leaderboards, achievements, cloud-saves and admin.
It retains known predecessor inventories 0.1.0–0.1.3 for supported upgrade paths.
These are schema/module versions, independent of the proposed **npm version 0.1.0**.
Do not rewrite an existing manifest version to match the npm package version.

## Inspect before changing anything

```sh
npx --no-install supagame doctor
npx --no-install supagame doctor --local
# Optional read-only hosted inspection; exact selected reference required:
npx --no-install supagame doctor --remote --project-ref YOUR_REAL_PROJECT_REF
```

Plain doctor works without hosted credentials. It checks local configuration,
manifest/module compatibility, expected migration bytes, leaderboard definitions,
function files and configuration, and the local anonymous-auth setting. `--local`
adds migration-ledger/catalog checks against the running local stack. Remote mode
requires an explicit ref matching the manifest and link metadata; it never infers
a target. Local and remote modes cannot be combined.

Statuses are **healthy**, **warning**, **error**, **action required** and **cannot verify**. Missing
remote credentials, unsupported CLI responses, unavailable inspection or evidence
of drift are reported, not treated as success. Doctor never changes local files,
Auth settings, functions, migrations or database records. A schema version inferred
from the migration ledger is not a checksum of deployed SQL bodies. Remote Auth
and function verification can remain unavailable; read each diagnostic's scope.

## Stage known upgrades

```sh
npx --no-install supagame upgrade --dry-run
npx --no-install supagame upgrade
```

For an intact installation already at module version 0.1.4 these report
**up to date; no upgrade available**. Older supported inventories can stage
forward upgrades to 0.1.4; repeat runs then produce no changes. Upgrade is local
staging, never deployment. Paths must exist in the version inventory and use known
additive migrations/versioned assets. Unsupported/newer installed versions,
incompatible core/leaderboards pairs, missing historical migrations and modified
assets cause actionable errors. Fixture tests cover future-version behavior.

Safeguards include byte checks on historical migrations, migration-version
collision checks, path/symlink validation, no overwrite of user changes, staging
rollback on write failure and writing the manifest last. Existing applied SQL is
never rewritten; no reset, downgrade or automatic deletion is available.

For a future compatible release:

1. Commit/back up the installation and review that release's compatibility notes.
2. Install the explicitly chosen CLI version; run doctor and upgrade dry-run.
3. Resolve conflicts by understanding local edits, not forcing an overwrite.
4. Stage, inspect and commit additive changes; test on a local/staging project.
5. Deploy separately with an explicit matching target and fresh confirmation.

Rollback of schema/data is not automatic. Use forward fixes or an independently
planned recovery from backups. Changing an existing board's definition is rejected
by `leaderboard create`; semantic changes need a separately reviewed additive
migration. Do not edit its old migration or manifest alone to disguise drift.

## Module templates 0.1.4: optional Admin

Upgrade stages immutable forward migrations and preserves the 0.1.3 asset
snapshot. `supagame add admin` installs the optional operator module. Read
[Admin](https://github.com/RetroBreeze/supagame/wiki/Admin) before deployment: reset uses retained generations; cursors
become generation-specific; disabled Admin boards remain readable. Existing
installations without Admin retain their previous gameplay behavior.
