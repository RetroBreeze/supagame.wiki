# Install Supagame in your game

Supagame provisions services into your own Supabase project. Unity, Godot,
Unreal, browser games and custom engines use the same HTTP API. No native-engine
SDK is bundled; the optional TypeScript SDK is independent of CLI setup.

## Install the provisioning tools

Use Node.js **24 or 26** and exactly Supabase CLI **3.0.0 or 3.1.0**. These are
provisioning tools, not runtime requirements for your game.

Version 0.1.0 remains unpublished. Obtain/build the CLI tarball following
[RELEASING.md](https://github.com/RetroBreeze/supagame/blob/main/RELEASING.md), then:

```sh
npm install -D /ABSOLUTE/PATH/retrobreeze-supagame-cli-0.1.0.tgz
npm install -D --save-exact supabase@3.1.0
npx --no-install supagame init
```

After publication, the first command can instead install
`@retrobreeze/supagame-cli@0.1.0` from npm. The executable name is `supagame`.
Generic setup requires neither a language SDK nor a framework configuration.
Hosted API bundling requires no Docker; local backend tests require containers.

## Guided project setup

Run `npx --no-install supagame init` from your game root. The terminal wizard checks
your environment and existing configuration, checks Supabase account access,
offers the official login flow, and lets you choose a project or enter its ref.
It never silently changes a linked project. Choose services; all current optional
modules include Core/Leaderboards prerequisites. Admin is an operator feature.

Browser origins are optional: native games can skip them. Browser games use exact
scheme/host/port origins, without paths or wildcards. Existing origins are kept.
Optionally export public connection details. Review every planned file and confirm
once. Cancellation writes no project files; initialization never deploys.

```sh
npx --no-install supagame leaderboard create arcade
# If Achievements was selected and arcade is descending:
npx --no-install supagame achievement create first-win
```

Definition commands guide missing settings, show a summary and ask before writing.
They reuse immutable definitions and forward-only migrations. Keep-best is always
true. Use `none` for unbounded scores. `--dry-run` previews without writing.

For explicit automation, no prompts are needed:

```sh
npx --no-install supagame init --project-ref YOUR_PROJECT_REF --module leaderboards --no-interactive
npx --no-install supagame leaderboard create arcade --type points --order desc --keep-best --min 0 --max 1000000 --no-interactive
npx --no-install supagame config origins add https://game.example --dry-run --json
```

CI, redirected input/output, `--json` and `--no-interactive` never wait for input.
They do not authorize hosted changes. See [CLI](https://github.com/RetroBreeze/supagame/wiki/CLI)
for options, stable JSON envelopes, exit codes, cancellation and export rules.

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

Display or export the public values without choosing a framework:

```sh
npx --no-install supagame connection
npx --no-install supagame connection --output supagame.connection.json
```

An export is optional and is not deployment configuration. It uses authenticated
CLI access to obtain a verified project-bound publishable key, never a secret key.

### Optional TypeScript integration

For JavaScript/TypeScript clients only, install the SDK, contracts and Supabase
client following [the SDK README](https://github.com/RetroBreeze/supagame/blob/main/packages/sdk-ts/README.md).
Before publication, install contracts and SDK tarballs together. TypeScript also
needs the documented Node declarations; this does not add Node runtime polyfills.
Other engines use the [HTTP API](https://github.com/RetroBreeze/supagame/wiki/API).
Use your project's URL and **publishable** key:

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

Project creation, choosing game rules and connecting your client remain your responsibilities. The guided CLI assists with login, project/service selection and public connection details. Suspended services, missing account
permissions, custom issuers or deliberate conflicting settings need operator review.
Normal installation does not require navigating multiple dashboard pages.
See [troubleshooting](https://github.com/RetroBreeze/supagame/wiki/Troubleshooting) for concrete remedies.
