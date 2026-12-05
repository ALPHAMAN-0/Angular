# C4 Deployment: local development and build

The repository is not deployed anywhere. No Dockerfile, CI workflow, hosting file or cloud
configuration is present (see [arc42 section 7](../02-arc42/07-deployment-view.md)). This diagram
shows how the apps run on a developer machine. Production hosting is unknown.

```mermaid
flowchart TB
    subgraph devMachine ["Developer machine [Deployment node: workstation with Node.js, npm and a Chrome-based browser]"]
        cli["<b>Angular CLI dev server</b><br/>[Container: ng serve]<br/>Serves one app at a time on port 4200"]
        testI["<b>TestApp</b><br/>[Container: Angular 20.3 single-page app]"]
        todoI["<b>Todo-List</b><br/>[Container: Angular 18.2 single-page app]"]
        browser["<b>Web browser</b><br/>[Deployment node: browser]<br/>Opens http://localhost:4200/"]
        artifact["<b>Build output</b><br/>[Artifact: dist/ folder]<br/>Static files from ng build"]
    end

    cli -->|"Serves the built pages of<br/>[in-memory build]"| testI
    cli -->|"Serves the built pages of<br/>[in-memory build]"| todoI
    browser -->|"Requests pages from<br/>[HTTP, port 4200]"| cli
    testI -->|"Is compiled into<br/>[ng build]"| artifact
    todoI -->|"Is compiled into<br/>[ng build, dist/todo-list]"| artifact

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class cli,testI,todoI c4container
    class artifact c4artifact
    style devMachine fill:none,stroke:#444444
```

Legend addition: the dashed white box is a build artifact (static files written by `ng build`).

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | Node.js, npm, Chrome-based browser (for Karma) | Runs the CLI commands and the browser |
| Angular CLI dev server | Container | `ng serve` (`start` script) | Serves one app on `http://localhost:4200/` |
| Web browser | Deployment node | Any modern browser | Shows the app |
| Build output | Artifact | `dist/` folder | Static output of `npm run build`. `Todo-List` writes to `dist/todo-list` (set in `Todo-List/angular.json`). `TestApp` sets no output path, so the CLI default applies (inferred). |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Angular CLI dev server | TestApp | Serves the app while it runs | In-memory build |
| Angular CLI dev server | Todo-List | Serves the app while it runs | In-memory build |
| Web browser | Angular CLI dev server | Requests the page | HTTP, port 4200 |
| TestApp | Build output | Compiled into static files | `npm run build` |
| Todo-List | Build output | Compiled into static files | `npm run build` |

Both apps use port 4200 by default, so run one dev server at a time.

**Evidence:** `TestApp/README.md`, `Todo-List/README.md`, `TestApp/package.json`,
`Todo-List/package.json`, `Todo-List/angular.json`, `TestApp/angular.json`
