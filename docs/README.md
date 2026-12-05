# Angular repository: documentation

This repository holds two separate Angular practice apps, both running in the browser with no
backend:

- `TestApp/`: an Angular 20.3 app with a single welcome page.
- `Todo-List/`: an Angular 18.2 app with a greeting and a placeholder to-do component.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the repository | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running the apps | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Stale root notes

The root files `ARCHITECTURE.md`, `CLAUDE.md`, `TestApp-Bootstrap.md` and the other root notes
were written before these docs and are partly out of date. They are not changed here. These docs
describe the current code. See [arc42 §11](02-arc42/11-risks-and-technical-debt.md) (R-01).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `9206406` | Whole repository. Migrated from `docs/architecture/`, `docs/adr/` and `docs/requirements/`. |
