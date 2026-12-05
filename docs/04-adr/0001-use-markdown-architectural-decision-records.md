---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the
current setup (two separate Angular apps, their versions and their test and style choices) are
hard to recover from the code alone. How should decisions be recorded so they stay next to the
code and are easy to review?

## Decision Drivers

* Records must live in the repository, next to the code they describe
* Records must be plain text that renders on GitHub
* Each decision needs its own status and history

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* Notes in the root README or root notes
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed in the same commit (or pull request) as the code change, and has a
known structure that records the options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because a new reader can see why the two apps are set up the way they are.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters the architecture adds a new ADR, and the [ADR index](README.md) lists
every record. Reviewers check this in the review checklist in
[the Docs as Code guide](../01-docs-as-code/README.md#review-checklist-for-every-change).

## Pros and Cons of the Options

### MADR in docs/04-adr/

* Good, because it is plain Markdown with front matter and fixed sections.
* Good, because the index and the template live next to the records.
* Bad, because the format is more verbose than a short Nygard record.

### Nygard-style ADRs

* Good, because it is short: context, decision, consequences.
* Bad, because it has no standard place for the options that were rejected (inferred).

### Notes in the root README or root notes

* Good, because there is one file, and it is easy to find.
* Bad, because the root notes are already out of date (see [section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because long single files are hard to change without conflicts (inferred).

### No written records

* Good, because there is no upkeep.
* Bad, because the reasons for choices are lost and readers must guess (inferred).

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`
(its number and decision are kept; only the format changed). Backfilled on 2026-12-05 from the
code and converted to MADR on 2026-12-06. Evidence: `docs/04-adr/README.md`, commit
`9206406` (adds the ADR folder). The original reasoning was not recorded; points marked
(inferred) are reconstructed. MADR: https://adr.github.io/madr/
