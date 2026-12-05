# 4. Solution strategy

Each choice below links to the ADR that explains it.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Keep two apps on different Angular versions | Two independent Angular CLI projects, no shared workspace | [ADR-0002](../04-adr/0002-two-independent-angular-cli-projects.md) |
| Few files to keep in step | Standalone components started with `bootstrapApplication`, no NgModule files | [ADR-0003](../04-adr/0003-standalone-components-with-bootstrap-application.md) |
| Unit tests with no extra setup | Angular CLI Karma builder with Jasmine specs | [ADR-0004](../04-adr/0004-karma-jasmine-test-runner.md) |
| Bootstrap classes in templates | Bootstrap CSS and JavaScript, and jQuery, as global scripts in `Todo-List/angular.json` | [ADR-0005](../04-adr/0005-bootstrap-and-jquery-global-scripts.md) |
| Quality goal: maintainability (NFR-02) | Strict TypeScript and strict templates in both apps | See [§10](10-quality-requirements.md) |
| Quality goal: performance (NFR-04) | zone.js with event coalescing, set in each `app.config.ts` | See [§8 Change detection](08-crosscutting-concepts.md#change-detection) |
| Quality goal: safe entry points (NFR-03) | `main.ts` only bootstraps the app | See [§8 Security](08-crosscutting-concepts.md#security) |
| Routing for future pages | `provideRouter` with an empty route table in both apps | See [§8 Routing](08-crosscutting-concepts.md#routing) |
| Deployment | None. Run with `ng serve`, build with `ng build`. | See [§7](07-deployment-view.md) |

Decomposition: a set of two independent apps, each a single-page app with no internal layers.
The apps use no state library, no backend and no database. Nothing in the code calls for one.

**Evidence:** `TestApp/package.json`, `Todo-List/package.json`, `TestApp/angular.json`,
`Todo-List/angular.json`, `TestApp/src/app/app.config.ts`, `Todo-List/src/app/app.config.ts`
