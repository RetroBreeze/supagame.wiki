# Multi Boards

Use a Multi Board when one leaderboard entry needs several fields, such as a
lap time, score, and vehicle. Multi Boards are part of [Leaderboards](Leaderboards)
and use the same Supabase Auth sessions. They are available in the Supagame 0.2.0
npm packages and module templates 0.1.6. Follow [Upgrades](Upgrades) if you
already have Supagame installed.

## Create a Multi Board

Run `npx supagame leaderboard multiboard create race-records` for guided setup.
For automation, use a JSON definition:

```sh
npx supagame leaderboard multiboard create race-records --config '{
  "fields": {
    "time": {"type":"duration","required":true,"sortable":true,"filterable":true,"min":0},
    "vehicle": {"type":"string","required":true,"filterable":true}
  },
  "defaultSort":"time",
  "order":"asc",
  "keep":"best"
}'
npx supagame leaderboard list
```

This stages local changes. Follow the [CLI deployment workflow](CLI#deployment)
to preview and apply them. Durations use milliseconds. Choose `best` for the
best complete record, `latest` for the most recent record, or `all` for bounded
history. With `all`, a player can appear multiple times in the rankings.

## Submit and read

With an initialized TypeScript SDK:

```ts
await game.players.ensureAnonymousSession();
await game.leaderboards.submit("race-records", { time: 72430, vehicle: "Falcon" });

const options = { filters: { vehicle: { eq: "Falcon" } }, limit: 20 };
const page = await game.leaderboards.list("race-records", options);
const mine = await game.leaderboards.getMyRecords("race-records", options);
```

Records are submitted atomically. Reads can sort and filter configured fields.
Reuse the same submission key and record if a submission's outcome is uncertain.
If a page has a `nextCursor`, pass it back with the same sorting and filters.
For native engines or direct HTTP clients, use the [HTTP API](API#multi-board-records).

See the [full Multi Boards guide](https://github.com/RetroBreeze/supagame/blob/main/docs/guides/multi-boards.md)
for field types, operators, retention limits, tie rules, and examples for
Live Leaderboards, Achievements, and Admin.
