# Upgrades

Update the CLI from npm, preview available module changes, then deploy:

```sh
npm install -D @retrobreeze/supagame-cli@latest
npx supagame upgrade --dry-run
npx supagame upgrade
npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run
# After approval of the exact hosted destination and changes:
npx supagame deploy --project-ref YOUR_PROJECT_REF
npx supagame doctor --remote --project-ref YOUR_PROJECT_REF
```

Review and commit the generated files before deploying. `upgrade` stages known
additive migrations and function updates locally; deployment applies them after
confirmation. It never resets your database. Package versions and installed module
versions are separate: public npm packages are 0.2.0 and current module templates
are 0.1.6. Do not manually set module versions to the npm version.

Modified managed files or conflicting migrations require review. Do not overwrite
applied migrations to resolve a conflict. Run upgrades from one checkout at a time.

## Multi Boards in 0.2.0

[Multi Boards](Multi-Boards) are included in Leaderboards. Upgrade the installed
Leaderboards templates and deploy the staged migrations and Edge Function
together. Existing single boards keep their data and API behavior. Install SDK
0.2.0 to use the new TypeScript methods, or use the [HTTP API](API#multi-board-records).

To add an optional module to an existing installation:

```sh
npx supagame add achievements
npx supagame deploy --project-ref YOUR_PROJECT_REF --dry-run
# After approval:
npx supagame deploy --project-ref YOUR_PROJECT_REF
```

Update the client SDK when needed with `npm install @retrobreeze/supagame-sdk@latest`.
Follow the [changelog](https://github.com/RetroBreeze/supagame/blob/main/CHANGELOG.md)
for compatibility changes.

## Check health

`npx supagame doctor` checks local files. Add `--local` for a running local database
or `--remote --project-ref YOUR_PROJECT_REF` for hosted checks. Findings distinguish
healthy checks, warnings, action required, errors and checks that could not be verified.
Use `--verbose` for detail or `--json` for automation.

See [Troubleshooting](Troubleshooting) for interrupted deployments and configuration drift.

## Cloud Saves generation protocol (module 0.1.5)

Apply the additive migrations and matching Edge/SDK assets together. Existing live
saves and five-revision recovery history survive. Old generationless writers fail
closed; retain offline payloads and explicitly reconcile before creating new
operations. Prepared legacy uploads cannot commit without generation context;
abort/collect them and explicitly prepare again. Replay is finite: the latest
3,072 completed operations that are also less than 30 days old. See [Cloud Saves](Cloud-Saves).
