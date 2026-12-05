# 5. Building block view

## Level 1: repository

```mermaid
flowchart TD
    Repo["Angular repository"] --> TA["TestApp Angular 20 app"]
    Repo --> TL["Todo-List Angular 18 app"]
    Repo --> Notes["Root notes and CLAUDE md"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| TestApp | Angular 20 practice app with a welcome page | `TestApp/` |
| Todo-List | Angular 18 practice app with a greeting and a to-do placeholder | `Todo-List/` |
| Root notes | Older notes about the repository. Partly stale (see section 11). | `ARCHITECTURE.md`, `CLAUDE.md`, `TestApp-Bootstrap.md`, `README.md` |

## Level 2: TestApp

```mermaid
flowchart TD
    Main["main ts entry"] --> Config["app config ts"]
    Main --> Root["App component in app ts"]
    Config --> Routes["app routes ts"]
    Root --> Tpl["app html template"]
    Root --> Css["app css styles"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry | Calls `bootstrapApplication(App, appConfig)` and logs any start-up error | `TestApp/src/main.ts` |
| App config | Zone change detection with event coalescing, and the router | `TestApp/src/app/app.config.ts` |
| Routes | Empty route table | `TestApp/src/app/app.routes.ts` |
| Root component | Class `App`, selector `app-root`, one signal for the title | `TestApp/src/app/app.ts` |
| Template | Welcome page, Angular links and social links, inline styles | `TestApp/src/app/app.html` |
| Styles | Component styles (empty file) and global styles | `TestApp/src/app/app.css`, `TestApp/src/styles.css` |
| Spec | Two Jasmine specs for the root component | `TestApp/src/app/app.spec.ts` |

## Level 2: Todo-List

```mermaid
flowchart TD
    Main["main ts entry"] --> Config["app config ts"]
    Main --> Root["AppComponent"]
    Config --> Routes["app routes ts"]
    Root --> Tpl["app component html"]
    Root -.->|"not imported today"| Todo["TodoComponent"]
    Todo --> TodoTpl["todo component html"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry | Calls `bootstrapApplication(AppComponent, appConfig)` and logs any start-up error | `Todo-List/src/main.ts` |
| App config | Zone change detection with event coalescing, and the router | `Todo-List/src/app/app.config.ts` |
| Routes | Empty route table | `Todo-List/src/app/app.routes.ts` |
| Root component | Class `AppComponent`. Its title changes after two seconds. | `Todo-List/src/app/app.component.ts` |
| Template | Greeting with the title and the name | `Todo-List/src/app/app.component.html` |
| Feature component | Class `TodoComponent`, selector `app-todo`, placeholder text | `Todo-List/src/app/MyCompunents/todo/todo.component.ts` |
| Feature template | Placeholder text and a `app-todos` tag that matches no component | `Todo-List/src/app/MyCompunents/todo/todo.component.html` |
| Spec | Root and feature component specs | `Todo-List/src/app/app.component.spec.ts`, `Todo-List/src/app/MyCompunents/todo/todo.component.spec.ts` |

The root component does not import `TodoComponent`. The feature template uses a tag name that matches no registered component. See [section 11](11-risks-and-technical-debt.md).

## Exercise groups

The repository is a collection of exercises, so the groups are listed here:

- **TestApp exercise group**: standalone root component, router setup, welcome page, unit test.
- **Todo-List exercise group**: timed greeting, Bootstrap styling, feature component placeholder, unit tests.
