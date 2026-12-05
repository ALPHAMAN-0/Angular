# 6. Runtime view

## Scenario 1: TestApp starts

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant M as "TestApp main ts"
    participant C as "app config ts"
    participant A as "App component"
    B->>M: load bundle
    M->>C: read appConfig
    M->>A: bootstrapApplication(App, appConfig)
    A-->>B: render welcome page with title TestApp
```

If bootstrap fails, the `catch` in `TestApp/src/main.ts` logs the error to the console.

## Scenario 2: Todo-List greeting changes

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant M as "Todo-List main ts"
    participant A as "AppComponent"
    participant Z as "zone js"
    B->>M: load bundle
    M->>A: create AppComponent
    A->>A: constructor sets timer for 2000 ms
    A->>Z: timer fires, title changes to second value
    Z-->>B: change detection updates the h2 greeting
```

The second title value is a hard-coded string in `Todo-List/src/app/app.component.ts`. The timer is never cleared. See [section 11](11-risks-and-technical-debt.md).

## Scenario 3: unit tests run

```mermaid
sequenceDiagram
    participant D as "Developer"
    participant N as "npm test"
    participant K as "Karma"
    participant H as "Chrome browser"
    participant J as "Jasmine specs"
    D->>N: run npm test in an app folder
    N->>K: start ng test
    K->>H: open test page
    H->>J: run spec files
    J-->>D: report pass or fail in the terminal
```

Note: these scenarios describe the flow from the code. The repository does not show that a run was made.
