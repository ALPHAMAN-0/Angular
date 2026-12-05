# ADR-0002: Two independent Angular CLI projects

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository holds two Angular practice apps. `TestApp/` uses Angular 20.3. `Todo-List/` uses Angular 18.2. Each folder has its own package.json, angular.json, tsconfig.json and lock file (`TestApp/package.json`, `Todo-List/package.json`). The repository root has no manifest. The apps share no code and no dependencies.

## Decision
We keep each app as a separate Angular CLI project in its own folder. Each app owns its dependencies and config. There is no shared workspace at the root.

## Alternatives Considered
### Alternative 1: One Angular workspace with two projects
- **Pros**: One angular.json, shared tooling.
- **Cons**: The two apps need different Angular majors, so a shared workspace cannot hold both at once.
- **Why not**: The apps are on different Angular versions by design (inferred from their package files).

### Alternative 2: Monorepo tool such as Nx
- **Pros**: Shared caching and task runner.
- **Cons**: Extra tool and config for two small apps.
- **Why not**: Not used in the repository. The reason is inferred: two small apps do not need it.

## Consequences
### Positive
- Each app can move to a new Angular version on its own.
- A change in one app cannot break the other's build.

### Negative
- Install, build and test commands must run in each folder.
- Duplicate tooling versions across the two apps.

### Risks
- The apps drift apart. Their file naming styles and package.json entries already differ. See [R-09 in section 11](../architecture/11-risks-and-technical-debt.md).
