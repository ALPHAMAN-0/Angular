# Requirements traceability matrix

## Where the requirements come from

The repository has no requirements document and no issues in the files read. Requirements are inferred from the code, the CLI-generated READMEs and the generic root `README.md`. Each row names its source. The root `README.md` mentions a to-do list only as a beginner project idea.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says, as shown by static reading |
| Partial | Some of the requirement is in the code. Part is missing or not wired. |
| Not implemented | The requirement is described but missing in the code |
| Unverified | Cannot tell from static reading. Needs a build or test run. |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | TestApp shows a welcome page whose heading reads Hello with the app title | Inferred from code | [§5](../architecture/05-building-block-view.md) | `TestApp/src/app/app.ts`, `TestApp/src/app/app.html` | `TestApp/src/app/app.spec.ts` | Implemented |
| FR-02 | TestApp starts with a standalone root component and an app config | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-standalone-components-with-bootstrap-application.md) | `TestApp/src/main.ts`, `TestApp/src/app/app.config.ts` | None (no automated test) | Implemented |
| FR-03 | TestApp sets up the router with a route table | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `TestApp/src/app/app.routes.ts` | None (no automated test) | Partial |
| FR-04 | TestApp links to Angular documentation pages and social pages | Inferred from code | [§3](../architecture/03-context-and-scope.md) | `TestApp/src/app/app.html` | None (no automated test) | Implemented |
| FR-05 | Todo-List shows a greeting with a title and a name | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Todo-List/src/app/app.component.html`, `Todo-List/src/app/app.component.ts` | `Todo-List/src/app/app.component.spec.ts` | Partial |
| FR-06 | Todo-List changes the title after two seconds | Inferred from code | [§6](../architecture/06-runtime-view.md) | `Todo-List/src/app/app.component.ts` | None (no automated test) | Implemented |
| FR-07 | Todo-List has a to-do feature component | Inferred from code | [§5](../architecture/05-building-block-view.md), [R-04](../architecture/11-risks-and-technical-debt.md) | `Todo-List/src/app/MyCompunents/todo/todo.component.ts`, `Todo-List/src/app/MyCompunents/todo/todo.component.html` | `Todo-List/src/app/MyCompunents/todo/todo.component.spec.ts` | Partial |
| FR-08 | Todo-List lets a user add, complete and delete to-do items (basic CRUD) | `README.md` (beginner project idea) | [§1](../architecture/01-introduction-and-goals.md) | None | None (no automated test) | Not implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Both apps build with the Angular CLI build command | Inferred from code | [§7](../architecture/07-deployment-view.md) | `TestApp/angular.json`, `Todo-List/angular.json` | None (no automated test) | Unverified |
| NFR-02 | Both apps use strict TypeScript | Inferred from code | [§10](../architecture/10-quality-requirements.md) | `TestApp/tsconfig.json`, `Todo-List/tsconfig.json` | None (no automated test) | Implemented |
| NFR-03 | Entry files only bootstrap the app. No code is loaded or run at run time. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) | `TestApp/src/main.ts`, `Todo-List/src/main.ts` | None (no automated test) | Implemented |
| NFR-04 | Browser events trigger change detection in batches | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `TestApp/src/app/app.config.ts`, `Todo-List/src/app/app.config.ts` | None (no automated test) | Implemented |
| NFR-05 | Each app runs its unit tests with the test command | Inferred from code | [ADR-0004](../adr/0004-karma-jasmine-test-runner.md) | `TestApp/angular.json`, `Todo-List/angular.json` | `TestApp/src/app/app.spec.ts`, `Todo-List/src/app/app.component.spec.ts` | Unverified |

## Coverage summary

- Requirements: 13 in total, 8 functional (FR) and 5 non-functional (NFR).
- With automated tests: 4 (FR-01, FR-05, FR-07, NFR-05). These tests were not run for these docs.
- Implemented by static reading: 7.
- Partial: 3 (FR-03, FR-05, FR-07).
- Not implemented: 1 (FR-08).
- Unverified: 2 (NFR-01, NFR-05).

## Gaps

### Requirements without automated tests
FR-02, FR-03, FR-04, FR-06, FR-08, NFR-01, NFR-02, NFR-03, NFR-04.

### Documented features missing from the code
- FR-08: to-do CRUD. Only a placeholder exists (FR-07).

### Partial or failing items found in static reading
- FR-05: the root spec looks for an `h1` tag, but the template uses `h2`. The spec likely fails. Not run. See [R-05](../architecture/11-risks-and-technical-debt.md).
- FR-07: the placeholder is not shown. The root template uses a tag that matches no component. See [R-04](../architecture/11-risks-and-technical-debt.md).
- NFR-03 is met by the current code. The root notes describe a removed loader. See [R-01](../architecture/11-risks-and-technical-debt.md).
