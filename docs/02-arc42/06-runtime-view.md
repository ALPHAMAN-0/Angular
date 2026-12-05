# 6. Runtime view

The scenarios below are the ones that matter most in these apps: start-up, the timed title change
and a unit test run. There is no network call and no user input in either app.

## Scenario 1: TestApp starts

TestApp starts when the browser loads the bundle. The entry point creates the app with its config
and the root component.

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant M as "TestApp entry point"
    participant C as "App config"
    participant A as "Root component App"
    B->>M: load bundle
    M->>C: read appConfig
    M->>A: bootstrapApplication(App, appConfig)
    A-->>B: render welcome page with title TestApp
```

If start-up fails, the `catch` in `TestApp/src/main.ts` logs the error with `console.error`.

**Evidence:** `TestApp/src/main.ts`, `TestApp/src/app/app.config.ts`, `TestApp/src/app/app.ts`,
`TestApp/src/app/app.html`

## Scenario 2: Todo-List greeting changes

The root component starts a two-second timer in its constructor. When the timer fires, it sets
the title to a second, hard-coded value. Zone.js sees the timer and runs change detection, so the
heading updates.

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant M as "Todo-List entry point"
    participant A as "AppComponent"
    participant Z as "zone.js"
    B->>M: load bundle
    M->>A: create AppComponent
    A->>A: constructor sets a timer for 2000 ms
    A->>Z: timer fires and sets the second title value
    Z-->>B: change detection updates the greeting
```

The timer is never cleared (see R-07 in [§11](11-risks-and-technical-debt.md)).

**Evidence:** `Todo-List/src/main.ts`, `Todo-List/src/app/app.component.ts`,
`Todo-List/src/app/app.component.html`

## Scenario 3: unit tests run

A developer runs `npm test` in an app folder. The Angular CLI starts Karma, which opens a
Chrome-based browser and runs the Jasmine specs.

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

Note: this scenario describes the flow from the configuration. These docs did not run it, so
the results are not known here.

**Evidence:** `TestApp/package.json`, `Todo-List/package.json`, `TestApp/angular.json`,
`Todo-List/angular.json`, `TestApp/src/app/app.spec.ts`
