# 7. Deployment view

The apps are not deployed by this repository. They run on a developer machine, either with the
Angular CLI dev server or as static files produced by the build. Production hosting is unknown.
The diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Infrastructure

No Dockerfile, Compose file, CI workflow, `vercel.json`, `netlify.toml` or Kubernetes manifest is
present. The only deployment-like files are the `angular.json` builders and the npm scripts.

## Environments

| Environment | How it is reached | Evidence |
|-------------|-------------------|----------|
| Developer machine (local) | `http://localhost:4200/` from `ng serve` | `TestApp/README.md`, `Todo-List/README.md` |
| Production | Unknown. Not configured in the repository. | None |

## Build and run

Run these in each app folder. These docs did not run them.

| Step | TestApp | Todo-List |
|------|---------|-----------|
| Install | `npm install` (uses `TestApp/package-lock.json`) | `npm install` (uses `Todo-List/package-lock.json`) |
| Develop | `npm start` (runs `ng serve`) | `npm start` (runs `ng serve`) |
| Build | `npm run build` (runs `ng build`) | `npm run build` (runs `ng build`) |
| Watch build | `npm run watch` | `npm run watch` |
| Test | `npm test` (runs `ng test`, needs Chrome) | `npm test` (runs `ng test`, needs Chrome) |

Build output: `Todo-List` writes to `dist/todo-list` (set in `Todo-List/angular.json`).
`TestApp` sets no output path, so the Angular CLI default applies (inferred).

Both dev servers use port 4200 by default, so run one at a time.

## Configuration

Not applicable: the current code reads no environment variables. Apps are configured only through
their `package.json`, `angular.json` and `tsconfig.json` files. The root notes name an environment
variable, but the name is stale and no code reads it (see R-03 in
[§11](11-risks-and-technical-debt.md)).

**Evidence:** `TestApp/README.md`, `Todo-List/README.md`, `TestApp/angular.json`,
`Todo-List/angular.json`, `TestApp/package.json`, `Todo-List/package.json`
