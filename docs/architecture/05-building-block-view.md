# 5. Building block view

## Level 1: the repository

```mermaid
flowchart TD
    Root["Algorithms repository"]
    PS1["Problem Set 1 folder"]
    SUM["SUM Algorithms folder"]
    Tests["tests folder"]
    VSC[".vscode folder"]
    Notes["Root Markdown notes"]
    Tests -->|"includes unchanged"| PS1
    Tests -->|"includes unchanged"| SUM
    VSC -->|"compiles the active file"| PS1
    VSC -->|"compiles the active file"| SUM
    Root --> PS1
    Root --> SUM
    Root --> Tests
    Root --> VSC
    Root --> Notes
```

The blocks do not share code with each other. The test folder is the only block that uses the others.

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Problem Set 1 | Solutions for the three lab problems: LCS, BFS and DFS | `Problem Set 1/` |
| SUM Algorithms | Prefix sum, suffix sum and Kadane's algorithm | `SUM Algorithms/` |
| Tests | Self-checking harness for all six programs | `tests/` |
| Editor settings | VS Code build, run and IntelliSense settings | `.vscode/` |
| Root notes | Earlier Markdown notes about the repository | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Instruction.md`, `Problem_Set_1.md`, `SUM_Algorithms.md`, `VSCode_Config.md` |

## Level 2: the exercise groups

```mermaid
flowchart TD
    PS1["Problem Set 1"]
    SUM["SUM Algorithms"]
    P1["Problem 1 LCS"]
    P2["Problem 2 BFS"]
    P3["Problem 3 DFS"]
    S1["prefix sum"]
    S2["suffix sum"]
    S3["Kadane"]
    PS1 --> P1
    PS1 --> P2
    PS1 --> P3
    SUM --> S1
    SUM --> S2
    SUM --> S3
```

| Program | Responsibility | Main data | Source path |
|---------|----------------|-----------|-------------|
| Problem 1, LCS | Fill the DP table, then walk back to get one LCS string | `dp` table of vectors, `LcsWord` | `Problem Set 1/Problem 1.cpp` |
| Problem 2, BFS | Shortest distances in edges from a source vertex | `bfsQueue` (own queue), `adj` and `adjSize`, `dist` | `Problem Set 1/Problem 2.cpp` |
| Problem 3, DFS | Edge classification (TE, BE, FE, CE) and the cycle-creating edge | `dfsStack` (own stack), `adj`, `edgeFrom` and `edgeTo`, `edgeType`, `color`, `discovery`, `finish` | `Problem Set 1/Problem 3.cpp` |
| Prefix sum | Build the prefix array and answer range sums | `vector<int>` prefix array | `SUM Algorithms/prefix_Sum.cpp` |
| Suffix sum | Build the suffix array and answer range sums. Prints a fixed walk-through. | `vector<int>` suffix array | `SUM Algorithms/Suffix_sum.cpp` |
| Kadane | Maximum subarray sum, with start and end indices, and a printed trace | `maxSoFar`, `maxEndingHere`, `SubarrayResult` | `SUM Algorithms/Kadans.cpp` |

The test harness is described in [section 6](06-runtime-view.md) and in [ADR-0004](../adr/0004-self-checking-test-harness.md). The editor settings are in `.vscode/tasks.json`, `.vscode/launch.json`, `.vscode/c_cpp_properties.json` and `.vscode/settings.json`. The files `.vscode/stdc++.h` and `.vscode/custom.natvis` are also there. No source file includes `stdc++.h`, and the build tasks do not use it (observed).
