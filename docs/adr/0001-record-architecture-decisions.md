# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository holds two Angular apps. Their structure and framework choices are visible only in config files and code. No record explains why they are set up as they are. Readers and reviewers need that record to change the apps safely.

## Decision
We record architecture decisions as numbered ADRs in `docs/adr/`, using the format in [template.md](template.md). Each ADR is a short Markdown file that is never rewritten once accepted.

## Alternatives Considered
### Alternative 1: No record
- **Pros**: No upkeep.
- **Cons**: Reasons for choices are lost. Readers must guess.
- **Why not**: The repository is for learning, and the reasons are part of the lesson. (inferred)

### Alternative 2: Notes in the root README or root notes
- **Pros**: One file, easy to find.
- **Cons**: The root notes are already stale (see [section 11](../architecture/11-risks-and-technical-debt.md)). Single long files are hard to change without conflicts.
- **Why not**: Separate numbered files give each decision its own status and history. (inferred)

## Consequences
### Positive
- Each decision has one place to read and one status.
- Changes to a decision are new ADRs, so history stays readable.

### Negative
- Authors must write an ADR for each new decision.

### Risks
- ADRs in this set are backfilled. Their reasons are inferred where marked, and the dates are unknown.
