# Requirements Traceability Matrix

The requirements below are inferred from the code and configuration, plus one written
requirement from the root `README.md` (FR-08). The repository has no requirements document and no
issue templates. They were traced against the code as of commit `9206406` on 2026-12-06. Each
row names its source, its design link, its code paths and its test paths. Test paths were read,
not run.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | TestApp shows a welcome page whose heading reads "Hello, TestApp" | Inferred from code | [§5 Building block view](../02-arc42/05-building-block-view.md#level-2-testapp), [ADR-0003](../04-adr/0003-standalone-components-with-bootstrap-application.md) | `TestApp/src/app/app.ts`, `TestApp/src/app/app.html` | `TestApp/src/app/app.spec.ts` | Implemented |
| FR-02 | TestApp starts with a standalone root component and an app config | Inferred from code | [§6 Runtime view](../02-arc42/06-runtime-view.md#scenario-1-testapp-starts), [ADR-0003](../04-adr/0003-standalone-components-with-bootstrap-application.md) | `TestApp/src/main.ts`, `TestApp/src/app/app.config.ts` | None (no automated test) | Implemented |
| FR-03 | TestApp sets up the router with a route table | Inferred from code | [§8 Routing](../02-arc42/08-crosscutting-concepts.md#routing) | `TestApp/src/app/app.routes.ts` | None (no automated test) | Partial |
| FR-04 | TestApp links to six Angular documentation pages and three social pages | Inferred from code | [§3 Context and scope](../02-arc42/03-context-and-scope.md#technical-context) | `TestApp/src/app/app.html` | None (no automated test) | Implemented |
| FR-05 | Todo-List shows a greeting with a title and a name | Inferred from code | [§5 Building block view](../02-arc42/05-building-block-view.md#level-2-todo-list) | `Todo-List/src/app/app.component.html`, `Todo-List/src/app/app.component.ts` | `Todo-List/src/app/app.component.spec.ts` | Implemented |
| FR-06 | Todo-List changes the title to a second value after two seconds | Inferred from code | [§6 Runtime view](../02-arc42/06-runtime-view.md#scenario-2-todo-list-greeting-changes) | `Todo-List/src/app/app.component.ts` | None (no automated test) | Implemented |
| FR-07 | Todo-List has a to-do feature component | Inferred from code | [§5 Building block view](../02-arc42/05-building-block-view.md#level-2-todo-list), [C4 Level 3](../03-c4-model/03-component.md#todo-list-container) | `Todo-List/src/app/MyCompunents/todo/todo.component.ts`, `Todo-List/src/app/MyCompunents/todo/todo.component.html` | `Todo-List/src/app/MyCompunents/todo/todo.component.spec.ts` | Partial |
| FR-08 | A user can add, complete and delete to-do items (basic CRUD) | `README.md` (feature list) | [§1 Key features](../02-arc42/01-introduction-and-goals.md#key-features) | None | None (no automated test) | Not implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Both apps build with the Angular CLI build command | Inferred from code | [§7 Deployment view](../02-arc42/07-deployment-view.md#build-and-run) | `TestApp/angular.json`, `Todo-List/angular.json` | None (no automated test) | Unverified |
| NFR-02 | Both apps compile with strict TypeScript and strict template checks | Inferred from code | [§10 Quality scenarios](../02-arc42/10-quality-requirements.md#quality-scenarios) | `TestApp/tsconfig.json`, `Todo-List/tsconfig.json` | None (no automated test) | Implemented |
| NFR-03 | Entry files only bootstrap the app. No code is loaded or run at run time. | Inferred from code | [§8 Security](../02-arc42/08-crosscutting-concepts.md#security), [ADR-0003](../04-adr/0003-standalone-components-with-bootstrap-application.md) | `TestApp/src/main.ts`, `Todo-List/src/main.ts` | None (no automated test) | Implemented |
| NFR-04 | Browser events trigger change detection in batches | Inferred from code | [§8 Change detection](../02-arc42/08-crosscutting-concepts.md#change-detection) | `TestApp/src/app/app.config.ts`, `Todo-List/src/app/app.config.ts` | None (no automated test) | Implemented |
| NFR-05 | Each app runs its unit tests with the test command | Inferred from code | [ADR-0004](../04-adr/0004-karma-jasmine-test-runner.md) | `TestApp/angular.json`, `Todo-List/angular.json` | `TestApp/src/app/app.spec.ts`, `Todo-List/src/app/app.component.spec.ts` | Unverified |
| NFR-06 | A failure while starting an app is logged to the browser console | Inferred from code | [§8 Error handling](../02-arc42/08-crosscutting-concepts.md#error-handling) | `TestApp/src/main.ts`, `Todo-List/src/main.ts` | None (no automated test) | Implemented |
| NFR-07 | Todo-List loads the Bootstrap 5 stylesheet and its JavaScript bundle, and jQuery, as global assets | Inferred from code | [ADR-0005](../04-adr/0005-bootstrap-and-jquery-global-scripts.md) | `Todo-List/angular.json` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 15 (8 FR, 7 NFR) |
| With an automated test | 4 (FR-01, FR-05, FR-07, NFR-05) |
| Implemented / Partial / Not implemented / Unverified / Removed | 10 / 2 / 1 / 2 / 0 |

## Gaps

- **No automated test:** FR-02, FR-03, FR-04, FR-06, FR-08, NFR-01, NFR-02, NFR-03, NFR-04, NFR-06, NFR-07.
- **Tests that do not match the code:** `Todo-List/src/app/app.component.spec.ts` looks for an `h1` tag, but the template renders its greeting in an `h2`. The "should render title" check is expected to fail (not run).
- **Stated but not implemented:** FR-08. The root `README.md` lists basic CRUD for the to-do list. The code has no add, complete or delete behaviour.
- **Partial:** FR-03 (the route table is empty). FR-07 (the feature component is not imported or rendered by the root component, and its template uses the tag `app-todos`, which matches no component).
- **Unverified:** NFR-01 and NFR-05 need a build or a test run, which these docs did not do. Chrome is needed for Karma.
- **Not a requirement, but a risk:** the root notes `ARCHITECTURE.md`, `CLAUDE.md` and `TestApp-Bootstrap.md` describe code that is no longer in `TestApp/src/main.ts` (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-01).
