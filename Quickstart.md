# Install Supagame in your game

Supagame adds player identities, leaderboards and optional live updates to **your
Supabase project**. You choose the game features and browser addresses; the CLI
prepares the database, permissions, functions and hosted prerequisites.

## Install

Use **Node.js 24 or 26** (`^24.0.0 || ^26.0.0`). Supagame supports exactly
**Supabase CLI 3.0.0 and 3.1.0**; other versions are rejected. The examples select
3.1.0 and save it exactly to prevent upgrades to an untested version.
The first npm release is **0.1.0** for all three packages. Publication remains
disabled; the registry installation below is for use only after publication.

### Before npm publication: local tarballs

Obtain these three archives from the maintainer. Installing them in a game does
not require a Supagame checkout or pnpm:

- `retrobreeze-supagame-contracts-0.1.0.tgz`
- `retrobreeze-supagame-sdk-0.1.0.tgz`
- `retrobreeze-supagame-cli-0.1.0.tgz`

To build the archives yourself, run these commands from the Supagame checkout
using pnpm **12.18.0** and a supported Node version:

```sh
pnpm install --frozen-lockfile
mkdir -p dist/release
pnpm --dir packages/contracts pack --pack-destination ../../dist/release
pnpm --dir packages/sdk-ts pack --pack-destination ../../dist/release
pnpm --dir packages/cli pack --pack-destination ../../dist/release
```

`pnpm pack` rebuilds and validates the artifacts and converts the SDK's workspace
dependency to contracts `0.1.0`. Do not use `npm pack` directly on the workspace
SDK or disable the prepack scripts. These commands do not publish anything.

From your game directory, replace `/ABSOLUTE/PATH` with the archive directory:

```sh
npm install /ABSOLUTE/PATH/retrobreeze-supagame-contracts-0.1.0.tgz /ABSOLUTE/PATH/retrobreeze-supagame-sdk-0.1.0.tgz @supabase/supabase-js@2.119.0
npm install --save-dev /ABSOLUTE/PATH/retrobreeze-supagame-cli-0.1.0.tgz
npm install --save-dev --save-exact supabase@3.1.0
```

Supply contracts and SDK together: contracts is not yet available from npm.

### After npm publication: public packages

Use this alternative only once the initial release is available on npm:

```sh
npm install @retrobreeze/supagame-contracts@0.1.0 @retrobreeze/supagame-sdk@0.1.0 @supabase/supabase-js@2.119.0
npm install --save-dev @retrobreeze/supagame-cli@0.1.0
npm install --save-dev --save-exact supabase@3.1.0
```

The SDK also installs contracts transitively; an explicit contracts dependency is
useful for consumers importing DTOs or the exported OpenAPI schema directly.
Supabase's JavaScript client is the SDK's peer (`^2.119.0`, tested at `2.119.0`).

### TypeScript prerequisites and executable

For either installation method, TypeScript projects also need the Node declarations
referenced by Supabase's types, including when targeting browsers:

```sh
npm install --save-dev @types/node@24.19.2
npx --no-install supagame --help
npx --no-install supabase --version
```

If `compilerOptions.types` is restricted in `tsconfig.json`, include `node`.
These declarations do not add Node runtime polyfills. The SDK is ESM; use
compatible TypeScript module resolution (for example NodeNext or Bundler).
The executable name is `supagame`, despite the scoped npm package name.
Other Wiki pages abbreviate commands as `supagame ...`; with a project-local
installation, invoke them as `npx --no-install supagame ...` from your game root.

If your project does not already provide TypeScript, the clean-consumer checks use
`npm install --save-dev typescript@5.9.3`.

Hosted Edge Function deployment uses Supabase CLI's **`--use-api`** bundling and
**does not require Docker**. Local Supabase development and integration tests
require Docker or another supported container runtime. Current Supagame templates
need no static assets; configured `static_files` are rejected before deployment.

## Create your project and sign in

Create a project in Supabase, copy its project reference, then authenticate:

```sh
npx --no-install supabase login
```

The CLI reuses this login. Never put access tokens or privileged keys in game code.

## Choose features and browser addresses

Replace `YOUR_PROJECT_REF` with the reference of your new or existing project:

```sh
npx --no-install supagame init --project-ref YOUR_PROJECT_REF --origin http://localhost:5173
npx --no-install supagame add leaderboards
npx --no-install supagame add live-leaderboards
npx --no-install supagame leaderboard create arcade --type points --order desc --keep-best --min 0 --max 1000000
```

`init` prepares a local Supabase configuration when one is absent and preserves
existing settings. `--origin` is repeatable. It also prepares local browser
configuration without exposing unrelated environment values. Choose each board's
name, score range and whether larger (`desc`) or smaller (`asc`) is better.

Add another browser address later:

```sh
npx --no-install supagame config origins add http://10.0.0.15:5173
```

Origins are exact scheme/host/port addresses. Wildcards, credentials and URL paths
are rejected. Adding origins preserves existing entries. Local commands support
`--dry-run` and can be repeated safely. Use `--workdir` to select another game root.

## Preview and deploy

```sh
npx --no-install supagame deploy --project-ref YOUR_PROJECT_REF --dry-run
npx --no-install supagame deploy --project-ref YOUR_PROJECT_REF
```

Read the destination, module list, migrations, function update and hosted
configuration plan. Type **`deploy YOUR_PROJECT_REF`** to authorize the changes.
The CLI enables anonymous player authentication if needed and installs browser
origins. Live Leaderboards includes its triggers and private-channel authorization;
no copy-paste SQL or dashboard policy setup is needed on a normally provisioned
project. Global Realtime settings and unrelated configuration are preserved.

Existing projects with an unreadable origin setting get a clear migration step:
record **all** addresses that should remain allowed, review the preview, then add
`--replace-origins` to the deployment command. That flag does not replace the
normal authorization prompt. See [configuration reference](https://github.com/RetroBreeze/supagame/wiki/Installation-Reference).

## Verify and connect your game

```sh
npx --no-install supagame doctor --remote --project-ref YOUR_PROJECT_REF
```

Doctor reports **HEALTHY**, **ACTION REQUIRED**, **ERROR**, or **CANNOT VERIFY**
(and advisory warnings). Follow the specific remedy for any failed check. A missing
code receipt or untested browser/WebSocket connection is reported honestly; a
migration record alone never proves that Live Leaderboards works.

Use your project's URL and **publishable** key in the game:

```ts
import { createClient } from '@supabase/supabase-js';
import { createGameServices } from '@retrobreeze/supagame-sdk';

const supabase = createClient(
  'https://YOUR_PROJECT_REF.supabase.co',
  'sb_publishable_YOUR_PROJECT_KEY',
);
const game = createGameServices({ supabase });
await game.players.ensureAnonymousSession();
await game.players.updateMe({ displayName: 'Player One' });

const submissionKey = crypto.randomUUID();
const result = await game.leaderboards.submit('arcade', 1250, submissionKey);
console.log(result.outcome, result.bestScore);
const page = await game.leaderboards.getTop('arcade', { limit: 10 });
console.table(page.entries);
const mine = await game.leaderboards.getMine('arcade');
console.log(mine); // null until this player has a score

// Requires the deployed live-leaderboards module and an authenticated session.
const subscription = game.leaderboards.subscribe('arcade', {
  topN: 10,
  onUpdate(page) { console.table(page.entries); },
  onRankChange(event) { console.log(event.previousRank, event.rank); },
  onStatus(status) { console.log(status); },
  onError(error) { console.error(error instanceof Error ? error.message : 'Live update failed'); },
});
// Call when leaving this screen or disposing the game instance.
window.addEventListener('pagehide', () => subscription.unsubscribe(), { once: true });
```

Replace the example score with a score from actual gameplay.
Scores must be safe integers. See [Live Leaderboards](https://github.com/RetroBreeze/supagame/wiki/Live-Leaderboards) for
subscriptions and [local development](https://github.com/RetroBreeze/supagame/wiki/Local-Development) for the browser demo.

## Add a feature or upgrade later

```sh
npx --no-install supagame add live-leaderboards --dry-run
npx --no-install supagame add live-leaderboards
npx --no-install supagame deploy --project-ref YOUR_PROJECT_REF
```

After installing a newer compatible CLI package:

```sh
npx --no-install supagame upgrade --dry-run
npx --no-install supagame upgrade
npx --no-install supagame deploy --project-ref YOUR_PROJECT_REF
npx --no-install supagame doctor --remote --project-ref YOUR_PROJECT_REF
```

Existing manifests and applied migrations remain valid. Upgrades are additive;
modified files require review. Commit the manifest, migrations, staged function
assets and Supabase configuration. Keep environment files and temporary receipts
out of Git. Do not recreate or reset your project.

Project creation, CLI authentication, choosing score rules/addresses and connecting
your game remain your responsibilities. Suspended services, missing account
permissions, custom issuers or deliberate conflicting settings need operator review.
Normal installation does not require navigating multiple dashboard pages.
See [troubleshooting](https://github.com/RetroBreeze/supagame/wiki/Troubleshooting) for concrete remedies.
