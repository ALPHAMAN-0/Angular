# 5. Building block view

## Level 1: repository

The repository holds two apps and the root notes. Each app is a separate CLI project.

[C4 Level 2: Container](../03-c4-model/02-container.md) shows the same two apps as diagram
boxes, with the people and external systems around them.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| TestApp | Angular 20.3 practice app with a welcome page | `TestApp/` |
| Todo-List | Angular 18.2 practice app with a greeting and a to-do placeholder | `Todo-List/` |
| Root notes | Older notes about the repository. Partly stale (see [§11](11-risks-and-technical-debt.md)). | `ARCHITECTURE.md`, `CLAUDE.md`, `TestApp-Bootstrap.md`, `TestApp-Root.md`, `Todo-List-Bootstrap.md`, `Todo-List-Root.md`, `Todo-List-TodoComponent.md`, `README.md` |

## Level 2: TestApp

[C4 Level 3: Component](../03-c4-model/03-component.md#testapp-container) shows the same parts as
diagram boxes.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry point | Calls `bootstrapApplication(App, appConfig)` and logs a start-up error to the console | `TestApp/src/main.ts` |
| App config | Zone change detection with event coalescing, and `provideRouter` | `TestApp/src/app/app.config.ts` |
| Route table | Empty route list | `TestApp/src/app/app.routes.ts` |
| Root component | Class `App`, selector `app-root`, one signal for the title | `TestApp/src/app/app.ts` |
| Template | Welcome page, Angular links, social links and inline styles | `TestApp/src/app/app.html` |
| Styles | Component styles and global styles | `TestApp/src/app/app.css`, `TestApp/src/styles.css` |
| Spec | Two Jasmine specs for the root component | `TestApp/src/app/app.spec.ts` |

## Level 2: Todo-List

[C4 Level 3: Component](../03-c4-model/03-component.md#todo-list-container) shows the same parts
as diagram boxes.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry point | Calls `bootstrapApplication(AppComponent, appConfig)` and logs a start-up error to the console | `Todo-List/src/main.ts` |
| App config | Zone change detection with event coalescing, and `provideRouter` | `Todo-List/src/app/app.config.ts` |
| Route table | Empty route list | `Todo-List/src/app/app.routes.ts` |
| Root component | Class `AppComponent`. Its constructor sets a two-second timer that changes the title. | `Todo-List/src/app/app.component.ts` |
| Template | Heading and a line with the title and the name | `Todo-List/src/app/app.component.html` |
| Feature component | Class `TodoComponent`, selector `app-todo`, placeholder text | `Todo-List/src/app/MyCompunents/todo/todo.component.ts`, `todo.component.html` |
| Styles | Global Bootstrap CSS (from `angular.json`), global styles, component styles | `Todo-List/src/styles.css`, `Todo-List/src/app/app.component.css`, `Todo-List/src/app/MyCompunents/todo/todo.component.css` |
| Specs | Root and feature component specs | `Todo-List/src/app/app.component.spec.ts`, `Todo-List/src/app/MyCompunents/todo/todo.component.spec.ts` |

The root component does not import `TodoComponent`, and the feature template uses the tag
`app-todos`, which matches no component. So the feature is not shown (see R-04 in
[§11](11-risks-and-technical-debt.md)).

## Important interfaces

There are no interfaces between the two apps, and none inside an app beyond the Angular
providers and the route list. The apps share no code.

**Evidence:** `TestApp/src/main.ts`, `TestApp/src/app/app.ts`, `TestApp/src/app/app.config.ts`,
`Todo-List/src/main.ts`, `Todo-List/src/app/app.component.ts`,
`Todo-List/src/app/MyCompunents/todo/todo.component.ts`, `Todo-List/angular.json`
