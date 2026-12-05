# C4 Level 1: System context, Angular Practice Apps

This diagram shows the repository as one system, the people who use it and the external systems
it touches. It is for everyone. The system has no server and no database: both apps run in the
browser.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]<br/>Runs, tests and changes the apps"])
    visitor(["<b>Visitor</b><br/>[Person]<br/>Opens the apps in a web browser"])
    sys["<b>Angular Practice Apps</b><br/>[Software System]<br/>Two standalone Angular apps for learning Angular"]
    npm["<b>npm registry</b><br/>[External System]<br/>Supplies the packages listed in the lock files"]
    docs["<b>Angular documentation and social sites</b><br/>[External System]<br/>Pages that the TestApp welcome page links to"]

    dev -->|"Installs packages from<br/>[HTTPS, npm]"| npm
    dev -->|"Runs ng serve, ng build and ng test on<br/>[npm scripts, Angular CLI]"| sys
    visitor -->|"Views the pages of<br/>[HTTP, browser]"| sys
    visitor -->|"Follows links to<br/>[HTTPS, browser]"| docs

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev,visitor c4person
    class sys c4system
    class npm,docs c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer | Person | Not applicable | Installs packages, runs the CLI commands, changes the code and the docs |
| Visitor | Person | Web browser | Opens the running apps and follows the links on them |
| Angular Practice Apps | Software system | Angular 20.3 and Angular 18.2, TypeScript | Two practice apps: a welcome page and a greeting with a to-do placeholder |
| npm registry | External system | npm | Supplies the packages in `TestApp/package-lock.json` and `Todo-List/package-lock.json` |
| Angular documentation and social sites | External system | Web pages | Pages linked from `TestApp/src/app/app.html`. The apps make no requests to them. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | npm registry | Installs packages | HTTPS, npm |
| Developer | Angular Practice Apps | Runs `ng serve`, `ng build` and `ng test` in each app folder | npm scripts, Angular CLI |
| Visitor | Angular Practice Apps | Views the pages | HTTP, browser |
| Visitor | Angular documentation and social sites | Follows hyperlinks (opened in a new tab) | HTTPS, browser |

The apps make no HTTP calls of their own. No backend, database or sign-in provider is used
(see [arc42 section 3](../02-arc42/03-context-and-scope.md)).

**Evidence:** `TestApp/src/app/app.html`, `TestApp/package.json`, `Todo-List/package.json`,
`TestApp/README.md`, `Todo-List/README.md`
