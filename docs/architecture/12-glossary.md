# 12. Glossary

| Term | Meaning in these docs |
|------|-----------------------|
| Angular CLI | Command-line tool that creates, serves, builds and tests Angular apps (`ng serve`, `ng build`, `ng test`) |
| Standalone component | Component that declares its own imports. No NgModule is needed. |
| bootstrapApplication | Angular function that starts an app from a root component and an app config |
| ApplicationConfig | Object that lists app-wide providers |
| provideRouter | Provider that sets up the router with a route table |
| provideZoneChangeDetection | Provider that turns on zone.js change detection |
| Event coalescing | Setting that groups browser events into one change-detection run |
| zone.js | Library that tracks asynchronous work so Angular knows when to update the view |
| Signal | Angular reactive value. TestApp uses one for its title. |
| Karma | Test runner that starts a browser and runs the specs |
| Jasmine | Test framework used in the spec files (ending in .spec.ts) |
| Spec | A test file, named with the suffix .spec.ts |
| Bootstrap (CSS) | Front-end CSS framework, version 5.3 in Todo-List. Not the same as `bootstrapApplication`. |
| jQuery | JavaScript library loaded as a global script in Todo-List |
| ADR | Architecture Decision Record |
| arc42 | Template for architecture documentation with 12 sections |
| RTM | Requirements traceability matrix |
| Feature component | Component under a feature folder, for example `TodoComponent` |
| MyCompunents | Folder name in Todo-List. The spelling is as found in the repository. |
| Route table | Array of routes that the router uses to pick a component for a URL |
| Stale note | A root file that describes code that has changed. See [section 11](11-risks-and-technical-debt.md). |
