# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

**Setup:**
```sh
yarn  # installs all workspaces and builds react-error-overlay (postinstall)
```

**Development (runs against `packages/cra-template/template`):**
```sh
yarn start   # webpack-dev-server
yarn build   # production build
yarn test    # Jest watcher (set CI=true to run once)
```

**Code quality:**
```sh
yarn format  # Prettier across all packages
yarn alex    # inclusive language linter
```

**E2E tests:**
```sh
yarn e2e:docker  # full suite in Docker (recommended)

# To run E2E tests locally against a single fixture:
cd packages/react-scripts && yarn link
cd ../../test && ../node_modules/.bin/jest --watchAll
# Filter by fixture name with `p` key (e.g. type "webpack-message" to isolate those tests)
```

**Release:**
```sh
yarn compile:lockfile  # must be run and committed before releasing
GITHUB_AUTH="..." yarn changelog  # generate changelog from labeled PRs
npm run publish        # must be npm run, not yarn publish
```

## Architecture

### Monorepo layout

Lerna + Yarn workspaces with independent versioning per package. Key packages:

- **`packages/create-react-app`** — global CLI. Intentionally minimal; must stay compatible with Node 0.10+ and all past globally-installed versions. Modify with extreme caution — any old version of the global CLI must work with the latest `react-scripts`.
- **`packages/react-scripts`** — the heart of the project. Contains all Webpack/Babel/Jest configuration and the `start`, `build`, `test`, and `eject` scripts.
- **`packages/react-dev-utils`** — ~52 utility modules used by `react-scripts` (and concealed from users on eject). Includes webpack plugins, dev server middleware, error formatting, and editor launch utilities.
- **`packages/babel-preset-react-app`** — Babel preset with environment-specific configs (`create.js`, `dev.js`, `prod.js`, `test.js`).
- **`packages/react-error-overlay`** — React error overlay component. Has its own build step (`yarn build:prod`) that is triggered automatically on `yarn` at root.
- **`packages/cra-template`** / **`packages/cra-template-typescript`** — default project templates used when scaffolding.

### react-scripts internals

Entry: `packages/react-scripts/bin/react-scripts.js` — routes `start|build|test|eject` to the corresponding file in `scripts/`.

Configuration layer lives in `packages/react-scripts/config/`:
- `webpack.config.js` — single file covering both dev and prod modes, gated on `process.env.NODE_ENV`
- `webpackDevServer.config.js` — dev server configuration
- `paths.js` — single source of truth for all file/directory paths; always go here first when tracing path-related behaviour
- `modules.js` — module resolution, jsconfig/tsconfig path aliases
- `env.js` — loads `.env*` files and exposes them as `process.env` to the bundle
- `jest/` — Jest transform and setup config, generated at runtime via `scripts/createJestConfig.js`

### Design philosophy (important for PRs)

The project prefers **convention → heuristics → interactivity** over adding configuration flags:
- Entry point is always `src/index.js` (convention)
- Port and CI behaviour are driven by environment variables the tooling already sets (heuristics)
- Port conflicts show a prompt rather than failing (interactivity)

Avoid adding flags or configuration options unless the value is exceptionally high. Always open an issue before starting a large feature.

### E2E test infrastructure

`test/fixtures/` contains ~14 standalone project fixtures (e.g. `typescript`, `webpack-message-formatting`, `mjs-support`). Each fixture is copied to a temp directory, dependencies installed with Yarn PnP, and then tested via a `testSetup` global that exposes `scripts.start()`, `scripts.build()`, `scripts.test()`, and `scripts.serve()`. A Verdaccio local registry (`tasks/verdaccio.yaml`) is used when custom package versions need to be tested.

## Conventions

- **Prettier** (enforced on pre-commit via lint-staged): `singleQuote: true`, `trailingComma: "es5"`, `arrowParens: "avoid"`
- **ESLint** root config (`.eslintrc.json`): `eslint:recommended`, no style rules, `curly: warn`; individual packages may extend with their own rules
- The `eslint-config-react-app` package enforces no style rules on purpose — only catches real errors and accessibility issues (`jsx-a11y`)
- Environment variable files supported in generated apps: `.env`, `.env.local`, `.env.development`, `.env.production` (loaded by `config/env.js`)
- CSS Modules are supported automatically for files matching `*.module.css` / `*.module.scss`
- TypeScript is an optional peer dependency; presence of `tsconfig.json` activates TS support automatically
