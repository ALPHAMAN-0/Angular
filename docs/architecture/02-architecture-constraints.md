# 2. Architecture constraints

## Technical constraints

| Constraint | Evidence |
|------------|----------|
| TestApp uses Angular 20.3 with TypeScript about 5.9 | `TestApp/package.json` |
| Todo-List uses Angular 18.2 with TypeScript about 5.5 | `Todo-List/package.json` |
| Both apps use standalone components and `bootstrapApplication` | `TestApp/src/main.ts`, `Todo-List/src/main.ts` |
| Both apps use zone.js for change detection | `TestApp/package.json`, `Todo-List/package.json` |
| Both apps run in the browser only. No server code is present. | Both src folders |
| Unit tests run in Karma with Jasmine. Karma needs a Chrome-based browser. | `TestApp/angular.json`, `Todo-List/angular.json` (karma builder), karma-chrome-launcher in both package.json files |
| Node.js and npm are required | `README.md` (prerequisites section) |
| Strict TypeScript in both apps | `TestApp/tsconfig.json`, `Todo-List/tsconfig.json` |

## Organisational constraints

- Each app has its own package.json, angular.json and tsconfig.json. The repository root has no manifest. See [ADR-0002](../adr/0002-two-independent-angular-cli-projects.md).
- No CI workflow, Dockerfile or hosting configuration is present in the repository.
- The root notes `ARCHITECTURE.md`, `CLAUDE.md` and `TestApp-Bootstrap.md` are not kept in step with the code. See [section 11](11-risks-and-technical-debt.md).

## Conventions

| Convention | Where it is seen |
|------------|------------------|
| TestApp uses Angular 20 file names with no `.component` suffix: app.ts, app.html, app.css | `TestApp/src/app/` |
| Todo-List uses classic names with a `.component` suffix: app.component.ts, app.component.html | `Todo-List/src/app/` |
| Todo-List puts feature components under a folder named `MyCompunents`. The spelling is as found in the repository. | `Todo-List/src/app/MyCompunents/todo/` |
| Each app sets the prefix `app` for its components | `TestApp/angular.json`, `Todo-List/angular.json` |
| Each app's root component uses the selector `app-root` | `TestApp/src/app/app.ts`, `Todo-List/src/app/app.component.ts` |
