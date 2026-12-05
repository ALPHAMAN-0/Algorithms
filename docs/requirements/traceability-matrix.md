# Requirements traceability matrix

## 1. Where the requirements come from

- **Lab assignment**: `Problem Set 1/AIUB Lab Task Final.pdf` gives the three problems (LCS, BFS and DFS) and their rules. It is the source for FR-01 to FR-05.
- **README**: the root `README.md` lists the topics (Kadane, prefix and suffix sums, LCS). It is the source for FR-06 to FR-08.
- **Inferred from code**: the requirements marked "Inferred from code" describe behaviour that the source files show but that no document states. They were written on 2026-12-05 from static reading only.

Status legend:

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says, as far as static reading shows. |
| Partial | The code does part of the requirement, or has a known defect that the requirement covers. |
| Not implemented | The requirement is described, but the code does not have it. |
| Unverified | Static reading cannot tell whether the requirement holds. |

Verification gives the automated check, when one exists. Tests were not run for this document. The verification column shows whether a check exists in the test file, not whether it passed.

## 2. Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Print the length and one longest common subsequence of two input strings. | `Problem Set 1/AIUB Lab Task Final.pdf` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `Problem Set 1/Problem 1.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| FR-02 | Print the shortest distance, in edges, from a source vertex to every vertex of an undirected, unweighted graph, using BFS only. | `Problem Set 1/AIUB Lab Task Final.pdf` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | `Problem Set 1/Problem 2.cpp` | `tests/algorithms_tests.cpp` | Partial: vertex 0 gives wrong distances (R-01) |
| FR-03 | Classify every edge of a directed graph as TE, BE, FE or CE with DFS, and name the cycle-creating edge. | `Problem Set 1/AIUB Lab Task Final.pdf` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | `Problem Set 1/Problem 3.cpp` | `tests/algorithms_tests.cpp` | Partial: vertex 0 and duplicate edges (R-02, R-04) |
| FR-04 | Create the queue used by BFS in the code, not with a standard container. | `Problem Set 1/AIUB Lab Task Final.pdf` | [ADR-0003](../adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | `Problem Set 1/Problem 2.cpp` | `tests/algorithms_tests.cpp` (checks behaviour only) | Implemented |
| FR-05 | Create the stack used by DFS in the code, not with a standard container. | `Problem Set 1/AIUB Lab Task Final.pdf` | [ADR-0003](../adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | `Problem Set 1/Problem 3.cpp` | `tests/algorithms_tests.cpp` (checks behaviour only) | Implemented |
| FR-06 | Build a prefix sum array, and answer range sums from it. | `README.md` | [§5](../architecture/05-building-block-view.md), [§4](../architecture/04-solution-strategy.md) | `SUM Algorithms/prefix_Sum.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| FR-07 | Build a suffix sum array, and answer range sums from it. | `README.md` | [§5](../architecture/05-building-block-view.md), [§4](../architecture/04-solution-strategy.md) | `SUM Algorithms/Suffix_sum.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| FR-08 | Find the maximum subarray sum and its indices with Kadane's algorithm, and print a step-by-step trace for the example. | `README.md` | [§5](../architecture/05-building-block-view.md), [§4](../architecture/04-solution-strategy.md) | `SUM Algorithms/Kadans.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| FR-09 | Refuse graph input that does not fit the fixed arrays, or that is not a number, with exit code 1. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| NFR-01 | Use only the C++ standard library, and compile as C++17. | Inferred from code | [§2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-standalone-cpp-files-without-build-system.md) | `SUM Algorithms/Kadans.cpp`, `Problem Set 1/Problem 1.cpp` (all source files) | `tests/algorithms_tests.cpp` (includes every source file, built with -std=c++17) | Implemented |
| NFR-02 | Keep the fixed limits explicit and checked: 100 vertices, 100 neighbours per vertex, 1000 edges. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp` | `tests/algorithms_tests.cpp` | Implemented |
| NFR-03 | State the time and space complexity of each algorithm in the code. | Inferred from code | [§10](../architecture/10-quality-requirements.md) | `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`, `SUM Algorithms/Kadans.cpp` | None (no automated test) | Partial: LCS (`Problem Set 1/Problem 1.cpp`) has no complexity comment |
| NFR-04 | Explain the idea of each algorithm in a header comment before its code. | Inferred from code | [§10](../architecture/10-quality-requirements.md), [§8](../architecture/08-crosscutting-concepts.md) | `SUM Algorithms/Kadans.cpp` | None (no automated test) | Partial: the three Problem Set 1 files have no header comment |

## 3. Coverage summary

- Requirements: 13 in total, 9 functional (FR) and 4 non-functional (NFR).
- Status: 9 Implemented, 4 Partial, 0 Not implemented, 0 Unverified.
- Automated tests: 11 of 13 have a check in `tests/algorithms_tests.cpp`. FR-04 and FR-05 are checked only through the behaviour of the programs that use them. NFR-01 is checked only by compilation of the harness.
- Without automated tests: NFR-03 and NFR-04.
- Partial: FR-02, FR-03, NFR-03 and NFR-04.

## 4. Gaps

**Requirements without automated tests**
- NFR-03: no check of the complexity claims.
- NFR-04: no check of the header comments.

**Documented behaviour that the code does not fully deliver**
- FR-02 and FR-03: vertex 0 is accepted by the input check, but it is not handled correctly. No test covers it. See R-01 and R-02 in [section 11](../architecture/11-risks-and-technical-debt.md).
- FR-03: a duplicate edge overwrites the classification of the first copy. See R-04.
- NFR-03: the LCS program does not state its complexity in the code.
- NFR-04: the Problem Set 1 programs have no header explanation.

**Not verified in this pass**
- Every test and every compile claim above comes from reading the files. The tests were not compiled or run for this document.
