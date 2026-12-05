# 4. Solution strategy

Each choice below links to the ADR that explains it.

| Area | Choice | Why (short) | Record |
|------|--------|-------------|--------|
| Repository layout | Two independent Angular CLI projects, no shared workspace | Each app can move to its own Angular version | [ADR-0002](../adr/0002-two-independent-angular-cli-projects.md) |
| Component model | Standalone components started with `bootstrapApplication` | No NgModule files to maintain | [ADR-0003](../adr/0003-standalone-components-with-bootstrap-application.md) |
| Testing | Karma runner with Jasmine specs, from the Angular CLI | Default CLI test setup | [ADR-0004](../adr/0004-karma-jasmine-test-runner.md) |
| Styling in Todo-List | Bootstrap 5 CSS and JavaScript, and jQuery, as global scripts | Ready-made layout classes with no extra Angular library | [ADR-0005](../adr/0005-bootstrap-and-jquery-global-scripts.md) |
| Change detection | zone.js with event coalescing | Angular default for the CLI version in use (inferred) | See [section 8](08-crosscutting-concepts.md) |
| Routing | `provideRouter` with an empty route table in both apps | Router is ready for future pages | See [section 8](08-crosscutting-concepts.md) |

The apps do not use a state library, a backend or a database. Nothing in the code calls for one.
