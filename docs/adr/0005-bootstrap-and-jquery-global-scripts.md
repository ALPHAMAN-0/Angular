# ADR-0005: Bootstrap and jQuery as global scripts

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Todo-List lists `bootstrap` (5.3) and `jquery` (3.7) in its package.json. Its angular.json adds the Bootstrap CSS to the global styles and adds the jQuery and Bootstrap bundle scripts to the global scripts list (`Todo-List/angular.json`). The root component declares a global `$` as `any` (`Todo-List/src/app/app.component.ts`). The component code does not call jQuery.

## Decision
We load Bootstrap CSS and the Bootstrap JavaScript bundle, plus jQuery, as global scripts through the Angular CLI build config. We do not wrap them in Angular libraries.

## Alternatives Considered
### Alternative 1: Angular component library such as ng-bootstrap or Angular Material
- **Pros**: Components built for Angular, typed.
- **Cons**: Extra library to learn and keep up to date.
- **Why not**: Not stated in the repo. The reason is inferred: the app is small.

### Alternative 2: Plain CSS only
- **Pros**: No global scripts, no jQuery.
- **Cons**: More styling work.
- **Why not**: Not stated in the repo. The reason is inferred.

## Consequences
### Positive
- Bootstrap classes work in any template with no import.
- The setup is in one config file.

### Negative
- Global scripts are not checked by the Angular compiler.
- jQuery is not used by the component code, so it adds weight with no current use.

### Risks
- A misspelled package entry `boostrap` also sits in the same package.json. See [R-06 in section 11](../architecture/11-risks-and-technical-debt.md).
