# Admin

Inspect players, moderate scores and manage leaderboards using trusted Supabase
operator access. Admin tools are separate from the game API.

## Install

```sh
npx supagame add admin
npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run
# After approval of the previewed hosted changes:
npx supagame deploy --project-ref YOUR_PROJECT_REF
```

Existing installations should [upgrade](Upgrades) first. Core and Leaderboards
are included as dependencies. Open the [dashboard](Admin-Dashboard) for a visual
interface, or use the commands below.

## Commands


Operational CLI commands require `--local` or `--remote --project-ref <exact-ref>`.
The dashboard uses `--local` or `--remote`, pinning the configured reference at startup.
Hosted references must agree with the manifest and existing link metadata.
The following examples target a local test installation; substitute
`--remote --project-ref YOUR_PROJECT_REF` for a hosted project.

```sh
npx supagame admin doctor --local
npx supagame admin leaderboard list --local
npx supagame admin leaderboard inspect arcade --local
npx supagame admin leaderboard inspect arcade --generation 1 --local
npx supagame admin leaderboard reset arcade --local --dry-run
npx supagame admin leaderboard reset arcade --local --reason "Start a new competition"
npx supagame admin leaderboard disable arcade --local --reason "Pause submissions"
npx supagame admin leaderboard enable arcade --local --reason "Resume competition"
npx supagame admin score inspect SCORE_UUID --local
npx supagame admin score hide SCORE_UUID --local --reason "Invalid run"
npx supagame admin score restore SCORE_UUID --local --reason "Appeal accepted"
npx supagame admin player inspect PLAYER_UUID --local
npx supagame admin player restrict PLAYER_UUID --local --reason "Submission abuse"
npx supagame admin player reinstate PLAYER_UUID --local --reason "Restriction reviewed"
npx supagame admin audit list --local
```

All modifying commands support `--dry-run`. These run only read-only database
queries and do not prompt. Real changes require a nonempty reason and typing the
specified action, target and destination. For explicit unattended authorization,
use `--yes` locally or `--allow-remote` remotely. Neither flag authorizes another
project. Read commands support `--json` (JSON rows without the destination label).
Errors exit 1; success exits 0. Raw subprocess errors are withheld to protect
credentials. Doctor is read-only and exits unsuccessfully on failed checks.

The preview prints an operation UUID and target revision. Save both before
retrying an uncertain operation:

```sh
npx supagame admin leaderboard reset arcade --local --yes \
  --reason "Start a new competition" \
  --operation-id 90000000-0000-4000-8000-000000000001 \
  --expected-revision 0
```

A retry must use the original UUID, revision, action, target and reason. The
server returns the original result without another mutation or audit record.
A different operation against a stale administrative revision fails. After a
network failure inspect audit history before retrying; never assume a missing
response means the transaction failed.

## Behavior and reversibility

Reset advances the generation atomically and clears only the derived current
best-score projection. All accepted events remain in private history. New
submissions start fresh; accepted retries return their original receipts without
writing again. Old cursors are rejected with `INVALID_CURSOR`; reload the first
page after a reset. There is no automatic generation rollback command.

Score IDs are UUIDs assigned to retained accepted submission events, including
non-improvements. Inspection lists the latest 100 events in a selected generation
and counts all generations. These are accepted events, not a complete history of
rejected requests. Hide excludes an event and recalculates that player's best
from other visible events in the active generation. Restore reverses that event's
moderation; a historical restore cannot enter the current generation. New valid
submissions can establish a new best without unhiding a moderated event.

Disable/enable is reversible and preserves readable rankings. Restrict/reinstate
is reversible and affects only score submission, including retries while
restricted (`PLAYER_RESTRICTED`, HTTP 403). It does not sign players out, alter
profiles, delete saves or revoke achievements. Anonymous-account restrictions
cannot prevent someone creating a new anonymous identity.

Live subscribers receive board-only invalidation hints and refresh through the
normal API. No audit details, reasons, submission keys or row images are broadcast.


## Access and audit

Commands use your Supabase CLI operator credentials. Player sessions and game
keys cannot authorize administrative actions. Keep operator credentials out of
clients, source control and logs.

Successful changes write an audit record in the same transaction. Records include
the action, target, reason, database actor and outcome. The actor identifies the
database role, not the human using it. Audit listing returns the latest 100 actions.
Project owners retain control over the database; the audit log is not tamper-proof
against its owner. Do not put secrets in reasons.
