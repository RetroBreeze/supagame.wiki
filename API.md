# HTTP API

The [OpenAPI 3.1 contract](https://github.com/RetroBreeze/supagame/blob/main/packages/contracts/openapi.yaml) is authoritative.
Base URL: `https://<project-ref>.supabase.co/functions/v1/supagame/v1`, or the
same path under your local API URL. Requests and responses use JSON.

Every application request needs `apikey: <project publishable key>`. Protected
routes also need `Authorization: Bearer <Supabase Auth user access token>`.
Anonymous Supabase **users** are authenticated users; the database `anon` role
means a request without a player session. Never send a service-role/secret key.

| Method and path | Player JWT | Result |
| --- | --- | --- |
| `GET /leaderboards` | Optional | Board summaries (see Admin visibility below) |
| `GET /leaderboards/:id/entries?limit=50&cursor=...` | Optional | `{ entries, nextCursor }` |
| `GET /leaderboards/:id/me` | Required | Visible personal best entry or `null` |
| `POST /leaderboards/:id/scores` | Required | `{ outcome, score, bestScore }` |
| `GET /players/me` | Required | Creates/retrieves the caller's profile |
| `PATCH /players/me` | Required | Updates the caller's display name |
| `GET /achievements` | Required | Achievement definitions and current-player unlock state |
| `GET /saves` | Required | `{slots, generation}`; obtain context even with no slots |
| `GET /saves/:slot` | Required | `{save, generation}`; missing slots return `SAVE_NOT_FOUND` |
| `POST /saves/:slot` | Required | JSON/binary lifecycle and recovery actions; see [Cloud Saves](Cloud-Saves) |
| `POST /saves/cleanup` | Required | `{objects, generation}` for the current player's eligible Storage garbage |

A single-board summary contains `id`, `kind` (`time` or `points`), `sortDirection` (`asc` or
`desc`), and nullable inclusive `minValue`/`maxValue`. A profile contains only
`playerId`, nullable `displayName`, and `createdAt`. An entry contains `playerId`,
nullable `displayName`, safe-integer `score`, competition `rank`, and `achievedAt`.
Timestamps are server-generated ISO date-time strings. Keep their precision.
Hidden players are excluded from public results. Disabled boards are excluded
without Admin; the optional Admin module preserves their readable rankings. A hidden
player's own standing is `null`, while their private profile remains accessible.

## Multi Board records

The existing leaderboard routes also support [Multi Boards](Multi-Boards).

| Route | Player JWT | Behavior |
| --- | --- | --- |
| `GET /leaderboards?view=multi` | Public | List enabled Multi Boards and their schemas |
| `GET /leaderboards/:id/entries?view=multi` | Public | Read ranked records |
| `GET /leaderboards/:id/me?view=multi` | Required | Read the player's records with ranks from the full filtered results |
| `POST /leaderboards/:id/scores` | Required | Submit one complete record in `{"values":{"time":72430,"vehicle":"Falcon"},"submissionKey":"<UUID>"}` |

Both Multi Board read routes for a specific board accept `sortBy`, `order`,
`thenBy`, `thenOrder`, `limit`, `cursor`, and a URL-encoded JSON `filters` object.
For example, `{"time":{"lte":75000},"vehicle":{"eq":"Falcon"}}` applies both
filters. The board configuration determines which fields support sorting and
filtering. Reuse the same filters and sorting with the opaque `nextCursor`.
Read responses contain `entries` and `nextCursor`. Each entry contains the
submitted `values`, a `recordId`, and the player's identity, rank, and timestamp.

## Single-board scores and idempotency

Submit exactly `{ "score": 42500, "submissionKey": "<UUID>" }`. All languages must
respect the JSON safe-integer range **−9007199254740991 to 9007199254740991**, as
well as board bounds. Floating point values, quoted numbers, unknown body fields,
client-supplied player IDs, and oversized bodies are rejected. Max body: 4096 UTF-8
bytes. Send uncompressed `application/json` using UTF-8.

`best` establishes a new personal best; `not_best` accepts an equal/worse score
without changing the original best timestamp. Only one best is retained per
player/board. An ascending board keeps the smallest score; descending keeps the
largest. `kind` is metadata, not a conversion of units or scoring rules.

Keys are scoped to player + board. Retry the same key and score to receive the
**original** result, even after a subsequent better score or changed board state.
A different score for that key returns `DUPLICATE_KEY_CONFLICT`. New valid attempts,
including equal/worse scores, count toward **10 submissions per player per board
in a rolling 60 seconds**. Replays spend no additional quota; invalid attempts do
not create events. Concurrent updates, replays and quota checks serialize in SQL.

## Single-board rankings and pagination

`limit` defaults to 50 and must be 1–100. Equal scores share competition rank:
`1, 1, 3`. Display order is score in board direction, then achievement timestamp
ascending, then player UUID ascending. Ranks are calculated among visible players.

Pass `nextCursor` unchanged as the URL-encoded `cursor` query parameter; omit it on
the first page. `null` means the end. Cursors identify the board and preserve the
last score/timestamp/player tuple. Do not decode and reconstruct them through a
JavaScript `Date`, which loses PostgreSQL microseconds. Malformed cursors and
cross-board cursors fail. Pages are deterministic for unchanged data, **not a
snapshot** across concurrent score changes; refresh from the first page after
updates. Unknown/repeated query parameters are rejected.

## Raw HTTP example

Read a leaderboard from any engine or HTTP client:

```sh
curl 'https://YOUR_PROJECT_REF.supabase.co/functions/v1/supagame/v1/leaderboards/arcade/entries?limit=10' \
  -H 'apikey: YOUR_PUBLISHABLE_KEY'
```

To submit a score, first obtain a player session through Supabase Auth. New guests
can use `POST /auth/v1/signup` with your publishable key and an empty JSON object;
reuse an existing session when available. Send the returned user access token:

```sh
curl 'https://YOUR_PROJECT_REF.supabase.co/functions/v1/supagame/v1/leaderboards/arcade/scores' \
  -H 'apikey: YOUR_PUBLISHABLE_KEY' \
  -H 'Authorization: Bearer PLAYER_ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  --data '{"score":1250,"submissionKey":"90000000-0000-4000-8000-000000000001"}'
```

Generate a new UUID for each gameplay attempt; reuse it when retrying that attempt.
Persist the session and refresh it through Supabase Auth as needed. A failed refresh
must not silently create a new anonymous identity. Unity, Godot and Unreal use their
HTTP/JSON facilities; no official Supagame native SDK exists. See the
[agent integration skill](Agent-Skill) for engine-specific guidance.

## Cloud Saves wire context

Every `save`, `delete`, `prepare`, `commit`, `abort` and `restore` request carries
an observed generation string. A JSON save body is:

```json
{"action":"save","generation":"<observed generation>","expectedRevision":0,"operationId":"<UUID>","schemaVersion":1,"metadata":{},"data":{"level":1}}
```

Persist the payload, generation, revision and operation ID together, scoped to the
original player. Exact replay is guaranteed for the latest 3,072 completed
operations that are also less than 30 days old. Stale context requires explicit
reconciliation with a new operation; never silently refresh an old intent.
Save errors additionally include `SAVE_CONFLICT` (409, with current state and
generation), `SAVE_NOT_FOUND` (404), `INVALID_SAVE` (400),
`SAVE_QUOTA_EXCEEDED` (413) and `STORAGE_UNAVAILABLE` (503).
Save bodies allow 2 MiB transport overhead; JSON data is at most 1 MiB and may have
a lower configured quota. Binary bytes use private Storage after preparation.
See [Cloud Saves](Cloud-Saves) for action shapes, uploads and offline handling.

## Errors

Application failures are `{ "code": "STABLE_IDENTIFIER", "message": "Public explanation" }`.
Never parse message text to select game behavior. Gateways can produce different
bodies, so handle status and malformed JSON defensively in non-SDK clients.

| HTTP status | Identifiers |
| --- | --- |
| 400 | `INVALID_REQUEST`, `INVALID_SCORE`, `INVALID_CURSOR`, `INVALID_DISPLAY_NAME` |
| 401 | `UNAUTHORIZED` |
| 403 | `FORBIDDEN` (origin or database permission) |
| 404 | `LEADERBOARD_NOT_FOUND` (missing; disabled on submissions and on reads without Admin), `NOT_FOUND` (route) |
| 405 | `METHOD_NOT_ALLOWED`, with `Allow` header |
| 409 | `DUPLICATE_KEY_CONFLICT` |
| 413 | `PAYLOAD_TOO_LARGE` |
| 415 | `UNSUPPORTED_MEDIA_TYPE` |
| 429 | `RATE_LIMITED` |
| 500 | `INTERNAL_ERROR` |

Successful application calls return 200. CORS preflight requires no credentials;
Edge returns 204. CLI 3.0.0's local gateway can answer with 200 and broader headers;
3.1.0 removes that implicit gateway wildcard CORS behavior.
Actual browser requests still enforce the exact configured origin allowlist.
CORS is not authentication. Responses are `no-store`; SQL details and stack traces
are not returned by the Edge application.


## Optional features

[Achievements](Achievements), [Cloud Saves](Cloud-Saves) and [Accounts](Accounts)
document their additional operations. The OpenAPI contract includes every route.
For JavaScript and TypeScript, see the [SDK reference](https://github.com/RetroBreeze/supagame/blob/main/packages/sdk-ts/README.md).

With [Admin](Admin) installed, disabled boards remain readable and restricted
players receive `PLAYER_RESTRICTED` (403) on submissions. A board reset invalidates
old cursors; fetch the first page again.
