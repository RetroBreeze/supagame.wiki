# Account recovery and save conflicts

Use this reference after the [Accounts](Accounts) setup.

## Resolve a save conflict

After displaying both versions and receiving the player's explicit choice:

```ts
const result = await game.saves.resolveAccountSwitch(transition, {
  strategy: 'keepGuest', // 'keepCloud', 'keepGuest', 'merge', or 'defer'
  targetPlayerId: review.targetPlayerId,
  confirmed: true,
  backupExisting: true, // Backups are mandatory; false is rejected.
});
```

- **Keep Cloud:** makes no save writes. Load the target account's current saves and
  archive/isolate any obsolete local queue before resuming gameplay. Never replay the
  guest's queued operations into this account.
- **Keep Guest:** imports the prepared guest slots into the authenticated target,
  retaining its Auth ID. Only slots in the prepared transition are affected; unrelated
  target-only slots are untouched. Guest deletes delete matching target slots, with
  revision checks. The original guest account and its server records are untouched.
- **Merge:** invokes the developer's resolver, validates the returned JSON/Blob and
  persists the chosen payload and operation ID before attempting writes.
- **Defer:** makes no save writes and retains the snapshot. The result is
  `status: 'deferred'` and `targetPlayerId` is still authenticated. Label this **Decide
  later / stay signed in**, never “Cancel account switch.” Keep gameplay paused until
  the player chooses. `cancel` is a deprecated strategy alias returning `deferred`;
  it has never signed out or restored a guest session. Neither strategy is available
  once another resolution has begun; resume or explicitly re-review that operation.

**Cancelling authentication is separate.** Cancel at the provider, or call
`await game.players.cancelAuthFlow(flowId)` before the callback exchange starts.
This invalidates the local flow only while its original session is still current;
callbacks then fail with `FLOW_CANCELLED`. It returns the verified current status.
`AUTH_IN_PROGRESS` means exchange has started; `ACCOUNT_CHANGED` means the source is no
longer the current account. Neither case claims to undo authentication. A different tab
can still change Auth independently: always observe auth state changes.

Offer **Return to guest game** only after verifying the original guest ID is still
signed in. Once Google has replaced that session, this SDK cannot restore guest Auth:
it deliberately does not keep guest refresh/access tokens. Sign-out is not guest recovery.
A save snapshot is data, not a login credential. **Keep Google progress / skip guest
import** completes the save decision, loads Google state, and retains the guest snapshot.

Results contain `{status, strategy, targetPlayerId, completedSlots}`. Replacement uses
existing caller-authenticated HTTP mutations, optimistic revisions and stable operation
IDs. Retry the **same transition and strategy** after an interrupted response. Completed
slots and retained server receipts prevent duplicate revisions within the Cloud Saves
replay guarantee: the latest 3,072 completed operations that are also less than 30 days old. Multi-slot replacement is a
journaled sequence, not an all-slots database transaction; partial progress remains
recoverable. Do not silently change strategy after writes have started.

If another device changes a save, catch `SaveConflictError` and ask the player to review
again. Explicitly call `inspectAccountSwitch(transition, {flowId, restart: true})`, then
show the new metadata and obtain a new choice. Prior reviews/backups remain available;
up to eight prior reviews are retained. A deleted target slot may first report its
tombstone revision as a conflict; explicit re-review records that revision before retry.
Never automatically overwrite a newly observed revision.

## Custom merge example

```ts
await game.saves.resolveAccountSwitch(transition, {
  strategy: 'merge', targetPlayerId: review.targetPlayerId, confirmed: true,
  merge: ({ slot, guest, cloud }) => {
    if (guest?.kind !== 'json' || cloud?.kind !== 'json') {
      throw Error('This game requires an explicit binary-save choice');
    }
    const a = validateCampaign(guest.data);
    const b = validateCampaign(cloud.data);
    return {
      slot, kind: 'json', schemaVersion: 1,
      data: {
        ...b, // Explicit game policy: retain the cloud economy and equipment.
        discoveredAreas: [...new Set([...a.discoveredAreas, ...b.discoveredAreas])],
      },
    };
  },
});
```

There is no universal deep merge. The resolver receives both payloads, kind, revision,
schema version and metadata; it must return a valid `TransferSave` for the same slot.
Validation or callback failure makes no replacement writes. Preserve operation histories
when game-specific rewards or purchases depend on them. A retried transfer uses its
persisted result rather than invoking a non-deterministic resolver again.

## Backups and recovery

`getAccountSwitchRecovery(transition)` returns guest snapshots, original target versions
and prior reviews, including actual binary Blobs. Access requires the original source or
target session. A source session sees guest data only; target backups are returned only
to the target. These are player-controlled save payloads, not credentials or account
recovery keys. JSON.stringify does **not** export Blob contents: export each Blob as a
separate binary file in your application, or preserve it using the supplied durable store.

Guest snapshots and local review journals remain device-local. Browser data clearing or
device loss can remove them; export before accepting irreversible loss.
`discardAccountSwitch(transition, {acceptDataLoss: true})` only removes a completed
local transition after explicit acceptance; failed/deferred snapshots are retained.
It does not delete server revisions.

**Replaced cloud saves now also have server-side recovery.** Keep Guest and Merge send
`backupExisting: true` on JSON, binary and delete mutations. The previous valid slot is
archived in the same database transaction as replacement. Failed writes leave the old
live save and previous history recoverable. Retained operation receipts prevent duplicate
archives on covered retries; do not assume indefinite replay. Ordinary saves can opt into the same flag; restoration always
archives the displaced current save. An older server rejects this flag: update its
migration and Edge function before using replacement; there is no local-only fallback.

Retention is **at most five archived revisions per slot for 30 days from each archive**.
A sixth archive removes the oldest; reads/cleanup prune expired entries. Active slot
contents never expire. JSON backups and all physical binary objects count against the
existing per-player `max_total_bytes` quota (100 MiB default); per-save and active-slot
limits still apply. The existing `max_slots` also independently caps the number of slots
with retained history, including deleted slots, bounding metadata for tiny payloads. Binary backups reference immutable objects in the existing private
bucket, without uploading a duplicate. Cleanup protects every retained reference and
the current restored object. Expired/unreferenced bytes become garbage and remain charged
until `saves.cleanup()` or operator cleanup removes them through Storage. Expiration is
lazy, with no new scheduler: inactive JSON rows may physically remain until the next save
request; they cannot be listed/restored after expiry. Operator cleanup also reclaims
expired binary backups for inactive users. Do not rely on retention beyond these limits.
A quota error stops replacement; clean eligible garbage or have the operator review quotas.

Authenticate the target on any device to inspect/restore its backups. No transition
journal or guest credential is required:

```ts
import { createOperationId } from '@retrobreeze/supagame-sdk';
const owner = await game.players.getAuthStatus();
if (!owner.userId) throw Error('Restore the existing session first');
const revisions = await game.saves.listRevisions('slot1');
// Each item: {save: SaveRecord, archivedAt, expiresAt}; newest first, no JSON payload.
const selected = revisions[0]; // Present metadata; let the player explicitly choose.
if (!selected) throw Error('No retained backup');
const oldJson = selected.save.kind === 'json'
  ? await game.saves.loadRevision('slot1', selected.save.revision)
  : undefined;
// Optional binary preview/download, bounded before fetching:
// await game.saves.loadBinaryRevision('slot1', selected.save.revision, {maxBytes: 8 * 1024 * 1024});
const current = await game.saves.load('slot1');
// Show what will be replaced and ask for consent before this call.
const restoreIntent = {
  slot: 'slot1', revision: selected.save.revision,
  options: {
    expectedRevision: current.revision, generation: current.generation,
    expectedPlayerId: owner.userId, operationId: createOperationId(),
  },
};
await persistIntent(restoreIntent); // Your durable application store, before sending.
await game.saves.restoreRevision(restoreIntent.slot, restoreIntent.revision, restoreIntent.options);
```

Restore uses the retained server payload for JSON or binary; it creates a new monotonically
increasing revision, with the same CAS/receipt rules as replacement. Retry the identical
request, including generation, after a lost response. Exact replay is guaranteed for the latest 3,072 completed operations that are also younger than 30 days. A deleted slot's tombstone revision comes in
`SaveConflictError.current`; review it and obtain consent before retrying against it.
Expired/missing revisions return `SAVE_NOT_FOUND`. Restore never changes scores,
achievements or identities. No API accepts a different owner's ID. See
[Cloud Saves](https://github.com/RetroBreeze/supagame/wiki/Cloud-Saves) for raw HTTP actions and deployment steps.

Existing device-local backups from older releases are not retroactively uploaded.
An interrupted operation started with an older SDK may need explicit re-review with a
new operation ID if its old receipt conflicts with the new backup-required request.
Do not erase its local journal or assume the previous write gained server protection.

Transfers are sequential and bounded: 64 MiB per binary object, 128 MiB combined guest
and current target payloads, 1 MiB JSON and 4 KiB metadata. Large source files are rejected
before download based on trusted save metadata, and downloaded sizes are checked again.
Merged payloads are bounded too. Oversized saves/storage quota failures stop preparation
or replacement with the source and existing cloud state preserved. Arbitrarily large
binary transfer requires a separate resumable server streaming design; it is not silently
skipped or stuffed into localStorage.

Legacy interrupted journals without generation require explicit re-review: call `inspectAccountSwitch` with the associated `flowId` and `restart: true`, then review and resolve again. Old payloads and previous reviews remain recoverable. Never automatically attach fresh context to an old write.
