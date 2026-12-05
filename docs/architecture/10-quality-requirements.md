# 10. Quality requirements

## Quality tree

The categories are inferred from the code. The repository does not name them.

```mermaid
flowchart LR
    Q["Quality"] --> S["Security"]
    Q --> M["Maintainability"]
    Q --> T["Testability"]
    Q --> P["Performance"]
    S --> S1["No dynamic code in entry points"]
    M --> M1["Strict TypeScript"]
    M --> M2["Standard CLI layout"]
    T --> T1["Jasmine specs run in Karma"]
    P --> P1["Event coalescing in change detection"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Status |
|----|---------|----------|---------|--------|
| QS-01 | Security | A reviewer opens `TestApp/src/main.ts` and finds only the bootstrap call and its `catch`. | Read the file. No `eval`, no fetch and no import of a network library. | Met on static reading |
| QS-02 | Maintainability | A developer runs `npm run build` in `Todo-List/` with strict TypeScript on. | Build finishes with no errors. | Unverified: not run for these docs |
| QS-03 | Maintainability | A developer runs `npm run build` in `TestApp/`. | Build finishes with no errors. | Unverified: not run for these docs |
| QS-04 | Testability | A developer runs `npm test` in `TestApp/`. | The two specs in `TestApp/src/app/app.spec.ts` run in Karma. | Unverified: not run for these docs |
| QS-05 | Performance | Browser events in an app trigger change detection in batches. | `eventCoalescing` is set to true in each app.config.ts. | Met on static reading |

## Gaps

- No test covers the two-second timer in Todo-List.
- No test covers the TestApp empty router setup.
- No CI runs the build or the tests on each change.
