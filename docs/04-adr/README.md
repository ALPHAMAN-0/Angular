# Architecture Decision Records

This folder records the significant technical decisions of the Angular practice repository in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-two-independent-angular-cli-projects.md) | Two independent Angular CLI projects | accepted | 2025-11-12 |
| [0003](0003-standalone-components-with-bootstrap-application.md) | Standalone components with bootstrapApplication | accepted | 2025-08-08 |
| [0004](0004-karma-jasmine-test-runner.md) | Karma and Jasmine test runner | accepted | 2025-08-08 |
| [0005](0005-bootstrap-and-jquery-global-scripts.md) | Bootstrap and jQuery as global scripts | accepted | 2025-08-08 |

The dates of ADR-0002 to ADR-0005 are the earliest evidence in git. They are backfilled from
the code (see each record's More Information section). ADR-0001 was written on 2026-12-05.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
