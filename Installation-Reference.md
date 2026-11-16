# Configuration

[Quickstart](Quickstart) covers a fresh installation. This page covers existing
projects, browser origins and deployment behavior.

## Project files

`supagame.config.json` records the project reference, installed modules, board
definitions and allowed browser origins. Commit it with the generated migrations,
function assets and Supabase configuration. Keep credentials and environment files
out of Git. Applied migrations must not be edited; upgrades add new migrations.

Initialization preserves unrelated project files. Existing identical definitions
are reused; conflicting files require review. Commands operate on the current
directory or an explicit `--workdir`, without searching parent directories.

## Browser origins

Native games can skip origins. Browser games must allow each exact scheme, host
and port they use. `http://localhost:5173` and `http://127.0.0.1:5173` are different.
Paths and wildcards are not accepted.

```sh
npx supagame config origins add http://localhost:5173 https://game.example
npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run
# After approval:
npx supagame deploy --project-ref YOUR_PROJECT_REF
```

The command merges local origins; deployment applies them to the hosted function.
Local development also uses an ignored `supabase/functions/.env` file. Restart the
local Edge runtime after changing it.

If the hosted origin setting cannot be reconciled with local records, list **all**
origins that should remain allowed and explicitly preview the replacement:

```sh
npx supagame deploy --project-ref YOUR_PROJECT_REF --replace-origins --dry-run
npx supagame deploy --project-ref YOUR_PROJECT_REF --replace-origins
```

`--replace-origins` permits replacement of the origin list, including removal of
unlisted origins. The usual deployment confirmation still applies.

## Hosted deployment

Deployment verifies the project reference, previews all pending migrations and
function/configuration changes, and requires confirmation. It enables anonymous
Auth if needed and installs the configured origins. Other Auth settings and
unrelated functions are preserved. Hosted function deployment uses API bundling;
Docker is unnecessary and `static_files` assets are unsupported.

Your Supabase login needs permission to inspect and change the selected project's
database, functions, Auth settings and function secrets. Provider setup, project
creation, billing and service quotas remain under your control.

Deployment spans multiple services and cannot roll back every step atomically.
After an interruption, run `npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run`
and inspect the actual state before
retrying. Preserve `supabase/.temp/supagame-deploy.json` and origin receipts, and
resolve uncertain database outcomes;
do not remove a journal or lock to bypass the checks.

## Local configuration

Fresh initialization enables anonymous Auth and Realtime locally. Existing TOML
settings are preserved; review explicit disablement or custom Auth issuers.
Keep `[functions.supagame] verify_jwt = false`: the function verifies credentials
per route so public reads and authenticated writes can share the same API.

See [Local development](Local-Development), [Upgrades](Upgrades) and
[Troubleshooting](Troubleshooting).
