# Quickstart

Set up a leaderboard in your own Supabase project, then connect it to your game.
You need a Supabase account, an existing project, and **Node.js 24 or 26**.
Hosted setup does not require Docker.

## 1. Install

From your game project's directory:

```sh
npm install -D @retrobreeze/supagame-cli supabase@3.1.0
```

The command is `supagame`. Supabase CLI 3.0.0 and 3.1.0 are supported;
the command above installs 3.1.0.

## 2. Initialize

```sh
npx supagame init
```

Follow the prompts to sign in to Supabase, select your project, and choose
**Leaderboards**. Browser games should add their origin, such as
`http://localhost:5173`; native games can skip this. Connection export is optional.

Confirm the file preview. Supagame prepares your configuration and backend files
locally; the deployment step below installs them in Supabase.

## 3. Create a leaderboard

```sh
npx supagame leaderboard create arcade
```

Choose **points**, **descending** order, and any score bounds your game needs.
This keeps each player's highest score. For a fastest-time board, choose **time**
and **ascending** instead. Confirm the preview to save the board.

## 4. Deploy

Replace `YOUR_PROJECT_REF` with the reference selected during initialization:

```sh
npx supagame deploy --project-ref YOUR_PROJECT_REF
```

Review the destination and pending changes, then type `deploy YOUR_PROJECT_REF`
when prompted. Supagame installs the backend, enables anonymous player sign-in
if needed, and configures your browser origins.

## 5. Connect your game

```sh
npx supagame connection
```

Use the printed project URL, publishable key and API URL in your game.
Keep privileged keys and database credentials out of game clients.

- **JavaScript or TypeScript:** follow the [SDK example](https://github.com/RetroBreeze/supagame/blob/main/packages/sdk-ts/README.md) to sign in, submit a score and read the leaderboard.
- **Other engines:** use the [HTTP API](API) with a Supabase Auth player session for score submissions.
- **Working example:** [Target Rush](https://github.com/RetroBreeze/supagame/tree/main/examples/target-rush) demonstrates a complete leaderboard integration.

If setup needs attention, run `npx supagame doctor --remote --project-ref YOUR_PROJECT_REF`
and follow [Troubleshooting](Troubleshooting).
