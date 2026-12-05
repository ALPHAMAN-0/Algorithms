# C4 Level 3: Component, Problem Set 1 Programs and Test Harness

Two containers have enough internal structure for a component diagram: the Problem Set 1 Programs and the Test Harness. The SUM Algorithms Programs are not shown at this level: each file holds one algorithm and a demonstration `main()`, so a component view would only repeat the code.

## Problem Set 1 Programs

This diagram is for developers. The LCS Solver is separate from the graph programs and shares no code with them. The graph programs share the same design, but each file holds its own copy of the code.

```mermaid
flowchart TB
    subgraph ps1Boundary ["Problem Set 1 Programs [Container]"]
        lcs["<b>LCS Solver</b><br/>[Component: C++ function lcs]<br/>Fills the DP table and walks back to one LCS"]
        checks["<b>Graph Input Checks</b><br/>[Component: main of Problem 2 and Problem 3]<br/>Reads the graph and refuses input that does not fit"]
        bfs["<b>BFS Distance Calculator</b><br/>[Component: C++ function bfs]<br/>Shortest distances in edges from the source"]
        dfs["<b>DFS Edge Classifier</b><br/>[Component: C++ functions dfs and dfsVisit]<br/>Labels each edge TE, BE, FE or CE"]
        queue["<b>Array Queue</b><br/>[Component: global array bfsQueue]<br/>Holds the vertices waiting in BFS"]
        stack["<b>Array Stack</b><br/>[Component: global array dfsStack]<br/>Holds the path of the DFS"]
        graph["<b>Graph Store</b><br/>[Component: global arrays adj and adjSize]<br/>Neighbours of each vertex"]
    end

    checks -->|"Calls with the source vertex<br/>[function call]"| bfs
    checks -->|"Calls with the vertex count<br/>[function call]"| dfs
    checks -->|"Adds each edge using<br/>[addEdge]"| graph
    bfs -->|"Adds and removes vertices using<br/>[enqueue and dequeue]"| queue
    bfs -->|"Reads the neighbours from<br/>[array access]"| graph
    dfs -->|"Adds and removes vertices using<br/>[push and pop]"| stack
    dfs -->|"Reads the neighbours from<br/>[array access]"| graph

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class lcs,checks,bfs,dfs,queue,stack,graph c4component
    style ps1Boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| LCS Solver | Component | C++ function `lcs` in `Problem Set 1/Problem 1.cpp` | Fills the DP table of size (m+1) by (n+1), then walks back to one LCS. |
| Graph Input Checks | Component | `main` of `Problem Set 1/Problem 2.cpp` and `Problem Set 1/Problem 3.cpp` | Reads the graph, checks it against the array sizes, and calls the graph function. |
| BFS Distance Calculator | Component | C++ function `bfs` in `Problem Set 1/Problem 2.cpp` | Computes the shortest distance in edges from the source. |
| DFS Edge Classifier | Component | C++ functions `dfs` and `dfsVisit` in `Problem Set 1/Problem 3.cpp` | Labels each edge as TE, BE, FE or CE, and names the cycle-creating edge. |
| Array Queue | Component | Global `int` array `bfsQueue` (1000 slots) | Holds the vertices waiting in BFS. Written in the code, not a standard container. |
| Array Stack | Component | Global `int` array `dfsStack` (1000 slots) | Holds the path of the DFS. Written in the code, not a standard container. |
| Graph Store | Component | Global arrays `adj` and `adjSize` | Holds the neighbours of each vertex (100 by 100 slots). |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Graph Input Checks | BFS Distance Calculator | Starts BFS from the source vertex | Function call |
| Graph Input Checks | DFS Edge Classifier | Starts DFS from vertex 1 to the vertex count | Function call |
| Graph Input Checks | Graph Store | Adds each edge | `addEdge` |
| BFS Distance Calculator | Array Queue | Adds and removes vertices | `enqueue` and `dequeue` |
| BFS Distance Calculator | Graph Store | Reads the neighbours | Array access |
| DFS Edge Classifier | Array Stack | Adds and removes vertices | `push` and `pop` |
| DFS Edge Classifier | Graph Store | Reads the neighbours | Array access |

The LCS Solver has no relationship with the other components. Its `main` reads two strings and calls `lcs` directly.

**Evidence:** `Problem Set 1/Problem 1.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`

## Test Harness

The harness is for developers. It includes the six programs without changing them, and it checks their results in two ways: by calling functions, and by running the `main` of each program with its input and output redirected.

```mermaid
flowchart TB
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    subgraph harnessBoundary ["Test Harness [Container]"]
        includes["<b>Source Includes</b><br/>[Component: C++ include inside namespaces]<br/>Includes each program with its main renamed"]
        fchecks["<b>Function Checks</b><br/>[Component: CHECK macro and test functions]<br/>Compares results with expected values"]
        runner["<b>Console Runner</b><br/>[Component: runProgram helper]<br/>Redirects cin and cout to strings"]
    end
    ps1["<b>Problem Set 1 Programs</b><br/>[Container: C++17 console programs]"]
    sum["<b>SUM Algorithms Programs</b><br/>[Container: C++17 console programs]"]

    maintainer -->|"Builds and runs using<br/>[g++ command line]"| fchecks
    fchecks -->|"Calls the functions in<br/>[C++ calls]"| includes
    fchecks -->|"Runs the programs through<br/>[function call]"| runner
    runner -->|"Calls the renamed main of<br/>[C++ calls]"| includes
    includes -->|"Includes the source files of<br/>[C++ include]"| ps1
    includes -->|"Includes the source files of<br/>[C++ include]"| sum

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class maintainer c4person
    class ps1,sum c4container
    class includes,fchecks,runner c4component
    style harnessBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Source Includes | Component | C++ `#include` inside one namespace per program | Includes each program with `main` renamed to `programMain`. |
| Function Checks | Component | `CHECK` macro and the test functions | Compares results with the expected values and counts the failures. |
| Console Runner | Component | `runProgram` helper | Redirects `cin` and `cout` to strings, runs a program, and returns its exit code and output. |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Function Checks | Source Includes | Calls the functions of the programs | C++ calls |
| Function Checks | Console Runner | Runs the programs with input | Function call |
| Console Runner | Source Includes | Calls the renamed `main` of each program | C++ calls |
| Source Includes | Problem Set 1 Programs | Includes the source files | C++ include |
| Source Includes | SUM Algorithms Programs | Includes the source files | C++ include |

**Evidence:** `tests/algorithms_tests.cpp`

## SUM Algorithms Programs

No component diagram for SUM Algorithms Programs: each file holds one algorithm (prefix sums, suffix sums or Kadane) and a demonstration `main()`. The parts are listed in [arc42 §5](../02-arc42/05-building-block-view.md#sum-algorithms-programs).

**Evidence:** `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`, `SUM Algorithms/Kadans.cpp`
