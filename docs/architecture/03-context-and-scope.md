# 3. Context and scope

## Business context

| Partner | Exchange |
|---------|----------|
| Developer or learner | Runs the apps locally, reads the code, runs the tests |
| Browser user | Opens the running app on a local dev server or a built copy |
| Linked websites | The TestApp welcome page links to angular.dev pages and to social pages |

## Technical context

```mermaid
flowchart LR
    Dev["Developer"] -->|"runs npm start and npm test"| Apps["Angular apps in this repository"]
    Dev -->|"installs packages with npm"| Npm["npm registry"]
    Apps -->|"served to"| Browser["Web browser"]
    Browser -->|"opens links to"| Ext["angular.dev and social pages"]
```

| Interface | Direction | Details | Source |
|-----------|-----------|---------|--------|
| Dev server | Developer to app | `ng serve` on port 4200 (from the README) | `TestApp/README.md`, `Todo-List/README.md` |
| npm registry | Developer to registry | Package installs. Lock files pin versions. | `TestApp/package-lock.json`, `Todo-List/package-lock.json` |
| Browser | App to browser | Single page app, no server calls | `TestApp/src/main.ts`, `Todo-List/src/main.ts` |
| External links | App to websites | Hyperlinks only. The apps make no HTTP calls. | `TestApp/src/app/app.html` |

Not applicable: no backend API, no database and no authentication provider are used.
