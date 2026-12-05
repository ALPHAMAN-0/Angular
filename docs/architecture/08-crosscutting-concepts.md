# 8. Crosscutting concepts

## Configuration

Each app has one `appConfig` object in its app.config.ts. Providers set here apply to the whole app.

| App | Providers | Source |
|-----|-----------|--------|
| TestApp | Zone change detection with event coalescing, and `provideRouter` | `TestApp/src/app/app.config.ts` |
| Todo-List | Global error listeners, zone change detection with event coalescing, and `provideRouter` | `Todo-List/src/app/app.config.ts` |

## Routing

Both apps set up the router with `provideRouter(routes)`. Both route tables are empty. No page navigation exists yet. See `TestApp/src/app/app.routes.ts` and `Todo-List/src/app/app.routes.ts`.

## Change detection

Both apps use zone.js with event coalescing. The flag is set in each app.config.ts. The Todo-List timer updates the title and relies on this change detection to refresh the view.

## Error handling

Each main.ts ends with a catch that logs the error with `console.error`. No other error handling exists. No HTTP calls are made, so no HTTP error handling is needed.

## Logging

Not applicable beyond `console.error` in the two main.ts files. No logging library is used.

## Authentication and authorisation

Not applicable: no login, user or permission code exists in either app.

## Persistence

Not applicable: no database, local storage or session storage use exists in the current code.

## Validation

Not applicable: no forms or user input handling exist.

## Internationalisation

Not applicable: text is in English and is hard-coded in templates.

## Styling

- TestApp: component styles in `TestApp/src/app/app.css`, a global stylesheet, and an inline style block in `TestApp/src/app/app.html`.
- Todo-List: Bootstrap 5 global CSS, listed in `Todo-List/angular.json`, plus component styles. See [ADR-0005](../adr/0005-bootstrap-and-jquery-global-scripts.md).

## Security

- Both entry files only bootstrap the app. The current `TestApp/src/main.ts` has no dynamic code loading.
- The root notes describe a loader that was removed from `TestApp/src/main.ts` (commit "fix: remove injected malware", 2026-11-01, as reported by the reviewer). Those notes are stale. See [section 11](11-risks-and-technical-debt.md).

## Testing

Jasmine specs run in Karma. Each app has spec files (ending in .spec.ts) next to the code they test. Coverage is limited to component creation and a few text checks. See [section 10](10-quality-requirements.md).
