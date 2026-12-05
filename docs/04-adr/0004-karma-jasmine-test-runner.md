---
status: accepted
date: 2025-08-08
decision-makers: project maintainers
---

# Karma and Jasmine test runner

## Context and Problem Statement

Both apps have a `test` script that runs `ng test` (`TestApp/package.json`,
`Todo-List/package.json`). Both list Karma, Jasmine and a Chrome launcher in `devDependencies`,
and both `angular.json` files set a Karma builder. How should unit tests be run and written?

## Decision Drivers

* The default Angular CLI setup should work with no extra configuration
* Specs should use the framework that the CLI documentation uses

## Considered Options

* Angular CLI test builder with Karma, and Jasmine specs
* Jest
* Vitest

## Decision Outcome

Chosen option: "Angular CLI test builder with Karma, and Jasmine specs", because the CLI default
works with no extra setup, and the specs use the same framework as the CLI documentation. Unit
tests run through the Angular CLI test builder for Karma, and specs are written in Jasmine
(`describe`, `it`, `expect`).

### Consequences

* Good, because the CLI default works with no extra setup.
* Good, because specs use the same framework as the CLI documentation.
* Bad, because Karma needs a Chrome-based browser on the developer machine.
* Bad, because Karma is an older tool and its runs are slower than some alternatives (inferred).
* Bad, because no CI runs the tests, so a failing spec can stay unnoticed (see R-05 and R-10 in
  [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`TestApp/angular.json` and `Todo-List/angular.json` use the Karma builder, and spec files
(`TestApp/src/app/app.spec.ts`, `Todo-List/src/app/app.component.spec.ts`) use Jasmine
globals. Running `npm test` in each app folder is the check. This record does not claim that the
tests pass; they were not run for these docs.

## Pros and Cons of the Options

### Jest

* Good, because it is fast and popular.
* Bad, because it needs extra setup with the Angular CLI (inferred).
* Bad, because it is not used in the repository. The reason is not stated (inferred).

### Vitest

* Good, because it is fast and modern.
* Bad, because its integration with the CLI is newer (inferred).
* Bad, because it is not used in the repository. The reason is not stated (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Todo-List/angular.json` (Karma builder, first added in commit `c5db531`, 2025-08-08),
`TestApp/angular.json` (first added in commit `9031e23`, 2025-11-12), both `package.json` files,
and `TestApp/src/app/app.spec.ts`. The date is the earliest evidence in git. The original
reasoning was not recorded; points marked (inferred) are reconstructed.
