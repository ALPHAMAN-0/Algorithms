# C4 model: architecture diagrams

**Last updated:** 2026-12-06 (commit `197216c`)

The [C4 model](https://c4model.com) shows a software architecture as a set of maps at different zoom levels, like a map service: first the whole, then the parts, then the parts of the parts. These pages are the single source of the diagrams. The [arc42 sections](../02-arc42/README.md) link here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The system as one box, its users and the external systems it talks to. | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable parts (program groups, the test harness, the editor tasks) and how they relate. | Technical people |
| 3 | [03-component.md](03-component.md) | The main parts inside the Problem Set 1 Programs and the Test Harness. | Developers |
| 4 | [04-code.md](04-code.md) | Not applicable: the code has no domain model. | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the programs are compiled and run: the developer machine. | Developers |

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

There is no data store in this system: the programs keep their data in memory and in files that they do not write.

## Notation rules

1. **Every element** shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. **Every arrow** has a direction and a label: what it does, and the protocol or technology.
3. **Every diagram** has a heading that names its level and scope.
4. **At most about 15 to 20 elements** per diagram. Larger systems are split by area.
5. **Same names everywhere**: in all levels, in arc42, in the ADRs and in the RTM. The names are listed below.
6. **Only what exists.** Every element and arrow comes from code, configuration or the README. A platform behaviour that the code relies on is marked `(inferred)`.

## Names used in these pages

| Kind | Name | Meaning |
|------|------|---------|
| Person | Learner | Runs the programs and types the input. |
| Person | Maintainer | Writes, builds and tests the code. |
| Software system | Algorithms Exercises | The repository as one system. |
| Container | Problem Set 1 Programs | The LCS, BFS and DFS programs in `Problem Set 1/`. |
| Container | SUM Algorithms Programs | The prefix sum, suffix sum and Kadane programs in `SUM Algorithms/`. |
| Container | Test Harness | `tests/algorithms_tests.cpp`. |
| Container | Editor Build Tasks | The VS Code task and launch settings in `.vscode/`. |
| Component | LCS Solver, Graph Input Checks, BFS Distance Calculator, DFS Edge Classifier, Array Queue, Array Stack, Graph Store | Parts of the Problem Set 1 Programs. |
| Component | Source Includes, Function Checks, Console Runner | Parts of the Test Harness. |
| External system | C++ Compiler | clang++ or g++. |
| External system | VS Code | The editor that runs the build tasks. |

**Evidence:** `Problem Set 1/Problem 1.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/Kadans.cpp`, `tests/algorithms_tests.cpp`, `.vscode/tasks.json`
