---
status: accepted
date: 2025-11-12
decision-makers: project maintainers
---

# Two independent Angular CLI projects

## Context and Problem Statement

The repository holds two Angular practice apps. `TestApp/` uses Angular 20.3 and `Todo-List/`
uses Angular 18.2. Each folder has its own `package.json`, `angular.json`, `tsconfig.json` and
lock file. The repository root has no manifest. The apps share no code and no dependencies.
How should the two apps be organised in one repository?

## Decision Drivers

* The apps are on different Angular major versions
* Each app should build, test and run on its own
* The repository should stay simple for learners

## Considered Options

* Two independent Angular CLI projects, one folder each, no shared workspace
* One Angular workspace with two projects
* A monorepo tool such as Nx

## Decision Outcome

Chosen option: "Two independent Angular CLI projects, one folder each", because the two apps
run on different Angular majors (inferred from their package files), and a single workspace
cannot hold both at once. Each app owns its dependencies and config, so an app can move to a new
Angular version on its own, and a change in one app cannot break the other app's build.

### Consequences

* Good, because each app can move to a new Angular version on its own.
* Good, because a change in one app cannot break the other app's build.
* Bad, because install, build and test commands must be run in each folder.
* Bad, because tooling versions are duplicated across the two apps.

### Confirmation

Each app folder has its own `package.json`, `angular.json` and `tsconfig.json`
(`TestApp/package.json`, `Todo-List/package.json`), and the root has no manifest. A new
root-level workspace file would contradict this decision.

## Pros and Cons of the Options

### One Angular workspace with two projects

* Good, because there is one `angular.json` and shared tooling.
* Bad, because the two apps need different Angular majors, so the workspace cannot hold both at once.

### A monorepo tool such as Nx

* Good, because it offers shared caching and a task runner.
* Bad, because it adds a tool and configuration for two small apps (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`TestApp/package.json` (first added in commit `9031e23`, 2025-11-12), `Todo-List/package.json`
(first added in commit `c5db531`, 2025-08-08). The date is the day the second app was added.
The original reasoning was not recorded; points marked (inferred) are reconstructed. The apps
drift apart: their file naming and package entries already differ (see
[arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), risk R-09).
