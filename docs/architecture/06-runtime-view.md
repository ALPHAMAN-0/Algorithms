# 6. Runtime view

The scenarios below follow the code as written. They are not timed or measured.

## Scenario 1: LCS of two strings (Problem 1)

```mermaid
sequenceDiagram
    participant User
    participant Main as "main in Problem 1"
    participant LCS as "lcs function"
    User->>Main: types X
    User->>Main: types Y
    Main->>LCS: lcs with X and Y
    LCS->>LCS: fill dp table of size m+1 by n+1
    LCS-->>User: prints length of LCS
    LCS->>LCS: walk back from the last cell of the table
    LCS-->>User: prints the LCS string
```

Input is read with `cin >>`, so each string ends at the first space.

## Scenario 2: BFS distances with input checks (Problem 2)

```mermaid
sequenceDiagram
    participant User
    participant Main as "main in Problem 2"
    participant BFS as "bfs function"
    User->>Main: types vertex count
    alt count is not 0 to 99 or not a number
        Main-->>User: prints Invalid input message and exits with 1
    else count is valid
        User->>Main: types edge count and each edge
        Main->>Main: check each vertex number is 0 to 99 and no row overflows 100
        Main->>BFS: bfs from source
        BFS->>BFS: reset dist for 1 to v, then queue the source
        BFS->>BFS: dequeue, set distance of each unseen neighbour
        Main-->>User: prints Node i and its distance for i from 1 to v
    end
```

Vertex 0 passes the checks, but the reset loop starts at 1. See risk R-01 in [section 11](11-risks-and-technical-debt.md).

## Scenario 3: Edge classification with DFS (Problem 3)

```mermaid
sequenceDiagram
    participant User
    participant Main as "main in Problem 3"
    participant DFS as "dfsVisit function"
    participant Stack as "own stack"
    User->>Main: types vertex count, edge count and edges
    Main->>DFS: dfs from 1 to v
    loop for each unvisited start vertex
        DFS->>Stack: push start, set colour to 1 (in progress)
        loop while the stack is not empty
            DFS->>DFS: take the next neighbour of the top vertex
            DFS->>DFS: classify the edge by the colour of the neighbour
            alt neighbour is unvisited
                DFS->>Stack: push neighbour
            end
            DFS->>Stack: pop when no neighbours are left, set colour to 2
        end
    end
    Main-->>User: prints the type of each edge
    Main-->>User: prints the cycle message if a back edge exists
```

The type is TE for an unvisited neighbour, BE when the neighbour is still in progress, and FE or CE for a finished neighbour. FE means the start vertex was discovered first.

## Scenario 4: Running the self-checking harness

```mermaid
sequenceDiagram
    participant Dev as "Developer"
    participant Compiler as "g++ with -std=c++17"
    participant Harness as "algorithms_tests program"
    participant Prog as "each source program"
    Dev->>Compiler: compiles tests/algorithms_tests.cpp
    Compiler-->>Dev: test executable
    Dev->>Harness: runs the executable
    Harness->>Prog: calls functions directly
    Harness->>Prog: runs each main with cin and cout redirected
    Harness-->>Dev: prints passed count out of total checks
    Harness-->>Dev: exit code 1 when any check fails
```

The command is in [section 7](07-deployment-view.md). This document does not record a result of running it.
