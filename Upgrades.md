# Upgrades

Update the CLI from npm, preview available module changes, then deploy:

```sh
npm install -D @retrobreeze/supagame-cli@latest
npx supagame upgrade --dry-run
npx supagame upgrade
npx supagame deploy --project-ref YOUR_PROJECT_REF
npx supagame doctor --remote --project-ref YOUR_PROJECT_REF
```

Review and commit the generated files before deploying. `upgrade` stages known
additive migrations and function updates locally; deployment applies them after
confirmation. It never resets your database. Package versions and installed module
versions are separate.

Modified managed files or conflicting migrations require review. Do not overwrite
applied migrations to resolve a conflict. Run upgrades from one checkout at a time.

To add a feature to an existing installation:

```sh
npx supagame add achievements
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
