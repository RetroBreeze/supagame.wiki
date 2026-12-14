# CLI reference

Install `@retrobreeze/supagame-cli` and a supported Supabase CLI through npm;
see [Quickstart](Quickstart). Run commands from your game project, or supply
`--workdir <directory>`. Use `npx supagame <command> --help` for all options.

## Commands

| Command | Purpose |
| --- | --- |
| `init` | Choose a project and features; prepare local configuration |
| `leaderboard create <id>` | Define a single points or time leaderboard |
| `leaderboard multiboard create <id>` | Define a [Multi Board](Multi-Boards) interactively or with `--config <json>` |
| `leaderboard list` | List locally configured boards of both types |
| `achievement create <id>` | Define an unlock from a single-board score or Multi Board field condition |
| `add <module>` | Add leaderboards, live-leaderboards, achievements, cloud-saves or admin |
| `deploy --project-ref <ref>` | Preview and apply changes to the selected Supabase project |
| `connection` | Display public connection details |
| `config origins add <origins...>` | Add browser origins |
| `doctor` | Check installation health |
| `upgrade` | Stage available module upgrades |
| `auth configure` / `auth doctor` | Configure or inspect account providers; see [Accounts](Accounts) |
| `saves configure` / `saves cleanup` | Configure quotas or clean expired uploads; see [Cloud Saves](Cloud-Saves) |
| `admin` | Inspect and manage boards, scores and players; see [Admin](Admin) |

`init`, `leaderboard create` and `achievement create` guide missing settings in
an interactive terminal. Fully specified commands run without questions.
Without prompts, `init` needs an explicit project reference (or an existing matching
local selection); include `--module` to stage features. An explicit ref/existing
manifest bypasses the fresh-init wizard unless `--interactive` is requested.
`add`, `saves configure`, `upgrade` and `config origins add` have no setup wizard.
Setup and definition commands write local files; run `deploy` to apply them.
Use `--dry-run` on commands that support it to preview changes.

## Leaderboard definitions

```sh
npx supagame leaderboard create arcade --type points --order desc --keep-best --min 0
npx supagame leaderboard create fastest --type time --order asc --keep-best --min 0
```

`asc` keeps the smallest score; `desc` keeps the largest. Scores and optional
`--min`/`--max` bounds are safe integers. Your game chooses the units for time.
Guided creation accepts `none` for unbounded scores. An existing identical
definition is reused; use a new ID to change a board's rules.

For multi-value records, use `npx supagame leaderboard multiboard create <id>`.
The [Multi Boards guide](Multi-Boards#create-a-multi-board) has a copyable JSON definition.

## Deployment

```sh
npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run
npx supagame deploy --project-ref YOUR_PROJECT_REF
```

Review all pending migrations, including any unrelated project migrations.
Type `deploy YOUR_PROJECT_REF` to confirm. The reference must match local
configuration. Hosted deployment uses API bundling and needs no Docker.
See [Configuration](Installation-Reference) for browser origins and interrupted deployments.

## Connection details

```sh
npx supagame connection
npx supagame connection --output supagame.connection.json
```

The export contains `schemaVersion`, `projectRef`, `supabaseUrl`, `publishableKey`
and `apiBaseUrl`. It requires Supabase login and permission to read project keys.
Use `--key-id <id>` when multiple publishable keys exist. Use `--replace` to
update a recognized export for the same project. It is a connection snapshot;
`supagame.config.json` remains the deployment configuration.

`--url <https-url>` supports verified active custom domains. Arbitrary proxies,
vanity domains and unverified hosts are not accepted by this command.

## Automation

```sh
npx supagame init --project-ref YOUR_PROJECT_REF --module leaderboards --no-interactive
npx supagame leaderboard create arcade --type points --order desc --keep-best --min 0 --no-interactive
npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run --json
# Only after explicit approval of this destination and preview:
npx supagame deploy --project-ref YOUR_PROJECT_REF --allow-remote --json
```

The last command explicitly authorizes hosted writes. Use it only for a reviewed
CI deployment. `--dry-run` and `--allow-remote` cannot be combined.

CI, redirected input/output, `--json` and `--no-interactive` disable prompts.
Missing required values fail with an error. `--interactive` reopens optional
setup prompts in a terminal. `--verbose` adds diagnostic detail; `NO_COLOR`
disables colors. Presentation flags never authorize a deployment.

## JSON contract and exit codes


Non-Admin commands emit exactly one JSON object to stdout with `--json`, including
errors. No heading, progress line, color or prompt is mixed into the document:

```json
{"schemaVersion":1,"command":"init","ok":true,"result":null,"events":[]}
```

The fields are stable: `schemaVersion: 1`, space-separated `command`, boolean `ok`,
`result` (command data or null), and ordered `events`. Failures additionally have
`error: {category, code, message}`. Categories are `validation`, `authentication`,
`configuration`, `deployment` and `cancelled`. Messages are human guidance; scripts
should use the category/code and structured fields, not parse prose.

Event forms are `{kind: "info"|"success"|"warning"|"error"|"progress"|"heading",
message}`, `{kind:"file",status:"create"|"update"|"unchanged"|"conflict",path}`,
and `{kind:"values",values:{label:value}}`. File contents and credentials are
excluded. `doctor.result.findings` retains every `{scope,id,status,message}`;
`connection.result` is the public connection schema above. Deployment results
contain the inspected project/module/migration/function/configuration preview,
including migration names, ownership and hashes. The success envelope means the
requested operation completed; a dry-run never means deployment occurred.
Other local commands expose file changes through events; `result` may be null.
Additive fields/events may appear within schemaVersion 1; consumers should ignore
unknown fields. Admin inspection `--json` retains its existing raw JSON contract
and exit behavior; it is not wrapped in this envelope. Admin mutation output and
the long-running dashboard retain their existing interfaces.

Exit codes: **0** success, **1** failure (or doctor errors/action required), **2**
doctor requested live checks have incomplete evidence, **130** guided cancellation.
The advisory HTTP `cannot verify` finding does not itself force exit 2; inspect
all findings even on exit 0. A successful configuration check is not runtime proof.
Doctor advisory warnings do not become successes for checks marked cannot verify.
Parse/help errors preserve Commander behavior; `--help` is always human help text.
