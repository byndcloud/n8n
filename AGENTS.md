# AGENTS.md

## Cursor Cloud specific instructions

This repo is pinned to **n8n v0.130.0** (commit dated 2021-07-22). It is an old
`lerna`-based monorepo (`packages/{workflow,core,cli,nodes-base,editor-ui,node-dev}`)
that predates committed lockfiles, so a naive setup on a modern machine breaks in
several non-obvious ways. The environment is already configured by the update
script; the notes below explain the gotchas so you can build/run/test safely.

### Toolchain: must use Node 14
- The code requires **Node 14** and TypeScript 3.9. `node-sass@4` (editor-ui) only
  builds on Node ≤14, and native modules (`sqlite3@5`) are compiled for Node 14's ABI.
  Do **not** switch to a newer Node — many 2021 deps also use ES2021 syntax at runtime,
  and mixing ABIs breaks the native modules.
- Node 14 is installed via `nvm` and set as the default. If a shell shows a different
  version (e.g. `/exec-daemon/node` is v22), run `nvm use 14` (or start a login shell).
  The update script sources `nvm` and selects Node 14 automatically.

### Dependency pinning: `before=2021-07-23`
- The committed `.npmrc` sets `before=2021-07-23` so npm/lerna resolve the dependency
  versions that existed at the commit date. Without it, uncapped semver ranges resolve
  to modern packages that are incompatible with Node 14 / TS 3.9 (ES2021 `||=`,
  `Object.hasOwn`, TS 4.x type defs, etc.). The update script also sets this via
  `npm config set` so builds stay reproducible even if `.npmrc` is not merged.

### Patched dependency: Google Fonts plugin
- `editor-ui` uses `@beyonk/google-fonts-webpack-plugin`, whose hardcoded API host
  (`google-webfonts-helper.herokuapp.com`) is dead and makes the webpack build **hang
  forever** (unhandled promise rejection, 0% CPU). The update script re-points it to the
  working mirror `gwfh.mranftl.com` inside `node_modules` after each bootstrap. If you
  reinstall deps manually, re-apply that `sed` patch or the editor-ui build/serve hangs.

### Build / run / lint / test
- Standard commands are in the root `package.json` and `CONTRIBUTING.md`. Summary:
  - Install/link: `npm install` then `npm run bootstrap` (handled by the update script).
  - Build all: `npm run build` (per-package `tsc`; `nodes-base` also runs `gulp` to copy
    node icons; `editor-ui` runs a vue-cli webpack build — the slowest step).
  - Lint: `npm run tslint` (or per package: `npx tslint -p tsconfig.json -c tslint.json`).
  - Test: `npm run test` (jest per package; `editor-ui` uses `vue-cli-service test:unit`).
- **The backend refuses to start unless `packages/editor-ui/dist/index.html` exists**, so
  run `npm run build` (or at least build `editor-ui`) once before starting the backend.
- Start the app: `./packages/cli/bin/n8n start` (or `npm run start`). It serves the API
  and the editor UI at http://localhost:5678/ (no auth by default). Data is stored in
  SQLite under `~/.n8n`. Hello-world check: open the editor, add a `Set` node after the
  Start node, and click "Execute Workflow".
- `npm run dev` runs all packages in watch mode (tsc `--watch` + nodemon + `vue-cli serve`);
  `tsc --watch` emits JS even when there are third-party type-def errors, so dev mode
  tolerates them. Build `editor-ui` at least once first (see above).
