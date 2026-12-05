# Requirements Traceability Matrix

**Last updated:** 2026-12-06, traced against commit `197216c`.

The requirements come from the lab assignment in `Problem Set 1/AIUB Lab Task Final.pdf` and from the root README, which are written sources. The rows marked "Inferred from code" describe behaviour that the source files show but that no document states. The tests were not run for this document: the Verification column shows whether a check exists in `tests/algorithms_tests.cpp`, not whether it passes. IDs are never renumbered or reused.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Print the length and one longest common subsequence (LCS) of two strings typed on the keyboard. | `Problem Set 1/AIUB Lab Task Final.pdf` | [C4 Level 3](../03-c4-model/03-component.md#problem-set-1-programs), [arc42 §6](../02-arc42/06-runtime-view.md) | `Problem Set 1/Problem 1.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| FR-02 | Print the shortest distance, in edges, from a source vertex to every vertex of an undirected, unweighted graph, using BFS and an own queue. | `Problem Set 1/AIUB Lab Task Final.pdf` | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | `Problem Set 1/Problem 2.cpp` | `tests/algorithms_tests.cpp` | Partial |
| FR-03 | Classify every edge of a directed graph as TE, BE, FE or CE with DFS, and name the cycle-creating edge. | `Problem Set 1/AIUB Lab Task Final.pdf` | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | `Problem Set 1/Problem 3.cpp` | `tests/algorithms_tests.cpp` | Partial |
| FR-04 | Create the queue used by BFS in the code, not with a standard container. | `Problem Set 1/AIUB Lab Task Final.pdf` | [ADR-0003](../04-adr/0003-fixed-size-arrays-and-own-queue-and-stack.md), [C4 Level 3](../03-c4-model/03-component.md#problem-set-1-programs) | `Problem Set 1/Problem 2.cpp` | `tests/algorithms_tests.cpp` (checks behaviour only) | Implemented |
| FR-05 | Create the stack used by DFS in the code, not with a standard container. | `Problem Set 1/AIUB Lab Task Final.pdf` | [ADR-0003](../04-adr/0003-fixed-size-arrays-and-own-queue-and-stack.md), [C4 Level 3](../03-c4-model/03-component.md#problem-set-1-programs) | `Problem Set 1/Problem 3.cpp` | `tests/algorithms_tests.cpp` (checks behaviour only) | Implemented |
| FR-06 | Build a prefix sum array, and answer range sums from it. | `README.md` | [arc42 §4](../02-arc42/04-solution-strategy.md), [arc42 §5](../02-arc42/05-building-block-view.md) | `SUM Algorithms/prefix_Sum.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| FR-07 | Build a suffix sum array, and answer range sums from it. | `README.md` | [arc42 §4](../02-arc42/04-solution-strategy.md), [arc42 §5](../02-arc42/05-building-block-view.md) | `SUM Algorithms/Suffix_sum.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| FR-08 | Find the maximum subarray sum and its indices with Kadane's algorithm, and print a step-by-step trace for the example. | `README.md` | [arc42 §4](../02-arc42/04-solution-strategy.md), [arc42 §5](../02-arc42/05-building-block-view.md) | `SUM Algorithms/Kadans.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| FR-09 | Refuse graph input that does not fit the fixed arrays, or that is not a number, with exit code 1. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| FR-10 | Print graph results in the assignment's format: `Node i: distance` lines for BFS, and `Edge_UV: TYPE` lines followed by the cycle line for DFS. | `Problem Set 1/AIUB Lab Task Final.pdf` | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#logging-and-output) | `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp` | `tests/algorithms_tests.cpp` | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Use only the C++ standard library, and compile as C++17. | Inferred from code | [arc42 §2](../02-arc42/02-architecture-constraints.md), [ADR-0002](../04-adr/0002-standalone-cpp-files-without-build-system.md) | `SUM Algorithms/Kadans.cpp`, `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`, all three `Problem Set 1` files | `tests/algorithms_tests.cpp` (compile check only, with `-std=c++17`) | Implemented |
| NFR-02 | Keep the fixed limits explicit and checked: vertex numbers 0 to 99, at most 100 neighbours per vertex, and at most 1000 edges in the DFS program. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| NFR-03 | State the time and space complexity of each algorithm in the code. | Inferred from code | [arc42 §10](../02-arc42/10-quality-requirements.md) | `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`, `SUM Algorithms/Kadans.cpp` | None (no automated test) | Partial |
| NFR-04 | Explain the idea of each algorithm in a header comment before its code. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#naming-and-style-observed), [arc42 §10](../02-arc42/10-quality-requirements.md) | `SUM Algorithms/Kadans.cpp`, `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp` | None (no automated test) | Partial |
| NFR-05 | Each exercise is a standalone `.cpp` file with its own `main()`, and it compiles and runs without the other files. | Inferred from code | [ADR-0002](../04-adr/0002-standalone-cpp-files-without-build-system.md), [arc42 §5](../02-arc42/05-building-block-view.md) | All six source files in `Problem Set 1/` and `SUM Algorithms/` | None (no automated test) | Implemented |
| NFR-06 | Use console input and output only: no files, no network and no threads. | Inferred from code | [arc42 §2](../02-arc42/02-architecture-constraints.md), [arc42 §3](../02-arc42/03-context-and-scope.md) | All six programs in `Problem Set 1/` and `SUM Algorithms/` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 16 (10 FR, 6 NFR) |
| With an automated test | 12 |
| Implemented / Partial / Not implemented / Unverified / Removed | 12 / 4 / 0 / 0 / 0 |

New in this version: FR-10, NFR-05 and NFR-06. The earlier matrix did not have them.

## Gaps

- **No automated test:** NFR-03, NFR-04, NFR-05 and NFR-06. The complexity claims and the header comments are read by hand only.
- **Stated but not implemented:** none found.
- **Partial, FR-02 (BFS):** vertex 0 is accepted by the input check, but the BFS never reaches it through its neighbours, so distances through vertex 0 are wrong (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-01). No test uses vertex 0.
- **Partial, FR-03 (DFS):** vertex 0 is not a DFS start (R-02), vertices above the vertex count are not checked (R-03), and a repeated edge gets the wrong type (R-04). No test covers these cases.
- **Partial, NFR-03:** the Problem Set 1 programs have no complexity comment. `Problem Set 1/Problem 1.cpp` (LCS) states none.
- **Partial, NFR-04:** the three Problem Set 1 programs have no header comment that explains the idea.
- **Not verified in this pass:** every compile and run claim in this matrix comes from reading the files. The tests were not compiled or run for this document.

**Evidence:** `Problem Set 1/AIUB Lab Task Final.pdf`, `README.md`, `Problem Set 1/Problem 1.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`, `SUM Algorithms/Kadans.cpp`, `tests/algorithms_tests.cpp`
