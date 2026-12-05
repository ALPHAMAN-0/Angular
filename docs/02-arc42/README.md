# arc42 architecture documentation

This folder holds the architecture of the Angular repository in the arc42 template
(https://arc42.org). The repository contains two independent Angular CLI apps: `TestApp/`
(Angular 20.3) and `Todo-List/` (Angular 18.2). Neither app has a backend, a database or shared
code. Both run in the browser. The diagrams live in [C4 model](../03-c4-model/README.md), and the
decisions live in the [ADR index](../04-adr/README.md). The requirements are in the
[RTM](../05-rtm/README.md).

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A learning repository with two practice apps. Quality goals: learning clarity, a working CLI build, safe entry points, strict typing. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Angular 20.3 and 18.2, standalone components, Karma and Jasmine, strict TypeScript, no CI. |
| 3 | [Context and scope](03-context-and-scope.md) | A developer runs the apps; a visitor opens them in a browser. Only link-outs go to other sites. |
| 4 | [Solution strategy](04-solution-strategy.md) | Two CLI projects, standalone components, Karma tests, Bootstrap and jQuery as global scripts. |
| 5 | [Building block view](05-building-block-view.md) | Each app has an entry point, an app config, a route table and a root component. Todo-List also has a to-do component that is not wired in. |
| 6 | [Runtime view](06-runtime-view.md) | Start-up of TestApp, the two-second title change in Todo-List, and a unit test run. |
| 7 | [Deployment view](07-deployment-view.md) | Not deployed. Runs on a developer machine with `ng serve`. Builds are static files. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Configuration, routing, change detection, error logging, styling and testing. No security features are used. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Index of the five ADRs. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios for security, maintainability, testability and performance. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Stale root notes, a committed key in git history, an unwired component, a failing spec, and more. |
| 12 | [Glossary](12-glossary.md) | Angular, arc42, C4, ADR and RTM terms used in these docs. |

## Quick tour

For a ten-minute overview, read [§1 Introduction and goals](01-introduction-and-goals.md),
[§3 Context and scope](03-context-and-scope.md), [§4 Solution strategy](04-solution-strategy.md)
and [§5 Building block view](05-building-block-view.md). Then open
[C4 Level 2](../03-c4-model/02-container.md).

**Evidence:** `TestApp/package.json`, `Todo-List/package.json`, `TestApp/src/main.ts`,
`Todo-List/src/main.ts`, `ARCHITECTURE.md`
