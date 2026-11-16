# Live Leaderboards

Refresh rankings and notify players when their position changes.

```sh
npx supagame add live-leaderboards
npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run
# After approval of the previewed hosted changes:
npx supagame deploy --project-ref YOUR_PROJECT_REF
```

With an [initialized SDK](https://github.com/RetroBreeze/supagame/blob/main/packages/sdk-ts/README.md):

```ts
await game.players.ensureAnonymousSession(); // reuses an existing session
const subscription = game.leaderboards.subscribe('arcade', {
  topN: 10,
  onUpdate: page => render(page.entries),
  onRankChange: event => showNotice(event),
  onStatus: status => showConnection(status),
  onError: error => showError(error),
});
// On screen/app disposal:
subscription.unsubscribe();
```

The existing full Supabase client supplies Auth and Realtime. Subscription does
not create or replace a session. Call the explicit session helper first.
One active subscription per board per Supabase client is supported; a duplicate
throws an invalid-parameter error. Dispose before replacing a subscription.
Different boards may be subscribed independently. Unsubscribe is idempotent.

## Updates and rank events

The SDK reads the top page and the current player's rank, then refreshes them when
Supabase Realtime signals a change. Reconnects refresh the snapshot. Notifications
carry board IDs only; the HTTP API remains the source of scores and ranks.

`onRankChange` reports `rank_improved`, `rank_dropped`, `entered_top` and `left_top`.
Initial reads, reconnects and account changes establish a baseline without rank
notifications. A refresh can report both rank movement and a top-N crossing.
Ties use the backend's competition rank.

Delivery is best effort. Missed events are reconciled on reconnect; notifications
are not a persistent inbox. Each refresh makes two HTTP reads, so active boards
consume Realtime and API capacity. HTTP failures go to `onError`; if no later
change arrives, dispose and resubscribe to retry.

## Configuration

Deployment installs the module's triggers and private-channel authorization.
Local development needs the full Supabase stack with Realtime enabled.
Run `npx supagame doctor --remote --project-ref YOUR_PROJECT_REF` to check setup.

Existing broad Realtime receive policies may need review. Supagame preserves
project-wide settings and unrelated channels. Test reconnects during gameplay;
diagnostics alone cannot prove WebSocket delivery.
