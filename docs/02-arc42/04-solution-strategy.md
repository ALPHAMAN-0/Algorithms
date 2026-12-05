# 4. Solution strategy

The repository is a set of exercises, not an application. The strategy is to keep each solution small, self-contained and easy to read.

## Approach by goal

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language and standard | C++17 and the standard library only. | [ADR-0002](../04-adr/0002-standalone-cpp-files-without-build-system.md) |
| Code layout | One standalone file per algorithm, grouped in one folder per lab set or topic. No shared code. | [ADR-0002](../04-adr/0002-standalone-cpp-files-without-build-system.md) |
| Build | No build system. Each file is compiled directly. | [ADR-0002](../04-adr/0002-standalone-cpp-files-without-build-system.md) |
| Data structures for graphs | Own array-based queue (BFS) and stack (DFS). Adjacency lists in fixed arrays. | [ADR-0003](../04-adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) |
| Input limits | Checked in `main()` with exit code 1 when exceeded. Serves quality goal 2 in [section 1](01-introduction-and-goals.md). | [ADR-0003](../04-adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) |
| Testing | One self-checking harness that includes each source file with its `main()` renamed. Serves quality goal 1. | [ADR-0004](../04-adr/0004-self-checking-test-harness.md) |
| Decision records | MADR records in `docs/04-adr/`. | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## Algorithm choices (observed)

- **Prefix sums** build an array in O(n). Each range sum then takes O(1).
- **Suffix sums** work the same way, from right to left.
- **Kadane** scans the array once, in O(n) time and O(1) extra space.
- **LCS** fills a dynamic programming table of size (m+1) by (n+1). It then walks back through the table to rebuild one LCS string.
- **BFS** visits vertices in order of distance, so the first distance found is the shortest one in edges.
- **DFS** keeps a colour for each vertex and records discovery and finish times. It labels each edge by the colour of its end point, and the discovery times of its ends.

## What the strategy does not cover

There are no layers, services, repositories or persistence. Nothing in the code calls an external service (observed from the source files).

**Evidence:** `Problem Set 1/Problem 1.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`, `SUM Algorithms/Kadans.cpp`, `tests/algorithms_tests.cpp`
