# 2. Architecture constraints

The constraints below are visible in the manifests, configs and code.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| TestApp uses Angular 20.3 (`^20.3.0`) with TypeScript `~5.9.2` | `TestApp/package.json` |
| Todo-List uses Angular 18.2 (`^18.2.0`) with TypeScript `~5.5.2` | `Todo-List/package.json` |
| Both apps use standalone components and `bootstrapApplication` | `TestApp/src/main.ts`, `Todo-List/src/main.ts`, [ADR-0003](../04-adr/0003-standalone-components-with-bootstrap-application.md) |
| Both apps use zone.js for change detection (`zone.js ~0.15.0` and `~0.14.10`) | `TestApp/package.json`, `Todo-List/package.json` |
| Both apps run in the browser only. No server code is present. | `TestApp/src/` and `Todo-List/src/` |
| Unit tests run in Karma with Jasmine. Karma needs a Chrome-based browser. | `TestApp/angular.json`, `Todo-List/angular.json` (Karma builder), `karma-chrome-launcher` in both `package.json` files, [ADR-0004](../04-adr/0004-karma-jasmine-test-runner.md) |
| Strict TypeScript and strict template checks in both apps | `TestApp/tsconfig.json`, `Todo-List/tsconfig.json` |
| Todo-List loads Bootstrap `^5.3.7` and jQuery `^3.7.1` as global assets | `Todo-List/package.json`, `Todo-List/angular.json`, [ADR-0005](../04-adr/0005-bootstrap-and-jquery-global-scripts.md) |
| Node.js and npm are required | `README.md` (prerequisites section) |

## Organisational constraints

- Each app has its own `package.json`, `angular.json` and `tsconfig.json`. The repository root has
  no manifest. See [ADR-0002](../04-adr/0002-two-independent-angular-cli-projects.md).
- No CI workflow, Dockerfile or hosting configuration is present in the repository.
- The root notes `ARCHITECTURE.md`, `CLAUDE.md` and `TestApp-Bootstrap.md` were written before
  these docs and are not kept in step with the code (see [§11](11-risks-and-technical-debt.md)).

## Conventions

| Convention | Where it is seen |
|------------|------------------|
| TestApp uses Angular 20 file names with no `.component` suffix: `app.ts`, `app.html`, `app.css` | `TestApp/src/app/` |
| Todo-List uses classic names with a `.component` suffix: `app.component.ts`, `app.component.html` | `Todo-List/src/app/` |
| Todo-List puts its feature component under a folder named `MyCompunents`. The spelling is as found in the repository. | `Todo-List/src/app/MyCompunents/todo/` |
| Each app sets the component prefix `app` | `TestApp/angular.json`, `Todo-List/angular.json` |
| Each app's root component uses the selector `app-root` | `TestApp/src/app/app.ts`, `Todo-List/src/app/app.component.ts` |
| TestApp sets Prettier options in its `package.json` (single quotes, print width 100, Angular parser for HTML). Todo-List has no such block. | `TestApp/package.json` |

**Evidence:** `TestApp/package.json`, `Todo-List/package.json`, `TestApp/tsconfig.json`,
`Todo-List/tsconfig.json`, `TestApp/angular.json`, `Todo-List/angular.json`, `README.md`
