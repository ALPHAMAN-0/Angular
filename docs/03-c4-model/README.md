# C4 model

The C4 model shows the architecture as a set of maps at different zoom levels, from the whole
system down to its code. These pages are the single source of the diagrams. arc42 links here
instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The repository as one system, its users and the external systems it touches | Everyone |
| 2 | [Container](02-container.md) | The two Angular apps, which run in the browser, and how people reach them | Technical people |
| 3 | [Component](03-component.md) | The main parts inside each app: entry point, config, routes, components | Developers |
| 4 | [Code](04-code.md) | Classes or entities of one component, only where it helps | Developers (not applicable here) |
| + | [Deployment](05-deployment.md) | Where the apps run on a developer machine | Developers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Legend: blue person = a role; dark blue box = this system; mid blue = a container (a separately
running or served part); light blue = a component inside a container; grey = an external system.
Arrows point in the direction of the request or the action, and each carries a label.

## Notation rules

1. Every element shows its name, its type in brackets, its technology (containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or tool.
3. Every diagram has a heading that names its level and scope.
4. At most about 15 to 20 elements per diagram.
5. The same names are used in all levels, in arc42, in the ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code or configuration.

Container names used everywhere: **Angular Practice Apps** (system), **TestApp** and
**Todo-List** (containers), **Developer** and **Visitor** (people), **npm registry**,
**Angular documentation and social sites** (external systems).

**Evidence:** `TestApp/src/main.ts`, `Todo-List/src/main.ts`, `TestApp/src/app/app.html`,
`Todo-List/src/app/app.component.html`, `TestApp/package.json`, `Todo-List/package.json`
