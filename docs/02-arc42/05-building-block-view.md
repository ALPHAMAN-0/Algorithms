# 5. Building block view

This section shows the parts of the repository and what each one is responsible for. The diagrams are in the [C4 model](../03-c4-model/README.md), so this page links to them instead of repeating them.

## Level 1: the repository

The repository has four building blocks and a set of root notes. The blocks share no code. The test harness is the only block that uses the others, and it includes their files unchanged. The editor settings compile the active file in either block, without sharing code with it.

[C4 Level 2: Container](../03-c4-model/02-container.md) shows the same blocks as containers, with their relationships.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Problem Set 1 Programs | Solutions for the three lab problems: LCS, BFS and DFS. | `Problem Set 1/` |
| SUM Algorithms Programs | Prefix sum, suffix sum and Kadane's algorithm. | `SUM Algorithms/` |
| Test Harness | Self-checking harness for all six programs. | `tests/algorithms_tests.cpp` |
| Editor Build Tasks | Build, run and IntelliSense settings for VS Code. | `.vscode/tasks.json`, `.vscode/launch.json`, `.vscode/settings.json`, `.vscode/c_cpp_properties.json` |
| Root notes | Earlier Markdown notes about the repository. They are not program code. | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Problem_Set_1.md`, `SUM_Algorithms.md`, `VSCode_Config.md`, `Instruction.md` |

## Level 2: the exercise groups

### Problem Set 1 Programs

The [C4 Level 3 section for Problem Set 1 Programs](../03-c4-model/03-component.md#problem-set-1-programs) shows how the parts relate.

| Component | Responsibility | Source path |
|-----------|----------------|-------------|
| LCS Solver | Fills the DP table, then walks back to get one LCS string. Main data: `dp`, `LcsWord`. | `Problem Set 1/Problem 1.cpp` |
| Graph Input Checks | `main()` of Problem 2 and Problem 3. Reads the input, checks it against the array sizes, then calls the graph function. | `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp` |
| BFS Distance Calculator | Shortest distances in edges from a source vertex. Main data: `dist`. | `Problem Set 1/Problem 2.cpp` |
| Array Queue | Own queue of 1000 `int` values, used by BFS. Main data: `bfsQueue`, `front`, `rear`. | `Problem Set 1/Problem 2.cpp` |
| DFS Edge Classifier | Edge types (TE, BE, FE, CE) and the cycle-creating edge. Main data: `color`, `discovery`, `finish`, `edgeType`. | `Problem Set 1/Problem 3.cpp` |
| Array Stack | Own stack of 1000 `int` values, used by DFS. Main data: `dfsStack`, `top`. | `Problem Set 1/Problem 3.cpp` |
| Graph Store | Adjacency lists in fixed arrays. Main data: `adj`, `adjSize`, `addEdge`. The code is repeated in both graph files. | `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp` |

### SUM Algorithms Programs

There is no Level 3 diagram for this block: each file holds one algorithm and a demonstration `main()`. (See [C4 Level 3](../03-c4-model/03-component.md).)

| Program | Responsibility | Main data | Source path |
|---------|----------------|-----------|-------------|
| Prefix sum | Builds the prefix array and answers range sums. | `vector<int>` prefix array | `SUM Algorithms/prefix_Sum.cpp` |
| Suffix sum | Builds the suffix array and answers range sums. Prints a fixed walk-through. | `vector<int>` suffix array | `SUM Algorithms/Suffix_sum.cpp` |
| Kadane | Maximum subarray sum with start and end indices, and a printed trace. | `maxSoFar`, `maxEndingHere`, `SubarrayResult` | `SUM Algorithms/Kadans.cpp` |

### Test Harness

The [C4 Level 3 section for the Test Harness](../03-c4-model/03-component.md#test-harness) shows its parts. The harness is described in [section 6](06-runtime-view.md) and in [ADR-0004](../04-adr/0004-self-checking-test-harness.md).

## Important interfaces between blocks

- The test harness calls the functions of the six programs directly.
- The harness runs each interactive program through its renamed `main()`, with `cin` and `cout` redirected to strings.
- No other block depends on another. The programs do not share headers.

**Evidence:** `tests/algorithms_tests.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/Kadans.cpp`, `.vscode/tasks.json`, `.vscode/launch.json`
