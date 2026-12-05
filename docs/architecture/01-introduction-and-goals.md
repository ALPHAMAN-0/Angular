# 1. Introduction and goals

## Purpose

The repository holds two Angular practice apps. It has no product purpose. The apps show Angular basics: standalone components, the router, a test setup and a simple UI. The purpose is inferred from the app names, the CLI-generated READMEs and the generic learning notes in the root `README.md`.

## Key features

| App | Feature | Source |
|-----|---------|--------|
| TestApp | Welcome page with a title that reads "Hello, TestApp" | `TestApp/src/app/app.html` |
| TestApp | Six links to Angular documentation pages and three social links | `TestApp/src/app/app.html` |
| TestApp | Router set up with an empty route table | `TestApp/src/app/app.routes.ts` |
| Todo-List | Greeting that changes its name after two seconds | `Todo-List/src/app/app.component.ts` |
| Todo-List | Bootstrap 5 styling and jQuery loaded as global scripts | `Todo-List/angular.json` |
| Todo-List | Placeholder to-do component, not yet shown on the page | `Todo-List/src/app/MyCompunents/todo/todo.component.html` |

No to-do list behaviour exists yet. See [FR-06 in the traceability matrix](../requirements/traceability-matrix.md).

## Quality goals

The goals below are inferred from the code. The repository does not state them.

1. **Clear learning material (inferred)**: each app shows a small set of Angular ideas.
2. **Buildable with the Angular CLI**: each app has `start`, `build`, `watch` and `test` scripts in its package.json.
3. **Safe entry points (inferred)**: each main.ts only bootstraps the app. No code is loaded at run time.
4. **Strict typing**: both apps set `strict` in their tsconfig.json files.

## Stakeholders

| Role | Interest |
|------|----------|
| Repository maintainers | Keep the apps correct, buildable and documented |
| Learners reading the code | Understand each Angular concept with little code |
| Reviewers | Check changes against these docs and the ADRs |
