# 1. Introduction and goals

The repository holds two Angular practice apps. It has no product purpose. The apps show Angular
basics: standalone components, the router, a test setup and a simple UI. The purpose is inferred
from the app names, the Angular CLI READMEs and the learning notes in the root `README.md`.

## Requirements overview

The apps implement a small set of features. The full list, with IDs and status, is in the
[RTM](../05-rtm/README.md).

## Key features

| App | Feature | Source |
|-----|---------|--------|
| TestApp | Welcome page with a heading that reads "Hello, TestApp" (FR-01) | `TestApp/src/app/app.html` |
| TestApp | Six links to Angular documentation pages and three social links (FR-04) | `TestApp/src/app/app.html` |
| TestApp | Router set up with an empty route table (FR-03) | `TestApp/src/app/app.routes.ts` |
| Todo-List | Greeting that changes its title after two seconds (FR-05, FR-06) | `Todo-List/src/app/app.component.ts` |
| Todo-List | Bootstrap 5 styling and jQuery loaded as global scripts (NFR-07) | `Todo-List/angular.json` |
| Todo-List | Placeholder to-do component, not yet shown on the page (FR-07) | `Todo-List/src/app/MyCompunents/todo/todo.component.html` |

The root `README.md` lists "basic CRUD operations" for a to-do list as a project idea. The code
has no such behaviour yet (FR-08, not implemented).

## Quality goals

The goals below are inferred from the code. The repository does not state them.

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Maintainability: strict typing (NFR-02) | Both `tsconfig.json` files turn on `strict` and `strictTemplates` (inferred purpose) |
| 2 | Safety: entry points only bootstrap the app (NFR-03) | Each `main.ts` is a single `bootstrapApplication` call (inferred purpose) |
| 3 | Testability: unit tests run with the CLI test command (NFR-05) | Both apps have Karma and Jasmine specs (inferred purpose) |
| 4 | Performance: batched change detection (NFR-04) | Both `app.config.ts` files set event coalescing (inferred purpose) |

The full scenarios are in [§10 Quality requirements](10-quality-requirements.md).

## Stakeholders

| Role | Expectation |
|------|-------------|
| Developer (maintainer) | Keeps the apps correct, buildable and documented |
| Learner (reader of the code) | Understands each Angular concept with little code |
| Reviewer | Checks changes against these docs and the ADRs |
