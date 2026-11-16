# Accounts

Supagame uses Supabase Auth identities. Linking a provider upgrades the current player;
signing in may select another player. These are different operations. No account is
automatically merged, deleted, or assigned another user's identity.

## Configure the client

```ts
import { createClient } from '@supabase/supabase-js';
import { createGameServices } from '@retrobreeze/supagame-sdk';

const supabase = createClient(projectUrl, publishableKey, {
  auth: { flowType: 'pkce', detectSessionInUrl: false },
});
const game = createGameServices({
  supabase,
  accounts: { namespace: `my-game:${projectUrl}` },
});
```

The namespace must uniquely identify this game and Supabase project, and remain stable
across redirects. The default account store is IndexedDB, including Blob support and
atomic transactions. Non-browser applications can supply `accounts.store`, implementing
`LocalStore<unknown>` with durable, atomic read/update operations and Blob support. A
memory-only store is suitable **only for tests**. Storage failure is an error, not a
successful preparation. Session credentials stay in Supabase's own configured storage.
Use HTTPS or localhost; private HTTP LAN addresses are not supported OAuth origins.

## Guest detection and linking

```ts
await game.players.ensureAnonymousSession(); // Reuses an existing authenticated session.
const status = await game.players.getAuthStatus();
// { userId: string | null, isAnonymous: boolean, providers: string[] }
if (status.isAnonymous) {
  // Invoke only after the player clicks Link Google.
  const { url } = await game.players.linkProvider('google', {
    redirectTo: `${location.origin}/auth/callback`,
  });
  location.assign(url);
}
```

`Provider` comes from Supabase, so the API also accommodates other configured providers.
Linking is successful only after callback verification confirms the original user ID,
a permanent user, and the requested provider identity. Profiles, scores, achievements,
saves and game purchases retain their existing owner without migration. If the provider
identity is in use, `AccountError.code === 'ACCOUNT_CONFLICT'` asks the application to
offer **Sign In**, never substitutes it automatically.

`restoreSession()` verifies an existing session without creating a guest. `signOut()`
uses Supabase's local sign-out scope; it does not delete accounts or sign other devices
out. `onAuthStateChange(callback)` returns an `unsubscribe()` handle. Its callback
receives status and the Supabase Auth event, without tokens. Do not await Auth methods
inside that callback: schedule application reload/rebinding outside the Auth callback.

## Existing-account sign-in and safe transitions

Before leaving a guest, pause gameplay/autosaves and finish durable local staging. An SDK
cannot discover arbitrary game state in application memory. Supply every unsynchronized
slot (the final JSON state, binary Blob, or a `kind: 'delete'` entry):

```ts
const transition = await game.saves.prepareAccountSwitch({
  beforeSnapshot: async () => {
    await pauseAndPersistGame();
    return [{ slot: 'campaign', kind: 'json', data: currentProgress, schemaVersion: 1 }];
  },
});
const { url, flowId } = await game.players.signInWithProvider('google', {
  redirectTo: `${location.origin}/auth/callback`,
  transitionId: transition.id,
});
// Persist flowId in application storage if needed to resume the review UI later.
location.assign(url);
```

Preparation captures all existing guest slots plus supplied local slots. It does not
flush or discard pending writes. The latest supplied local state wins over the remote
version for that slot. With `createOfflineSaves`, call
`offline.prepareAccountSwitch(['campaign', 'settings'])` to capture the final pending
JSON/binary/delete operations. This pauses mutations for that identity until
`offline.resumeAfterAccountSwitch()` is explicitly called. Continue to prevent gameplay
changes after preparation.

On a new device with no guest progress, call `signInWithProvider('google', {redirectTo})`
directly. Existing-account sign-in does not preserve the departing guest ID. It recovers
the authenticated account's own profiles, scores, achievements and saves.

## Handle the OAuth callback once, before starting game modules

```ts
const callback = await game.players.handleAuthCallback(location.href);
// Exchanges the code with Supabase's supported PKCE API; verifies the resulting user.
history.replaceState(null, '', location.pathname); // Remove the consumed code.

if (callback.transitionId) {
  const transition = await game.saves.pendingAccountSwitch();
  if (!transition || transition.id !== callback.transitionId) throw Error('Missing snapshot');
  const review = await game.saves.inspectAccountSwitch(transition, {
    flowId: callback.flowId,
  });
  showProgressChoice(review); // Target data is available only after authenticating it.
}
```

Persist `{flowId, transition}` before clearing callback parameters if the conflict UI
must resume after another reload. Flow intent lasts 15 minutes. Missing, expired,
cancelled or mismatched flows fail closed; staged saves remain. Repeated verified
callbacks do not exchange the single-use code again. Supabase owns PKCE validation,
session refresh, verifier storage and token validation. Supagame does not implement an
OAuth server or accept tokens supplied in save snapshots. Error messages omit raw
provider diagnostics and credentials. Retain the original callback URL in memory until
successful handling; do not log it.

For conflict choices, custom merging and backups, see [Account recovery](Account-Recovery).

## Identity changes and security

SDK authenticated responses are discarded if the session changes during a request.
Save revision/generation caches and offline queues are keyed by user identity.
Durable operations retain their original generation alongside UUID, expected
revision and payload; expired or stale context needs explicit reconciliation,
not automatic resubmission under the newly signed-in identity. Live leaderboard
channels detach/rebind on account changes and refresh authentication on token refresh;
achievement polling hydrates the new user's unlocks without replaying historical toasts.
Games must also clear their own runtime state and notifications. Same-ID linking should
preserve state and pending operations. Namespace game state by project and player.

Save replacement does **not** migrate leaderboards, achievement ownership, identities or
server-authoritative progression. Never accept a save as evidence of scores/unlocks.
Modified clients can fabricate plausible game data. Cross-account migration of trusted
server records is outside this capability. No privileged credentials belong in clients.

## Google and CLI setup

Google credentials must be created by the developer. Following the
[official Google provider guide](https://supabase.com/docs/guides/auth/social-sign-in/auth-google):

1. In Google Cloud, select/create a project, configure Google Auth Platform branding,
   audience and test users if the consent screen is in testing mode.
2. Create an OAuth client with application type **Web application**. Add the app's
   HTTPS origin and any localhost development origins as authorized JavaScript origins.
3. Set the authorized redirect URI to
   `https://YOUR_PROJECT_REF.supabase.co/auth/v1/callback` using your own hosted
   project reference. This is distinct from the
   application's callback URL.
4. Keep Client ID/Client Secret in the developer environment or set them in Supabase's
   Google provider settings. Never add them to Vite variables or source control.
5. Enable manual identity linking and configure application callback URLs. The CLI adds
   an exact path plus a query-only glob (`https://game.example/auth/callback\?**`) for
   `sg_flow`/Supabase PKCE flow IDs. It does not wildcard hosts or unrelated paths.

Local configuration (no hosted writes):

```sh
npx supagame auth configure --local --enable-google \
  --redirect http://localhost:5173/ --redirect https://game.example/
npx supagame auth doctor --local
```

This preserves other TOML values and stores `env(GOOGLE_CLIENT_ID)` and
`env(GOOGLE_CLIENT_SECRET)` references. Supply local environment values and restart the
local stack. Real Google localhost OAuth also needs the local Supabase Auth callback
registered with Google; local application and Auth API ports are different.

Hosted read-only preview/diagnostics (requires a developer Management API token in
`SUPABASE_ACCESS_TOKEN`):

```sh
npx supagame auth doctor --remote --project-ref YOUR_PROJECT_REF \
  --redirect http://localhost:5173/ --redirect https://game.example/
npx supagame auth configure --remote --project-ref YOUR_PROJECT_REF \
  --enable-google --redirect http://localhost:5173/ \
  --redirect https://game.example/ --dry-run
```

When separately authorized, rerun configuration without `--dry-run`, inspect the exact
project and patch, and type the requested `auth <project-ref>` confirmation. Noninteractive
writes require the explicit `--allow-remote` flag. Existing redirects are unioned; other
Auth settings are preserved. `--site-url` changes the site URL only when explicitly given.
Credentials are passed only in the HTTPS request body and never printed. The implementation
uses the documented [Auth configuration Management API](https://supabase.com/docs/reference/api/v1-update-auth-service-config),
not a guessed endpoint or broad config push. A fresh read detects intervening changes;
that API does not provide atomic compare-and-swap, so avoid concurrent Auth administration.

`supagame config origins add` manages Edge Function CORS. `supagame auth configure`
manages Supabase Auth redirects. Neither substitutes for the other. `auth doctor` can
verify provider enablement/settings, but cannot prove that Google credentials or consent
screen settings work. No hosted configuration was changed while implementing this feature.
