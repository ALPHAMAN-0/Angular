# 10. Quality requirements

The quality categories below are inferred from the code. The repository does not name them. Each
scenario has a related NFR in the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> S["Security"]
    Q --> M["Maintainability"]
    Q --> T["Testability"]
    Q --> P["Performance efficiency"]
    S --> S1["QS-01 No dynamic code in entry points"]
    M --> M1["QS-02 and QS-03 Build with strict TypeScript"]
    T --> T1["QS-04 Specs run in Karma"]
    P --> P1["QS-05 Batched change detection"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response. A measure is used only where the repo
states one. Otherwise the target is not defined.

| ID | Quality | Scenario | Measure | Related requirement | Status |
|----|---------|----------|---------|---------------------|--------|
| QS-01 | Security | A reviewer opens `TestApp/src/main.ts` and finds only the bootstrap call and its `catch`. | Read the file. No `eval`, no `fetch` and no dynamic import. | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Met on static reading |
| QS-02 | Maintainability | A developer runs `npm run build` in `Todo-List/` with strict TypeScript on. | Build finishes with no errors. | NFR-01, NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Unverified: not run for these docs |
| QS-03 | Maintainability | A developer runs `npm run build` in `TestApp/` with strict TypeScript on. | Build finishes with no errors. | NFR-01, NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Unverified: not run for these docs |
| QS-04 | Testability | A developer runs `npm test` in `TestApp/` in a Chrome-based browser. | The two specs in `TestApp/src/app/app.spec.ts` run in Karma. | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Unverified: not run for these docs |
| QS-05 | Performance efficiency | Browser events in an app trigger change detection in batches. | `eventCoalescing` is `true` in each `app.config.ts`. | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Met on static reading |

## Gaps

- No test covers the two-second timer in Todo-List.
- No test covers the empty route tables in either app.
- The Todo-List root spec looks for an `h1` tag, but the template renders an `h2`, so that check is
  expected to fail (not run).
- No CI runs the build or the tests on each change.

**Evidence:** `TestApp/src/main.ts`, `TestApp/tsconfig.json`, `Todo-List/tsconfig.json`,
`TestApp/src/app/app.spec.ts`, `Todo-List/src/app/app.component.spec.ts`,
`TestApp/src/app/app.config.ts`, `Todo-List/src/app/app.config.ts`
