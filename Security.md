# Security

Supagame runs in your Supabase project. Your game uses a publishable key and the
current player's Supabase Auth session. Keep service-role keys, secret API keys,
database passwords and operator tokens out of game clients and source control.

## Player access

- Leaderboard reads are public with a project publishable key.
- Profile changes, score submissions, achievements and saves require a verified player session.
- Player identity comes from the verified JWT, never a submitted player ID.
- Row Level Security and restricted database functions protect player-owned data.
- Games cannot directly write protected score or configuration tables.

Anonymous Supabase users have authenticated sessions. They are distinct from
unauthenticated requests. The SDK reuses existing sessions and does not replace
a failing authenticated session with a new guest.

## Anonymous identity and linking

Anonymous progress depends on the saved session. Clearing browser storage or
losing the device can lose access to an unlinked account. Offer [account linking](Accounts)
when players want recovery across devices. Signing into a different account does
not automatically transfer all data; account transitions require explicit choices.

## Score validation

The server enforces board state, integer bounds, personal-best updates,
idempotency and rate limits. Equal scores share competition rank. Concurrent
submissions cannot worsen a personal best.

These controls are not complete anti-cheat protection. Modified clients can submit
plausible fabricated scores. Per-player limits also do not prevent someone creating
multiple anonymous accounts. Competitive games may need trusted gameplay validation.
Save data is client-controlled and must not authorize scores or achievement unlocks.

## Browser and operator boundaries

Browser requests use an exact origin allowlist. CORS is not authentication and does
not prevent direct HTTP clients from calling the API.

The Edge Function uses `verify_jwt = false` at the gateway and validates credentials
inside each route. Keep that configuration so publishable-key public reads work.

[Admin](Admin) operations use trusted operator access, separate from player sessions.
The [dashboard](Admin-Dashboard) runs on loopback and uses a private launch code.
Never expose it publicly or place operator credentials in browser code.

Hosted deployments preview their target and changes before confirmation. Review
all pending migrations and maintain backups appropriate to your project. Supabase
project owners retain control over their database and can alter its protections.

Cloud Saves additionally verifies that the Auth identity exists and is not soft
deleted, including Storage policy checks. Retained JWTs cannot authorize orphaned
reservations after deletion. Independent per-player mutation/reservation/abort
allowances and bounded generation-fenced metadata complement Auth signup limits.
See [Cloud Saves](Cloud-Saves) for exact limits and offline reconciliation.
