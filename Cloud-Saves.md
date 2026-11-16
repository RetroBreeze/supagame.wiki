# Cloud Saves

Cloud Saves stores player-owned JSON and binary progress in the developer's Supabase project. No central Supagame service, permanent account or client secret is required. Save data is client controlled: it must never authorize leaderboard changes or achievement unlocks.

This guide targets the v0.1.0 packages and module 0.1.5. The
[protocol and retention reference](https://github.com/RetroBreeze/supagame/blob/main/docs/guides/cloud-save-protocol.md)
defines the generation and finite replay guarantees.

## Quickstart

After [initialization](Quickstart):

```sh
npx supagame add cloud-saves
npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run
# After reviewing the destination and authorizing the displayed changes:
npx supagame deploy --project-ref YOUR_PROJECT_REF
```

Core and Leaderboards are installed as dependencies; you do not need to create a
leaderboard. With an existing Supabase client:

```ts
import { createGameServices, SaveConflictError } from '@retrobreeze/supagame-sdk';
const supagame = createGameServices({ supabase }); // your existing Supabase client
await supagame.players.ensureAnonymousSession(); // reuses existing accounts

const first = await supagame.saves.save('slot1', { level: 1, coins: 12 });
const loaded = await supagame.saves.load<{ level: number; coins: number }>('slot1');
await supagame.saves.save('slot1', { level: 2, coins: 20 }, {
  expectedRevision: loaded.revision, generation: loaded.generation,
  schemaVersion: 1,
  metadata: { label: 'Forest checkpoint' },
});
const slots = await supagame.saves.list(); // metadata only, ordered by slot name
await supagame.saves.delete('slot1');
```

Slots use 1–64 letters, digits, underscores or hyphens, beginning with a letter/digit. `cleanup` is reserved. Arbitrary finite JSON is accepted, including arrays, scalars and null. Undefined values, cycles, sparse arrays, NUL and unpaired surrogates are rejected instead of being silently changed by serialization. JSON floating-point values are allowed; leaderboard scores still require safe integers. JSON saves have no Storage round-trip.

Responses contain generation, slot, kind, revision, schemaVersion, metadata, sizeBytes, createdAt, updatedAt, deleted and objectPath (null for JSON). Loads also contain JSON data. Metadata is a JSON object up to 4 KiB. Schema versions are positive integers defined by the game; Supagame does not migrate or interpret game data. Games must validate data and handle unsupported schema versions.

## Revisions, retries and deletion

Revision 0 is create-only within the observed generation. Every save, delete, prepare,
commit, abort and restore wire request requires a `generation` string. Read
`GET /saves` for `{slots, generation}`, or use the loaded save's revision/generation
pair. The SDK may infer context for immediate writes; a durable write with a supplied
`operationId` must also supply `generation`. Do not infer it anew on a retry.

The SDK remembers observed revisions per player/slot and defaults to revision 0
without one. Concurrent operations serialize per authenticated player, including
quota accounting. Stale revision or generation returns HTTP 409 `SAVE_CONFLICT`
with the current record (possibly null) and server generation. Missing generation
is `INVALID_SAVE` at the wire boundary. Preserve the local payload.

In this example, `originalPlayerId` is the identity that owned the loaded/local
snapshot, `persistIntent` is your durable application store, and `chooseProgress`
is an explicit player/game decision. Persist all options with the payload:

```ts
import { createOperationId } from '@retrobreeze/supagame-sdk';
const intent = {
  data: localData,
  options: {
    expectedPlayerId: originalPlayerId,
    expectedRevision: loaded.revision, generation: loaded.generation,
    operationId: createOperationId(),
  },
};
await persistIntent(intent); // Before first send; retry these exact values.
try {
  await supagame.saves.save('slot1', intent.data, intent.options);
} catch (error) {
  if (!(error instanceof SaveConflictError) || !error.generation) throw error;
  const chosen = await chooseProgress(intent.data, error.current);
  const resolution = {
    data: chosen,
    options: {
      expectedPlayerId: originalPlayerId,
      expectedRevision: error.current?.revision ?? 0,
      generation: error.generation, // Context paired with the state just reviewed.
      operationId: createOperationId(), // Explicit new intent, not a rebased retry.
    },
  };
  await persistIntent(resolution); // Keep the original intent in recovery history.
  await supagame.saves.save('slot1', resolution.data, resolution.options);
  // A further conflict needs another review; never loop by refreshing context.
}
```

Use `createOperationId()` for secure UUIDs, including HTTP LAN browsers with `getRandomValues` but no `randomUUID`. Persist the operation ID, generation, payload and expected revision before sending. An exact retry keeps all four unchanged. Replay is guaranteed for the latest 3,072 completed operations that are also less than 30 days old, not all operations within 30 days. At most 4,096 fingerprinted receipts are retained; covered exact retries remain valid across generation changes. Reusing a key with a different payload is `DUPLICATE_KEY_CONFLICT`. Errors carry `operationId` and the attempted `operationGeneration`; a conflict may separately carry the current server `generation`. Never refresh the generation on a stale queued write automatically: preserve the payload and reconcile explicitly. A retry acknowledgement does not assert that its revision is still the latest: load again to discover subsequent writes.

Deletion creates a tombstone and increments the revision. Loads return `SAVE_NOT_FOUND` and lists omit it, but its revision prevents an old offline create from resurrecting deleted data. While retained, explicit recreation uses the tombstone revision supplied in a conflict. Maintenance bounds unbacked tombstones to 1,024 and removes expired ones after 30 days. It advances generation atomically before forgetting any protection. After removal, explicit recreation uses revision 0 and fresh generation, with a new creation timestamp; old queued creates cannot resurrect the slot.

## Binary saves

```ts
const file = new Blob([largeGameFile], { type: 'application/octet-stream' });
const uploadOwner = await supagame.players.getAuthStatus();
if (!uploadOwner.userId) throw Error('Restore the existing session first');
const uploadContext = await supagame.saves.context();
const uploadIntent = {
  data: file,
  options: {
    expectedPlayerId: uploadOwner.userId,
    generation: uploadContext.generation, expectedRevision: 0,
    schemaVersion: 4, operationId: createOperationId(),
  },
};
await persistIntent(uploadIntent); // Store the Blob and options together.
const saved = await supagame.saves.saveBinary('rpg-campaign', uploadIntent.data, uploadIntent.options);
const restored = await supagame.saves.loadBinary('rpg-campaign');
await engine.restore(await restored.data.arrayBuffer());
await supagame.saves.delete('rpg-campaign', { expectedRevision: saved.revision });
await supagame.saves.cleanup();
```

The SDK manages bucket names, object paths and the upload protocol. Binary data goes directly to private Supabase Storage with the player's session, not through Edge JSON bodies. The HTTP API's prepare action returns an immutable upload ticket; upload through the Storage HTTP API, then commit through Supagame. This protocol is available to other language clients without PostgreSQL access.

1. **Prepare:** bind the observed generation and reserve owner/operation UUID path, exact bytes, content hash, schema, metadata and expected revision. Pending reservations count toward quotas.
2. **Upload:** create an immutable object, never upsert. Restrictive Storage policies require an unexpired reservation and bound both preflight content length and final size. No client can update these objects.
3. **Commit:** verify the object exists and matches reserved size, recheck revision and quotas, then transactionally point the slot at it and retire the old object. Client SHA-256 binds retry content; it is not proof of honest gameplay.
4. **Cleanup:** delete only retired, explicitly aborted or expired pending objects through Storage's API. Keep registry entries until physical deletion succeeds. A live committed object is never deletable by a player.

If upload or commit fails, the previous save remains readable. Retry with the same bytes/options/operation ID and generation. If generation changes before an uncompleted commit, the commit returns `SAVE_CONFLICT`, its reservation becomes garbage, and the previous live save is untouched. Preserve the Blob and explicitly reconcile before preparing a new upload. A covered completed commit remains replayable after registry cleanup. Abort a failed upload with `saves.abortBinary(slot, operationId)`; this cannot abort a committed live version. Pending tickets expire after 24 hours. `saves.cleanup()` retries a bounded batch of the current player's garbage; call it after deletion/replacement or during routine synchronization. Metadata deletion is never used as a substitute for deleting Storage objects.

Binary hashing requires HTTPS or localhost (`crypto.subtle`). Standard uploads restart a failed transfer rather than resuming at a byte offset. The SDK currently reads a Blob into memory for hashing/upload, so memory usage grows with file size. The default 50 MiB limit accommodates larger saves; multi-gigabyte configurations should use a separately reviewed streaming/resumable client for the documented reservation/commit protocol. Supabase recommends resumable transfer above 6 MB: https://supabase.com/docs/guides/storage/uploads/resumable-uploads.

## Durable browser saves

The core SDK has no DOM dependency. Supply an atomic persistence adapter; the optional browser export uses IndexedDB transactions with strict durability and stores Blobs as well as JSON.

```ts
import { createOfflineSaves } from '@retrobreeze/supagame-sdk';
import { createIndexedDbStore, watchSaveConnectivity } from '@retrobreeze/supagame-sdk/browser';
const local = createOfflineSaves({
  saves: supagame.saves,
  store: createIndexedDbStore('my-game-saves'),
  namespace: 'my-game:my-project', // unique per installation/project
  playerId: async () => (await supabase.auth.getSession()).data.session?.user.id ?? null,
});
const reconnect = watchSaveConnectivity(local, {
  slots: ['slot1'], onError: showSyncIssue,
});
const cached = await local.local('slot1');
// Show cached.cloud or the latest cached.pending data immediately.
// Hydration must not replace staged progress with a blank initial state.
try { await local.load('slot1'); } catch (error) { showSyncIssue(error); }
await local.stage('slot1', gameState, { schemaVersion: 1 }); // durable before network
try { await local.sync('slot1'); } catch (error) { showSyncIssue(error); }
// local.stageBinary(slot, blob), local.loadBinary(slot), and local.delete(slot)
// use the same queue. The latest cached binary is available as entry.binary.
reconnect.dispose();
```

The identity callback must return the selected locally restored identity; never a user-controlled owner ID for HTTP requests. The SDK pins queued writes to that identity before selecting its JWT. No session means no authenticated cache access. With an expired session, an application may expose its previously restored local identity for cache access while requiring normal Auth refresh before sync. Do not silently sign in a replacement anonymous user on refresh failure.

Queues retain operation IDs, generations and revisions across reloads. Old queues without generation preserve their payload but require explicit reconciliation before sync. Transactions prevent tabs from losing each other's queued writes. Network, authorization, permission and server errors remain distinct and leave pending data intact. Conflicts store both the current cloud record and the pending local queue. `local.resolve(slot, chosenJson, currentRevision)` explicitly replaces the queue and archives the old queue in history. Use `local.resolveBinary(slot, chosenBlob, currentRevision)` or `local.resolveDelete(slot, currentRevision)` for those operation kinds. Each explicit resolution obtains current context and preserves the replaced queue in history; call `sync` afterward. Nothing silently merges game state.

IndexedDB can be cleared by the user, browser eviction or private-mode restrictions. A failed local transaction is an error, not a successful save. Await staging before navigating away. Large offline files consume the origin's browser quota. Application-level side effects should use durable operation journals.

## Quotas and operations

Defaults: 10 active slots, 1 MiB JSON per slot, 50 MiB binary per slot, 100 MiB total/player and 20 pending binary reservations. Total accounting includes retired binary objects until cleanup. JSON bytes use PostgreSQL's UTF-8 JSON representation, which can differ from minified wire size. Per-player metadata is bounded: 4,096 receipts, 1,024 unbacked tombstones, 4,096 binary registry rows and three rate arrays of at most 60 timestamps. New receipt results and reservation requests each have an 8 KiB serialized limit. Backed slots are independently limited by `max_slots`, with five backups per slot for 30 days. Existing oversized accounts converge through bounded, generation-fenced maintenance; live saves and recovery history are preserved during schema migration. These are live-row bounds; normal autovacuum and Storage garbage collection remain necessary.

```sh
npx supagame saves configure --max-slots 20 --max-json-bytes 524288 \
  --max-binary-bytes 104857600 --max-total-bytes 524288000 --dry-run
npx supagame saves configure --max-slots 20 --max-json-bytes 524288 \
  --max-binary-bytes 104857600 --max-total-bytes 524288000
```

This stages an additive quota/bucket migration. It never rewrites deployed migrations or deletes saves that exceed newly reduced limits. Limits may reject future writes until data is removed or quotas increased. JSON is bounded to 1 MiB; larger state belongs in binary saves. Global Supabase Storage limits can impose a lower maximum than the per-bucket setting. Doctor explicitly cannot verify those from SQL.

```sh
npx supagame doctor --local
npx supagame doctor --remote --project-ref YOUR_PROJECT_REF
npx supagame saves cleanup --local --dry-run
npx supagame saves cleanup --local
npx supagame saves cleanup --remote --project-ref YOUR_PROJECT_REF --dry-run
```

Doctor checks migration history, RLS, grants, function security, private bucket configuration, restrictive Storage guards and deleted-user object records. It distinguishes local configuration, verified database catalog state and unverifiable hosted/runtime settings. It does not prove application correctness or silently repair drift.

Operator cleanup handles deleted Auth users and abandoned uploads without requiring those players to reconnect. It previews up to 100 exact object paths. Hosted execution requires explicit confirmation (or separate `--allow-remote` CI consent), plus `SUPAGAME_STORAGE_ADMIN_KEY` supplied only to the operator process. Never add that credential to the game or commit it. Local cleanup discovers only the selected local fixture's credential in memory. The cleanup RPC acquires the same per-player locks as commits, rechecks liveness, deletes through Storage, then acknowledges registry removal. Failures retain recovery records. Repeat the command for more batches; scheduling it is an operator deployment choice.

## Authentication and security

Saves belong to the authenticated player. Other players cannot read or modify them. Deleted or soft-deleted Auth identities cannot use RPCs, direct save reads or Storage authorization even with an unexpired JWT. Mutations and Storage checks serialize with account deletion through an Auth-row SHARE lock. Direct Data API reads check identity in their read-only snapshot. Orphanable object records survive for operator cleanup. Active-account sign-out revocation continues to follow JWT lifetime; no mandatory session-ID lookup is added.

An anonymous account is tied to its persisted session. Clearing that session or changing browser/device can make saves unrecoverable. Link an email/provider identity to the existing Supabase user when the game later offers account recovery; do not create a different user and assume saves transfer. See https://supabase.com/docs/guides/auth/auth-anonymous and https://supabase.com/docs/guides/auth/auth-identity-linking. See [Accounts](Accounts) for linking and recovery.

Public errors include `SAVE_NOT_FOUND`, `UNAUTHORIZED`, `SAVE_CONFLICT` (with current state), `SAVE_QUOTA_EXCEEDED`, `INVALID_SAVE`, `DUPLICATE_KEY_CONFLICT`, `FORBIDDEN`, and `STORAGE_UNAVAILABLE`. SDK transport failures use `NetworkError` / `NETWORK_UNAVAILABLE`; invalid local inputs use `InvalidParameterError`. Tokens and SQL details are never copied into public errors.

Storage policies protect access, not truth. Modified clients can fabricate plausible progress and cosmetic wallet balances. Leaderboards and achievements continue using their separate trusted submission/rule paths.

Completed mutations, new reservations and first state-changing aborts each have an independent allowance of 60 per rolling 60 seconds per player. Exact valid prepare retries and repeated retained aborts are free; cleanup remains available and cannot reset counters. Excess new work returns `RATE_LIMITED`. Batch game events into checkpoints rather than saving every frame.

## Server revision recovery

Account replacements require durable backups. `save`, `delete` and binary `prepare`
accept optional `backupExisting: true`; binary `commit` uses the persisted reservation.
The previous valid JSON/binary slot is archived atomically only when the mutation commits.
Failed writes preserve it. Ordinary writes leave earlier retained backups protected.

Authenticated `POST /v1/saves/:slot` actions use the existing `sg_cloud_save` RPC:

| Request body | Response |
| --- | --- |
| `{ "action": "revisions" }` | `{generation, revisions: [{save, archivedAt, expiresAt}]}` |
| `{ "action": "loadRevision", "revision": 1 }` | `{generation, save}` including JSON or private binary object path |
| `{ "action": "restore", "generation": "<observed generation>", "revision": 1, "expectedRevision": 3, "operationId": "<uuid>" }` | `{generation, save}` metadata for the new revision |

Restore always archives the current valid save. The server derives ownership from Auth,
locks the player, checks revision/quota and records a stable receipt. Retried requests
return that receipt within the documented replay guarantee even if the original backup has since expired. No owner override,
direct archive-table access, additional bucket or privileged game credential is used.
SDK equivalents are `listRevisions`, `loadRevision`, `loadBinaryRevision`, and
`restoreRevision`; see the [copyable recovery example](https://github.com/RetroBreeze/supagame/wiki/Account-Recovery#backups-and-recovery).

Retention: five prior backed-up revisions per slot, each expiring after 30 days. The
sixth archive prunes the oldest. Expiry is enforced at access, with lazy physical pruning.
The existing `max_slots` independently caps live slots and slots with retained history
(including deleted slots), so tiny payloads cannot accumulate unlimited backup metadata.
Archives share the existing total-byte quota; binary bytes count once per immutable object
and remain charged until physically cleaned up. JSON copies each count. Restoration
creates a new revision without copying binary bytes. Current live data never expires.
`cleanup` protects retained and restored objects; operator cleanup can reclaim expired
binary objects for inactive users. This is a bounded recovery window, not permanent history.

For an existing installation, [upgrade](Upgrades) and deploy both the migrations
and function update before using revision recovery.

All save/delete/prepare/commit/abort/restore mutations require observed generation. Upgrade matching database, Edge and SDK assets together; old generationless writes fail explicitly. See the [complete protocol and migration guide](https://github.com/RetroBreeze/supagame/blob/main/docs/guides/cloud-save-protocol.md).
