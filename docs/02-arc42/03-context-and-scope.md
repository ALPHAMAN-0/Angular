# 3. Context and scope

The system is the pair of practice apps. Inside the scope: the two Angular apps and their build,
test and run commands. Outside the scope: npm, the browser, and the sites that the welcome page
links to.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Developer | Commands (`npm start`, `npm run build`, `npm test`) and code changes | A dev server, a build output, test results in the terminal |
| Visitor | Browser requests to the dev server or a served build | The welcome page or the greeting page |
| Angular documentation and social sites | Nothing. They are link targets only. | Nothing from the apps |

## Technical context

| Interface | Protocol / format | Channel | Source |
|-----------|-------------------|---------|--------|
| Dev server | HTTP, port 4200 | Browser to `ng serve` on `http://localhost:4200/` | `TestApp/README.md`, `Todo-List/README.md` |
| npm registry | HTTPS, npm packages | Developer to registry during install. Lock files pin the versions. | `TestApp/package-lock.json`, `Todo-List/package-lock.json` |
| Browser | Single-page app, no server calls | The bundle runs in the browser | `TestApp/src/main.ts`, `Todo-List/src/main.ts` |
| External links | Hyperlinks (HTTPS) | Opened in a new tab by the visitor. The apps make no request to them. | `TestApp/src/app/app.html` |

No environment variable is read by the current code. Not applicable: no backend API, no database
and no authentication provider are used.

## Diagram

[C4 Level 1: System context](../03-c4-model/01-system-context.md) and
[C4 Level 2: Container](../03-c4-model/02-container.md) show the same context as diagrams.

## Scope

- **Inside:** `TestApp/`, `Todo-List/`, and the root docs and notes.
- **Outside:** npm packages, the browser, the Angular documentation site and the social sites
  linked from the welcome page, and any hosting (none is configured).

**Evidence:** `TestApp/src/app/app.html`, `TestApp/README.md`, `Todo-List/README.md`,
`TestApp/src/main.ts`, `Todo-List/src/main.ts`
