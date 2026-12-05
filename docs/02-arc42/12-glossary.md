# 12. Glossary

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short file that records one significant decision. |
| Angular CLI | Command-line tool that creates, serves, builds and tests Angular apps (`ng serve`, `ng build`, `ng test`). |
| `app-root` | The selector of each app's root component. |
| ApplicationConfig | Object that lists the app-wide providers. |
| arc42 | A template for architecture documentation with 12 sections. |
| bootstrapApplication | Angular function that starts an app from a root component and an app config. |
| Bootstrap (CSS) | Front-end CSS framework, version 5.3 in Todo-List. Not the same as `bootstrapApplication`. |
| C4 model | A set of architecture diagrams at four zoom levels (context, container, component, code). |
| Event coalescing | Setting that groups browser events that happen together into one change-detection run. |
| Feature component | A component in a feature folder, for example `TodoComponent`. |
| jQuery | JavaScript library loaded as a global script in Todo-List. |
| Jasmine | The test framework used in the spec files. |
| Karma | The test runner that starts a browser and runs the specs. |
| MADR | Markdown Architectural Decision Records, the ADR format used in `docs/04-adr/`. |
| `MyCompunents` | Folder name in Todo-List. The spelling is as found in the repository. |
| provideRouter | Provider that sets up the router with a route table. |
| provideZoneChangeDetection | Provider that turns on zone.js change detection. |
| Route table | The array of routes that the router uses to pick a component for a URL. |
| RTM | Requirements traceability matrix. |
| Signal | An Angular reactive value. TestApp uses one for its title. |
| Spec | A test file, named with the suffix `.spec.ts`. |
| Standalone component | A component that declares its own imports. No NgModule is needed. |
| Stale note | A root file that describes code that has changed. See [§11](11-risks-and-technical-debt.md). |
| zone.js | Library that tracks asynchronous work so Angular knows when to update the view. |
