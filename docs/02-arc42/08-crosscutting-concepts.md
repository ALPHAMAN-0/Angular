# 8. Crosscutting concepts

These concepts apply across the apps. Concepts that the code does not have are listed as not
applicable.

## Configuration

Each app has one `appConfig` object in its `app.config.ts`. The providers in it apply to the whole
app.

| App | Providers | Source |
|-----|-----------|--------|
| TestApp | Zone change detection with event coalescing, and `provideRouter(routes)` | `TestApp/src/app/app.config.ts` |
| Todo-List | Zone change detection with event coalescing, and `provideRouter(routes)` | `Todo-List/src/app/app.config.ts` |

Application settings are not read from environment variables. Build settings are in
`angular.json` and `tsconfig.json` in each app.

## Routing

Both apps set up the router with `provideRouter(routes)`. Both route tables are empty, so no
page navigation exists yet. Sources: `TestApp/src/app/app.routes.ts`,
`Todo-List/src/app/app.routes.ts`.

## Change detection

Both apps use zone.js. Each `app.config.ts` sets `provideZoneChangeDetection({ eventCoalescing: true })`,
so browser events that happen together run one change-detection pass. The Todo-List timer updates
the title, and zone.js triggers change detection so the view refreshes.

## Error handling

Each `main.ts` ends with a `catch` that logs the start-up error with `console.error`. No other
error handling exists. Both apps make no HTTP calls, so no HTTP error handling is needed.
Todo-List also registers no global error listener: its `app.config.ts` has no
`provideBrowserGlobalErrorListeners`, unlike the TestApp config. Sources: `TestApp/src/main.ts`,
`Todo-List/src/main.ts`.

## Logging

Not applicable beyond the `console.error` call in each `main.ts`. No logging library is used.

## Authentication and authorisation

Not applicable: there is no login, user, role or permission code in either app.

## Persistence

Not applicable: no database, local storage or session storage is used in the current code.

## Validation

Not applicable: there are no forms and no user input handling.

## Internationalisation

Not applicable: text is English and is hard-coded in the templates.

## Styling

- TestApp: component styles in `TestApp/src/app/app.css`, a global stylesheet
  `TestApp/src/styles.css`, and an inline style block in `TestApp/src/app/app.html`.
- Todo-List: Bootstrap 5 global CSS listed in `Todo-List/angular.json`, plus `Todo-List/src/styles.css`
  and component styles. See [ADR-0005](../04-adr/0005-bootstrap-and-jquery-global-scripts.md).

## Security

- Both entry files only bootstrap the app. `TestApp/src/main.ts` and `Todo-List/src/main.ts` load
  no code at run time, and the `src/` folders of both apps contain no `eval`, `atob` or `fetch` call.
- No authentication is implemented. A search of the `src/` folders and both `angular.json` files
  found no read of an environment variable (`process.env`, `import.meta.env`) and no
  `AUTH_API_KEY` reference. This is a name search, not a full secret scan.
- The VS Code task files (`TestApp/.vscode/tasks.json`, `Todo-List/.vscode/tasks.json`) run the
  `start` and `test` scripts on demand. No automatic run option is set.
- The root notes describe older code, and the git history holds earlier versions of files that were
  changed in the 2026-11-01 cleanup commit. See [§11](11-risks-and-technical-debt.md) (R-01, R-02).

## Testing

Jasmine specs run in Karma. Each app has spec files (`*.spec.ts`) next to the code they test.
Coverage is limited to component creation and a few text checks. No test covers the timer or the
empty route tables. See [§10](10-quality-requirements.md).

**Evidence:** `TestApp/src/app/app.config.ts`, `Todo-List/src/app/app.config.ts`,
`TestApp/src/main.ts`, `Todo-List/src/main.ts`, `TestApp/src/app/app.routes.ts`,
`Todo-List/src/app/app.routes.ts`, `TestApp/.vscode/tasks.json`, `Todo-List/.vscode/tasks.json`
