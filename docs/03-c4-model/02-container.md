# C4 Level 2: Container, Angular Practice Apps

This diagram zooms into the system. It shows the two apps, which are separate Angular CLI
projects with their own dependencies, and how people reach them. It is for technical people.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]"])
    visitor(["<b>Visitor</b><br/>[Person]"])
    npm["<b>npm registry</b><br/>[External System]"]
    docs["<b>Angular documentation and social sites</b><br/>[External System]"]

    subgraph boundary ["Angular Practice Apps [Software System]"]
        testapp["<b>TestApp</b><br/>[Container: Angular 20.3 single-page app]<br/>Shows a welcome page with links to Angular docs"]
        todo["<b>Todo-List</b><br/>[Container: Angular 18.2 single-page app]<br/>Shows a timed greeting and a to-do placeholder"]
    end

    dev -->|"Installs packages from<br/>[HTTPS, npm]"| npm
    dev -->|"Runs ng serve, build and test in<br/>[Angular CLI, npm scripts]"| testapp
    dev -->|"Runs ng serve, build and test in<br/>[Angular CLI, npm scripts]"| todo
    visitor -->|"Opens the welcome page<br/>[HTTP, browser]"| testapp
    visitor -->|"Opens the greeting page<br/>[HTTP, browser]"| todo
    visitor -->|"Follows links to<br/>[HTTPS, browser]"| docs

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev,visitor c4person
    class testapp,todo c4container
    class npm,docs c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| TestApp | Container (single-page app) | Angular 20.3, TypeScript 5.9, zone.js | Welcome page with a title signal and links to Angular and social sites |
| Todo-List | Container (single-page app) | Angular 18.2, TypeScript 5.5, zone.js, Bootstrap 5.3, jQuery 3.7 | Greeting whose title changes after two seconds, and a to-do placeholder component that is not yet shown |
| Developer | Person | Not applicable | Runs the apps and tests |
| Visitor | Person | Web browser | Uses the apps |
| npm registry | External system | npm | Package source |
| Angular documentation and social sites | External system | Web pages | Link targets only |

Neither app has a data store. Neither app has a server container: the Angular CLI dev server
and the built static files are the only ways the apps are served (inferred from the
`start` and `build` scripts).

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | npm registry | Installs packages | HTTPS, npm |
| Developer | TestApp | Runs `ng serve`, `ng build`, `ng test` | Angular CLI |
| Developer | Todo-List | Runs `ng serve`, `ng build`, `ng test` | Angular CLI |
| Visitor | TestApp | Views the welcome page on the dev server | HTTP, browser |
| Visitor | Todo-List | Views the greeting page on the dev server | HTTP, browser |
| Visitor | Angular documentation and social sites | Follows hyperlinks | HTTPS, browser |

The two containers do not call each other, and they share no code.

**Evidence:** `TestApp/package.json`, `Todo-List/package.json`, `TestApp/angular.json`,
`Todo-List/angular.json`, `TestApp/src/app/app.html`, `Todo-List/src/app/app.component.html`
