# ADR-0003: Standalone components with bootstrapApplication

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Both apps start with `bootstrapApplication` in their main.ts files (`TestApp/src/main.ts`, `Todo-List/src/main.ts`). Components are standalone. Todo-List sets `standalone: true` in its components (`Todo-List/src/app/app.component.ts`). TestApp's root component has no NgModule. The Angular CLI for TestApp creates standalone components by default (inferred from the absence of an NgModule file).

## Decision
We use standalone components and start each app with `bootstrapApplication`. We do not use NgModule files.

## Alternatives Considered
### Alternative 1: NgModule with platformBrowserDynamic
- **Pros**: The classic style, with many examples online.
- **Cons**: One more file type to write and keep in step. Older style.
- **Why not**: Not stated in the repo. The reason is inferred: the newer default is simpler for small apps.

### Alternative 2: Mixed style
- **Pros**: Fits older code.
- **Cons**: Two styles to learn in one repo.
- **Why not**: Not used.

## Consequences
### Positive
- No NgModule files to keep in step.
- Each component lists its own imports, such as `RouterOutlet` in both root components.

### Negative
- Shared imports must be listed in each component.

### Risks
- The feature component in Todo-List is not imported by the root component. A missing import is easy to miss without a build check. See [R-04 in section 11](../architecture/11-risks-and-technical-debt.md).
