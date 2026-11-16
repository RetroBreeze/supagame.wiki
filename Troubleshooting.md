# Troubleshooting

Start with a read-only check of your hosted installation:

```sh
npx supagame doctor --remote --project-ref YOUR_PROJECT_REF
```

Use `--local` for a running local stack, or no target flag to check local files.
A “cannot verify” finding is incomplete evidence, not a successful check.
Check actual HTTP behavior separately. Browser verification needs both preflight
and the application request from the exact origin; native/curl success is insufficient.

| Symptom | Check and remedy |
| --- | --- |
| `supagame` not found | Run `npm install -D @retrobreeze/supagame-cli supabase@3.1.0` in your game project, then use `npx supagame`. |
| No `supabase/config.toml` | Run `supagame init --project-ref <ref> --origin <origin>`, or pass the correct `--workdir`. Supagame does not search parents. |
| Missing/mismatched project ref | Compare explicit ref, `supagame.config.json` and Supabase link metadata. `project_id` is not a hosted ref. Never guess or silently relink another project. |
| Conflicting file/migration | Restore original SDK files from Git or resolve unrelated filename collisions deliberately. Applied migrations must not be renamed/rewritten. Dry-run before staging. |
| Unsupported CLI | Install exactly **Supabase CLI 3.0.0 or 3.1.0**, for example `npm install --save-dev --save-exact supabase@3.1.0`. The adapter fails closed on untested versions/output shapes; upgrading the executable alone is insufficient. |
| Anonymous sign-in fails | Run `supagame deploy --project-ref <ref>` to preview and authorize the hosted prerequisite. Existing local disablement requires review of `auth.enable_anonymous_sign_ins`. Check Auth quotas/CAPTCHA, network and clock. The SDK helper does not collect CAPTCHA tokens. |
| Existing session fails refresh | Recover through the caller-owned Supabase client. Do not force anonymous sign-in to mask an error and replace a permanent identity. |
| Browser receives 403/CORS errors | Run `supagame config origins add <origin>`, then preview/deploy. Unknown hosted values require all intended origins and explicit `--replace-origins`. The demo uses `http://127.0.0.1:5173`, different from `http://localhost:5173`. Restart local Edge runtime after config changes. |
| Public read receives 401 | Supply a modern `sb_publishable_...` key; preserve `verify_jwt=false` for this mixed-auth Edge Function. Check the key belongs to this project. |
| Protected request receives 401 | Also send a current Auth user JWT. Check issuer, audience, expiry and role. Local Docker usually needs the external `SG_AUTH_ISSUER` override described in [Local Development](https://github.com/RetroBreeze/supagame/wiki/Local-Development). |
| Generic 500 / function cannot load | Check staged DTO/lock/config files and server-side configuration. Use doctor and local typechecks. Investigate logs privately; never post keys, tokens or status JSON. |
| Missing/disabled leaderboard | Submissions return the same 404 for missing and disabled boards. Without Admin this also applies to reads; Admin preserves disabled-board reads. Ensure the board migration reached the selected database. |
| `INVALID_SCORE` | Use numeric safe integers within inclusive board bounds. `time` does not automatically convert seconds/milliseconds. |
| `DUPLICATE_KEY_CONFLICT` | A score key or retained save operation ID was reused with a different payload. Retry the original intent unchanged; a new UUID requires a genuinely new attempt or explicit reconciliation. |
| `RATE_LIMITED` | Scores: ten new valid attempts per player/board in rolling 60 seconds. Cloud Saves: independent allowances of 60 completed mutations, reservations and first state-changing aborts per rolling minute. Follow the feature-specific retry rules; cleanup does not reset counters. |
| Cursor rejected / rows move | Keep `nextCursor` opaque and on its originating board. Do not round timestamp precision. Restart paging after score/visibility changes; no cross-request snapshot is promised. |
| Lost anonymous profile | Check the original browser/storage. An unlinked anonymous identity generally cannot be recovered after credential loss. The SDK does not merge accounts. |
| Network failure during submission | The server may have committed. Retry the same board, score, player and `submissionKey`; do not generate a new key to retry an uncertain outcome. |


## Cloud Saves after an upgrade

`INVALID_SAVE` from an old raw writer can mean missing `generation`. Durable SDK
writes supplying `operationId` must also supply their originally observed generation.
Do not fill old queued operations with today's generation to get them accepted.

For `SAVE_CONFLICT`, preserve the payload/Blob and original options, review current
cloud state, and explicitly create a new intent with its paired generation/revision.
Offline `resolve`, `resolveBinary` and `resolveDelete` preserve replaced queues in
local history; `sync` sends the newly chosen intent afterward. Exact replay covers
the latest 3,072 completed operations that are also younger than 30 days; a lost
response is not proof of failure. See [Cloud Saves](Cloud-Saves) and
[Account recovery](Account-Recovery) for migration and conflict handling.

## Setup prompts and connection exports

Prompts are disabled in CI, redirected input/output and JSON mode. Supply all
required flags, or use an interactive terminal. `init --interactive` revisits
optional setup questions. See [CLI](CLI) for automation.

Connection exports require permission to read project keys. If no publishable key
exists, create one in Supabase settings. Updating a recognized export requires
`--replace`; an export for a different project is never silently overwritten.

## Interrupted deployment

Run `npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run` to inspect the
remaining work. Deployment may have applied some changes before failing. Inspect
the migration ledger and preserve the local deployment journal and lock until the
outcome is understood; do not delete them to bypass a refusal to retry.

On Linux, login problems may mean the launching session cannot reach its credential
store. Check Supabase login and session access. Update older installations with
`npm install -D @retrobreeze/supagame-cli@latest`.

For deeper diagnosis, `deploy --diagnostic-log <new-file>` writes a private raw log.
It may contain credentials; review and redact it before sharing.
See [Configuration](Installation-Reference) for origin replacement and partial changes.

## Live updates and local development

Live Leaderboards needs the full local Supabase stack with Realtime enabled.
On hosted projects, check service health, Realtime policies and the player's session.
Doctor checks configuration; test WebSocket reconnects in your game too.

Hosted deployment needs no Docker. Local backend development does; see
[Local development](Local-Development). For the sample game, follow the
[Target Rush README](https://github.com/RetroBreeze/supagame/blob/main/examples/target-rush/README.md).
