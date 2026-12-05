# ADR-0004: Karma and Jasmine test runner

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Both apps have `test` scripts that run `ng test` (`TestApp/package.json`, `Todo-List/package.json`). Both list Karma, Jasmine and a Chrome launcher in `devDependencies`. Both angular.json files set a karma builder. Spec files use `describe`, `it` and `expect` (`TestApp/src/app/app.spec.ts`).

## Decision
We run unit tests with the Angular CLI test builder for Karma, and write specs in Jasmine.

## Alternatives Considered
### Alternative 1: Jest
- **Pros**: Fast, popular.
- **Cons**: Extra setup with the Angular CLI.
- **Why not**: Not used in the repository. The reason is inferred.

### Alternative 2: Vitest
- **Pros**: Fast, modern.
- **Cons**: Newer integration with the CLI.
- **Why not**: Not used in the repository. The reason is inferred.

## Consequences
### Positive
- The CLI default works with no extra setup.
- Specs use the same framework as the CLI docs.

### Negative
- Karma needs a Chrome-based browser on the developer machine.
- Karma is an older tool with a slower run than some alternatives (inferred).

### Risks
- No CI runs the tests. A failing spec can stay unnoticed. See [R-05 and R-10 in section 11](../architecture/11-risks-and-technical-debt.md).
