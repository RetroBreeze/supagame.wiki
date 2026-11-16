# Admin dashboard

A local interface for inspecting players, moderating scores and managing boards.
It is included in `@retrobreeze/supagame-cli` and uses the [Admin](Admin) module.

## Open the dashboard

From a project with Admin deployed and an active Supabase CLI login:

```sh
npx supagame admin dashboard --remote
```

For a running local backend, use `--local` instead. The CLI checks operator access
and prints a loopback URL plus a private launch code. Open the URL and enter the code.
Keep the terminal running for the session. Use `--port 4174` if the default 4173 is busy.

Each launch stays attached to one project. Check the project label before making
changes. The browser uses the launch code, not Supabase operator credentials.

## Available actions

- Inspect leaderboards, players and accepted score events.
- Reset a leaderboard, or disable and enable submissions.
- Hide and restore individual scores.
- Restrict and reinstate a player's score submissions.
- Read audit history.

Every change shows a preview and requires a reason and confirmation. A reset starts
a new generation and has no automatic undo; historical events remain available.
Disable and player restriction preserve existing data. See [Admin](Admin) for details.

After a network error, inspect audit history before retrying. Do not assume that a
missing response means the change failed. Expired previews need a new preview.

## Access over SSH

On the machine with your game project and Supabase login, start the dashboard.
On your computer, forward the same port:

```sh
ssh -L 4173:127.0.0.1:4173 USER@HOST
```

Open `http://localhost:4173` and use the terminal's launch code. Keep both ends on
the same port. The dashboard accepts loopback addresses only; do not expose it
through a public proxy or bind the tunnel to your LAN.

## Troubleshooting

- **Operator verification failed:** check login, project permissions and connectivity.
- **Admin unavailable:** install and deploy the Admin module first.
- **Host or Origin rejected:** use the printed loopback URL or the SSH tunnel above.
- **Configuration changed:** restart the dashboard to select the project again.
- **Session expired:** unlock it again with the terminal code, or relaunch.

Anyone with the launch code and access to the listener can administer that session's
project. Keep the code private and stop the process when finished.
