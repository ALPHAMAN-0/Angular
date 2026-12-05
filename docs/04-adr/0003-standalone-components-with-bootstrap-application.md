---
status: accepted
date: 2025-08-08
decision-makers: project maintainers
---

# Standalone components with bootstrapApplication

## Context and Problem Statement

Both apps start with `bootstrapApplication` in their `main.ts` files
(`TestApp/src/main.ts`, `Todo-List/src/main.ts`). The components are standalone: `Todo-List`
sets `standalone: true` in its components (`Todo-List/src/app/app.component.ts`), and the
`TestApp` root component has no NgModule. How should the apps declare and start their components?

## Decision Drivers

* Few files to write and keep in step
* A simple start-up path for learners
* Each component should show what it depends on

## Considered Options

* Standalone components started with `bootstrapApplication`
* NgModule with `platformBrowserDynamic`
* A mix of both styles

## Decision Outcome

Chosen option: "Standalone components started with `bootstrapApplication`", because there are no
NgModule files to keep in step, and each component lists its own imports, such as
`RouterOutlet` in both root components. We do not use NgModule files.

### Consequences

* Good, because there are no NgModule files to keep in step.
* Good, because each component lists its own imports.
* Bad, because shared imports must be listed in each component that needs them.
* Bad, because a missing import is easy to miss without a build check. The `Todo-List` feature
  component is not imported by the root component (see R-04 in
  [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

Both `main.ts` files call `bootstrapApplication`, and no `NgModule` declaration exists in
either `src/` folder. Components declare `standalone: true` or use the Angular 20 default. A
new `NgModule` would contradict this decision.

## Pros and Cons of the Options

### NgModule with platformBrowserDynamic

* Good, because it is the classic style, with many examples online.
* Bad, because it adds one more file type to write and keep in step, and it is the older style.
* Bad, because the reason for not choosing it is not stated in the repository. The newer default
  is simpler for small apps (inferred).

### A mix of both styles

* Good, because it fits older code.
* Bad, because two styles must be learned in one repository. Not used in the repository.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Todo-List/src/main.ts` and `Todo-List/src/app/app.component.ts` (first added in commit
`c5db531`, 2025-08-08); `TestApp/src/main.ts` and `TestApp/src/app/app.ts` (first added in
commit `9031e23`, 2025-11-12). The date is the earliest evidence of the standalone style. The
original reasoning was not recorded; points marked (inferred) are reconstructed.
