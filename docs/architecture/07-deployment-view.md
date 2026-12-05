# 7. Deployment view

The apps are not deployed anywhere by this repository. They run on a developer machine or as static files built by the Angular CLI.

## Install

Run `npm install` in each app folder. Each folder has its own lock file: `TestApp/package-lock.json` and `Todo-List/package-lock.json`.

## Run in development

| Step | Command | Result |
|------|---------|--------|
| TestApp | `npm start` in `TestApp/` | Runs `ng serve` on http://localhost:4200/ |
| Todo-List | `npm start` in `Todo-List/` | Runs `ng serve` on http://localhost:4200/ |

Both `TestApp/README.md` and `Todo-List/README.md` give this port. Both apps use the same default port, so run one at a time.

## Build

| App | Command | Output |
|-----|---------|--------|
| TestApp | `npm run build` in `TestApp/` | Output folder named dist (from `TestApp/README.md`). `TestApp/angular.json` sets no output path, so the Angular CLI default applies (inferred). |
| Todo-List | `npm run build` in `Todo-List/` | Folder dist/todo-list (set in `Todo-List/angular.json`) |

The watch script in each app runs a development build that keeps rebuilding on change.

## Tests

`npm test` in each app folder runs `ng test`. Karma starts a Chrome-based browser and runs the Jasmine specs.

## Hosting and containers

Not applicable: the repository contains no Dockerfile, no CI workflow and no hosting configuration (for example Vercel or Netlify files).

## Environment variables

Not applicable: the current code reads no environment variables. The root notes mention one variable name. That mention is stale. See [section 11](11-risks-and-technical-debt.md).
