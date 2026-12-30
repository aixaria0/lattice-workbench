# Lattice Workbench

Lattice Workbench connects quantum-state visualization, correlator and fidelity views, certificate presentation and formal-methods exploration in one interactive research workspace. Its interface lets researchers move between lattice-centric views and documentation-oriented representations.

## Explore the workspace

- `src/components/qubit-lattice.tsx`, `correlators.tsx` and `fidelity-chart.tsx`: lattice and correlation/fidelity views
- `src/components/certificate-panel.tsx`, `event-log.tsx` and `control-panel.tsx`: evidence-oriented presentation and controls
- `src/routes/decoder.tsx`, `zx.tsx`, `explore.tsx` and `ledger.tsx`: specialized exploration routes

The client lives in `src/`; companion server components are in `server/`, database migrations in `migrations/`, and application assets in `public/`. The Vite and TypeScript setup is recorded in `vite.config.ts` and `tsconfig.json`, with dependencies locked in `package-lock.json`.

## Development and verification

The package defines development, build, type-check, test, and lint scripts. See the exact [source revision](https://github.com/aixaria0/lattice-workbench/tree/a3d2c81d0dee7a0cba0fbe89728b6a9a30ad66f5) for the script definitions and dependencies.

Current status: exploratory application source; the reviewed revision's runtime behavior and research quantities have not been independently verified. Validation of the underlying physical and formal models remains a distinct task.
