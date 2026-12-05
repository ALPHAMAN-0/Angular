# arc42 architecture documentation

This folder holds the architecture of the Angular repository in the arc42 template (https://arc42.org). The repository has two independent Angular CLI apps, `TestApp/` (Angular 20) and `Todo-List/` (Angular 18). The apps have no backend, no database and no shared code. Each section describes both apps, or one app where the difference matters.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md): purpose, features, quality goals.
2. [Architecture constraints](02-architecture-constraints.md): technical, organisational and convention limits.
3. [Context and scope](03-context-and-scope.md): the apps and their neighbours.
4. [Solution strategy](04-solution-strategy.md): key technology choices, each linked to an ADR.
5. [Building block view](05-building-block-view.md): the parts of each app and their source files.
6. [Runtime view](06-runtime-view.md): start-up, a timed greeting change and a unit test run.
7. [Deployment view](07-deployment-view.md): how the apps are built and run.
8. [Crosscutting concepts](08-crosscutting-concepts.md): configuration, routing, errors, testing and more.
9. [Architecture decisions](09-architecture-decisions.md): index of all ADRs.
10. [Quality requirements](10-quality-requirements.md): quality tree and scenarios.
11. [Risks and technical debt](11-risks-and-technical-debt.md): risks seen in the code, with mitigations.
12. [Glossary](12-glossary.md): terms used in these docs.
