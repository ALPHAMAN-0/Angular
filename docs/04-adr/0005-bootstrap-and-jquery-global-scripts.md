---
status: accepted
date: 2025-08-08
decision-makers: project maintainers
---

# Bootstrap and jQuery as global scripts

## Context and Problem Statement

`Todo-List` lists `bootstrap` (5.3) and `jquery` (3.7) in its `package.json`. Its `angular.json`
adds the Bootstrap CSS to the global styles, and adds the jQuery and Bootstrap bundle scripts to
the global scripts list. The root component declares a global `$` as `any`
(`Todo-List/src/app/app.component.ts`), but the component code does not call jQuery. How should
Bootstrap and jQuery be loaded into the app?

## Decision Drivers

* Bootstrap classes should work in any template with no import
* The setup should live in one config file
* The app should stay small

## Considered Options

* Bootstrap CSS and JavaScript, plus jQuery, as global scripts through the CLI build config
* An Angular component library such as ng-bootstrap or Angular Material
* Plain CSS only

## Decision Outcome

Chosen option: "Bootstrap CSS and JavaScript, plus jQuery, as global scripts through the CLI build
config", because Bootstrap classes then work in any template with no import, and the setup is in
one config file. We load them as global scripts through the Angular CLI build config and do not
wrap them in Angular libraries.

### Consequences

* Good, because Bootstrap classes work in any template with no import.
* Good, because the setup is in one config file.
* Bad, because global scripts are not checked by the Angular compiler.
* Bad, because jQuery is not used by the component code, so it adds weight with no current use.
* Bad, because a misspelled package entry `boostrap` sits in the same `package.json` (see R-06 in
  [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`Todo-List/angular.json` lists the Bootstrap CSS in `styles` and the jQuery and Bootstrap bundle
in `scripts`. A search for jQuery calls in `Todo-List/src` finds none beyond the `declare var $`
line. Removing jQuery, or adding a typed import, would change this decision.

## Pros and Cons of the Options

### An Angular component library such as ng-bootstrap or Angular Material

* Good, because the components are built for Angular and are typed.
* Bad, because it is an extra library to learn and keep up to date.
* Bad, because it is not used in the repository. The reason is inferred: the app is small.

### Plain CSS only

* Good, because there are no global scripts and no jQuery.
* Bad, because there is more styling work.
* Bad, because it is not used in the repository. The reason is inferred.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Todo-List/package.json`, `Todo-List/angular.json` and `Todo-List/src/app/app.component.ts`
(first added in commit `c5db531`, 2025-08-08). The original reasoning was not recorded; points
marked (inferred) are reconstructed. jQuery is a global variable, so it is a risk (R-08 in
[arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).
