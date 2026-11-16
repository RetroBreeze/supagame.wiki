# Local development

Use a local Supabase stack to develop without changing your hosted project.
Install the npm tools and run `npx supagame init` as in [Quickstart](Quickstart),
choosing Leaderboards and your browser origin. Stop before hosted deployment.
Local Supabase requires Docker or a compatible container runtime.

## Start the backend

```sh
npx supagame leaderboard create arcade --type points --order desc --keep-best --min 0
docker network create --driver bridge --opt com.docker.network.bridge.host_binding_ipv4=127.0.0.1 my-game-local
npx supabase start --network-id my-game-local
npx supabase migration up
npx supagame doctor --local
```

Create the network once; its loopback binding keeps the local stack off your LAN.
`start` applies migrations on a fresh database; run `migration up` after staging
later changes. These commands target the local stack.

Read the local project URL and publishable key with `npx supabase status` and use
them in the [SDK](https://github.com/RetroBreeze/supagame/blob/main/packages/sdk-ts/README.md)
or [HTTP client](API). Status output also contains privileged credentials; copy only
the URL and publishable key into your game.

## Configuration

Keep the generated `verify_jwt = false` setting: Supagame verifies credentials per
route. Local anonymous Auth and the Edge runtime must be enabled. Existing explicit
settings are preserved, so review them if sign-in or function startup fails.

Browser origins are configured with `npx supagame config origins add <origin>`.
Restart the local Edge runtime afterward. The generated local environment includes
the default loopback Auth issuer; custom domains may need an `SG_AUTH_ISSUER` override.
Live Leaderboards needs the full stack with Realtime enabled.

## Example and source development

[Target Rush](https://github.com/RetroBreeze/supagame/tree/main/examples/target-rush)
contains the setup and run commands for the sample game. It uses a board named
`target-rush`; configure its URL and publishable key for this local backend.

Repository contributors should follow [AGENTS.md](https://github.com/RetroBreeze/supagame/blob/main/AGENTS.md)
and the scripts in [package.json](https://github.com/RetroBreeze/supagame/blob/main/package.json).
Historical verification results are in the [archive](Archive).
