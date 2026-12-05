# 6. Runtime view

The scenarios below follow the code as written. They are not timed or measured. The participant names are the component names used in [C4 Level 3](../03-c4-model/03-component.md).

## Scenario 1: LCS of two strings (Problem 1)

The learner types two strings. The LCS Solver prints the length and one LCS string.

```mermaid
sequenceDiagram
    participant Learner
    participant Main as "Problem 1 main"
    participant LCS as "LCS Solver"
    Learner->>Main: types X
    Learner->>Main: types Y
    Main->>LCS: lcs with X and Y
    LCS->>LCS: fill dp table of size m+1 by n+1
    LCS-->>Learner: prints length of LCS
    LCS->>LCS: walk back from the last cell of the table
    LCS-->>Learner: prints the LCS string
```

Input is read with `cin >>`, so each string ends at the first space. The walk back takes the diagonal step on a match, and otherwise the step with the larger value. The code is in `Problem Set 1/Problem 1.cpp`.

## Scenario 2: BFS distances with input checks (Problem 2)

The Graph Input Checks read the graph, refuse input that does not fit, and then call the BFS Distance Calculator.

```mermaid
sequenceDiagram
    participant Learner
    participant Checks as "Graph Input Checks"
    participant Graph as "Graph Store"
    participant BFS as "BFS Distance Calculator"
    participant Queue as "Array Queue"
    Learner->>Checks: types vertex count
    alt count is not a number, or not 0 to 99
        Checks-->>Learner: prints Invalid input message and exits with 1
    else count is valid
        Learner->>Checks: types edge count and each edge
        Checks->>Checks: check numbers are 0 to 99 and no row passes 100 neighbours
        Checks->>Graph: adds each edge with addEdge
        Learner->>Checks: types source vertex
        Checks->>BFS: bfs from source
        BFS->>BFS: reset dist for 1 to v and set source to 0
        BFS->>Queue: enqueue source
        loop until the queue is empty
            BFS->>Queue: dequeue a vertex
            BFS->>Graph: read its neighbours
            BFS->>BFS: set distance of each unseen neighbour and enqueue it
        end
        Checks-->>Learner: prints Node i and its distance for i from 1 to v
    end
```

Any other input error (a non-number, an edge vertex outside 0 to 99, a row with more than 100 neighbours, or a source outside 0 to 99) prints an "Invalid input" or "Invalid edge" message and exits with 1. Vertex 0 passes the checks, but the reset loop starts at 1. See risk R-01 in [section 11](11-risks-and-technical-debt.md).

## Scenario 3: Edge classification with DFS (Problem 3)

The Graph Input Checks read the graph, then the DFS Edge Classifier visits every vertex from 1 to the vertex count and labels each edge.

```mermaid
sequenceDiagram
    participant Learner
    participant Checks as "Graph Input Checks"
    participant DFS as "DFS Edge Classifier"
    participant Stack as "Array Stack"
    Learner->>Checks: types vertex count, edge count and edges
    Checks->>DFS: dfs from 1 to v
    loop for each start vertex not yet visited
        DFS->>Stack: push start, colour 1 (in progress)
        loop while the stack is not empty
            DFS->>DFS: take the next neighbour of the top vertex
            DFS->>DFS: classify the edge by the colour of the neighbour
            opt neighbour is not yet visited
                DFS->>Stack: push neighbour, colour 1
            end
            DFS->>Stack: pop when no neighbours are left, colour 2
        end
    end
    Checks-->>Learner: prints each edge with its type
    Checks-->>Learner: prints the cycle message if a back edge exists
```

The type is TE for an unvisited neighbour, and BE when the neighbour is still in progress. A finished neighbour gives FE when the start vertex was discovered first, and CE otherwise. Vertex 0, and vertices above the vertex count, are not started by the outer loop (risks R-02 and R-03 in [section 11](11-risks-and-technical-debt.md)).

## Scenario 4: Running the self-checking harness

The maintainer compiles and runs the test harness from the repository root. The command is in [section 7](07-deployment-view.md).

```mermaid
sequenceDiagram
    participant Maintainer
    participant Compiler as "C++ Compiler"
    participant Harness as "Test Harness"
    participant Prog as "Source Includes"
    Maintainer->>Compiler: compiles tests/algorithms_tests.cpp with C++17
    Compiler-->>Maintainer: test executable
    Maintainer->>Harness: runs the executable
    Harness->>Prog: calls functions directly
    Harness->>Prog: runs each renamed main with cin and cout redirected
    Harness-->>Maintainer: prints passed count out of total checks
    Harness-->>Maintainer: exit code 1 when any check fails
```

This document does not record a result of running the harness.

**Evidence:** `Problem Set 1/Problem 1.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `tests/algorithms_tests.cpp`
