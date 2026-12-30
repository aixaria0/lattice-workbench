# lattice-workbench

An experimental lattice research workspace described publicly as combining interactive quantum and formal-methods exploration.

## Status and scope

The reviewed root structure establishes an application scaffold and retained artifacts, not the validity of any physical model or proof.

Reviewed source baseline: [`7368872d6ec0`](https://github.com/aixaria0/lattice-workbench/tree/7368872d6ec00edbc85aef849c49864bb74ed77c). This records the source state before this documentation change.

## Repository structure

| Path | Role |
| --- | --- |
| `src/` | Client application source tree |
| `server/` | Server component source tree |
| `migrations/` | Database migration files |
| `public/` | Public-facing application assets |
| `scripts/` | Project-maintenance scripts |
| `package.json`, `package-lock.json` | Package definition and locked dependency graph |
| `vite.config.ts`, `tsconfig.json` | Application build and TypeScript configuration |

The root also contains retained project material under `artifacts/`, `attachments/`, `screenshots/`. Those contents were not evaluated for this overview.

## Package-defined script inventory

The reviewed package declares these script identifiers: `dev`, `build`, `db:migrate`, `build:dev`, `preview`, `preview:restart`, `preview:stop`, `typecheck`, `check:auth`, `test`, `lint`, `format`.

These are existing package metadata, not a runbook or a report of successful execution.

## Verification and limitations

- No GitHub check rollup was present for the reviewed default-branch commit; this is not recorded as a passing verification result.
- No build, test, application execution, deployment, or scientific validation was performed for this documentation overview.
- No product, production, or security readiness claim is made by this overview.

## License

No license file was identified in the reviewed repository root. Consult the repository's applicable licensing terms before reuse or redistribution.
