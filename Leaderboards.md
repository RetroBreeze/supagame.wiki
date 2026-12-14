# Leaderboards

Leaderboards include anonymous player identities and display names. A single
board keeps each player's best integer score. [Multi Boards](Multi-Boards)
store complete records with configurable fields, retention, sorting, and filters.

## Create a single board

After [initialization](Quickstart), run:

```sh
npx supagame leaderboard create arcade
npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run
# After approval of the previewed hosted changes:
npx supagame deploy --project-ref YOUR_PROJECT_REF
```

Choose points/descending for high scores or time/ascending for fastest times.
You can set minimum and maximum scores. Each board keeps one personal best per
player. Equal scores share competition rank (`1, 1, 3`); display order is stable.
Scores must be safe integers. Time units are up to your game.

## Use a single board in your game

With an [initialized TypeScript SDK](https://github.com/RetroBreeze/supagame/blob/main/packages/sdk-ts/README.md):

```ts
await game.players.ensureAnonymousSession();
await game.players.updateMe({ displayName: 'Player One' });
await game.leaderboards.submit('arcade', 1250);
const top = await game.leaderboards.getTop('arcade', { limit: 10 });
const mine = await game.leaderboards.getMine('arcade');
```

Public leaderboard reads need no player session. Submissions and personal ranks
require one. Display names are 3–24 printable characters. `getMine` returns `null`
until the player has a visible score.

Pagination accepts limits of 1–100; pass `nextCursor` unchanged for the next page.
Use the same submission key when retrying the same attempt. See [HTTP API](API)
for request shapes, errors and rate limits.

Add [Live Leaderboards](Live-Leaderboards) for automatic updates or
[Achievements](Achievements) for score-based unlocks. Use [Admin](Admin) for moderation.

## Single-board pagination performance

The reader seeks page candidates through the ranking indexes and ranks at most
`limit + 1` rows. Exact global ranks still count preceding visible rows under RLS,
including ties; deep pages are not constant-time. Admin generation invalidation
and deterministic ordering remain unchanged. See the [measurements and indexes](https://github.com/RetroBreeze/supagame/blob/main/docs/guides/leaderboard-performance.md)
for scaling limits and index storage/write tradeoffs.
