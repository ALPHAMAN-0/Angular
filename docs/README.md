# Angular repository docs

These docs describe the Angular repository. It is a collection of two separate Angular practice apps:

- `TestApp/`: an Angular 20 app with a single welcome page.
- `Todo-List/`: an Angular 18 app with a greeting and a placeholder to-do component.

## What each folder holds

| Folder | Holds | Start here |
|--------|-------|------------|
| `docs/architecture/` | arc42 architecture documentation, 12 sections | [Architecture index](architecture/README.md) |
| `docs/adr/` | Architecture Decision Records | [ADR index](adr/README.md) |
| `docs/requirements/` | Requirements traceability matrix | [Traceability matrix](requirements/traceability-matrix.md) |

## Stale root notes

The root files `ARCHITECTURE.md`, `CLAUDE.md` and `TestApp-Bootstrap.md` are older than these docs. They describe code that was removed from `TestApp/src/main.ts`. These docs describe the current code. See [arc42 section 11](architecture/11-risks-and-technical-debt.md) for the list of corrections needed. The root notes were not changed here.

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to code that alters a documented behaviour changes the matching doc in the same pull request.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new ADR and mark the old one as superseded.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
