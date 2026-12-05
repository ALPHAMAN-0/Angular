# C4 Level 3: Component, Angular Practice Apps

This page zooms into each container. Both apps have the same small start-up structure: an entry
point, an app config, a route table and a root component. Todo-List also has a feature
component that is not yet wired in. It is for developers.

## TestApp container

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    docs["<b>Angular documentation and social sites</b><br/>[External System]"]

    subgraph testBoundary ["TestApp [Container: Angular 20.3]"]
        entry["<b>Entry point</b><br/>[Component: main.ts]<br/>Starts the app with bootstrapApplication"]
        config["<b>App config</b><br/>[Component: app.config.ts]<br/>Zone change detection and router providers"]
        routes["<b>Route table</b><br/>[Component: app.routes.ts]<br/>Empty list of routes"]
        root["<b>Root component</b><br/>[Component: app.ts, app.html, app.css]<br/>Welcome page with title signal and links"]
    end

    visitor -->|"Opens the page<br/>[HTTP, browser]"| root
    visitor -->|"Follows links to<br/>[HTTPS]"| docs
    entry -->|"Reads providers from<br/>[TypeScript import]"| config
    entry -->|"Starts the app with<br/>[bootstrapApplication]"| root
    config -->|"Registers the routes with<br/>[provideRouter]"| routes
    root -->|"Shows the matched route through<br/>[RouterOutlet]"| routes

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class visitor c4person
    class docs c4external
    class entry,config,routes,root c4component
    style testBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Entry point | Component (file) | `TestApp/src/main.ts` | Calls `bootstrapApplication(App, appConfig)` and logs a start-up error to the console |
| App config | Component (file) | `TestApp/src/app/app.config.ts` | Provides zone change detection with event coalescing and the router |
| Route table | Component (file) | `TestApp/src/app/app.routes.ts` | Holds the route list, which is empty |
| Root component | Component (files) | `TestApp/src/app/app.ts`, `app.html`, `app.css` | Class `App`, selector `app-root`. Renders the welcome page and the links. Holds one title signal. |

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Entry point | App config | Reads the app-wide providers | TypeScript import |
| Entry point | Root component | Starts the app | `bootstrapApplication` |
| App config | Route table | Registers the routes | `provideRouter` |
| Root component | Route table | Shows the matched route | `RouterOutlet` |

## Todo-List container

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])

    subgraph todoBoundary ["Todo-List [Container: Angular 18.2]"]
        entry["<b>Entry point</b><br/>[Component: main.ts]<br/>Starts the app with bootstrapApplication"]
        config["<b>App config</b><br/>[Component: app.config.ts]<br/>Zone change detection and router providers"]
        routes["<b>Route table</b><br/>[Component: app.routes.ts]<br/>Empty list of routes"]
        root["<b>Root component</b><br/>[Component: AppComponent]<br/>Greeting whose title changes after two seconds"]
        todo["<b>Todo component</b><br/>[Component: TodoComponent]<br/>Placeholder text, not shown on the page"]
    end

    visitor -->|"Opens the page<br/>[HTTP, browser]"| root
    entry -->|"Reads providers from<br/>[TypeScript import]"| config
    entry -->|"Starts the app with<br/>[bootstrapApplication]"| root
    config -->|"Registers the routes with<br/>[provideRouter]"| routes
    root -.->|"Not imported or used in the root template (inferred from code)"| todo

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class visitor c4person
    class entry,config,routes,root,todo c4component
    style todoBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Entry point | Component (file) | `Todo-List/src/main.ts` | Calls `bootstrapApplication(AppComponent, appConfig)` and logs a start-up error to the console |
| App config | Component (file) | `Todo-List/src/app/app.config.ts` | Provides zone change detection with event coalescing and the router |
| Route table | Component (file) | `Todo-List/src/app/app.routes.ts` | Holds the route list, which is empty |
| Root component | Component (files) | `Todo-List/src/app/app.component.ts`, `app.component.html` | Class `AppComponent`, selector `app-root`. Shows a heading and a line with the title and the name. Its constructor sets a two-second timer that changes the title. |
| Todo component | Component (files) | `Todo-List/src/app/MyCompunents/todo/todo.component.ts`, `todo.component.html` | Selector `app-todo`. Shows placeholder text and an `app-todos` tag. Not used by any template. |

The root component imports only `RouterOutlet`. The todo component is not imported, and its
template uses a tag (`app-todos`) that matches no registered component. So the feature is not
shown. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md) (R-04).

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Entry point | App config | Reads the app-wide providers | TypeScript import |
| Entry point | Root component | Starts the app | `bootstrapApplication` |
| App config | Route table | Registers the routes | `provideRouter` |
| Root component | Todo component | Not wired in today | Not applicable (no import) |

**Evidence:** `TestApp/src/main.ts`, `TestApp/src/app/app.config.ts`, `TestApp/src/app/app.routes.ts`,
`TestApp/src/app/app.ts`, `TestApp/src/app/app.html`, `Todo-List/src/main.ts`,
`Todo-List/src/app/app.config.ts`, `Todo-List/src/app/app.routes.ts`,
`Todo-List/src/app/app.component.ts`, `Todo-List/src/app/app.component.html`,
`Todo-List/src/app/MyCompunents/todo/todo.component.ts`,
`Todo-List/src/app/MyCompunents/todo/todo.component.html`
