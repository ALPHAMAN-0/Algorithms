# 1. Introduction and goals

This section says what the repository is for, what it does, how its quality is judged and who cares about it.

## Purpose

The repository collects C++ exercises in algorithms and data structures from a university algorithms course (Fall 25-26, as the assignment PDF states). It covers the longest common subsequence (LCS), breadth-first search (BFS) for shortest distances, depth-first search (DFS) for edge classification and cycle detection, prefix and suffix sums, and Kadane's maximum subarray algorithm. The root README calls the repository coursework exercises. The assignment is in `Problem Set 1/AIUB Lab Task Final.pdf`.

## Requirements overview

The full list, with IDs, sources and test links, is in the [traceability matrix](../05-rtm/README.md).

- Print the length and one LCS of two strings typed on the keyboard. `Problem Set 1/Problem 1.cpp` (FR-01).
- Print the shortest distance, in edges, from a source vertex to every vertex of an undirected, unweighted graph, using only BFS and an own queue. `Problem Set 1/Problem 2.cpp` (FR-02, FR-04).
- Classify every edge of a directed graph as tree (TE), back (BE), forward (FE) or cross (CE) with DFS, using an own stack, and name the edge that creates the cycle. `Problem Set 1/Problem 3.cpp` (FR-03, FR-05).
- Build prefix and suffix sum arrays and answer range sums in constant time. `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp` (FR-06, FR-07).
- Find the maximum subarray sum and its indices with Kadane's algorithm, and print a step-by-step trace. `SUM Algorithms/Kadans.cpp` (FR-08).
- Refuse graph input that does not fit the fixed arrays (FR-09), and print results in the format that the assignment gives (FR-10).
- Check all six programs with one self-checking test file. `tests/algorithms_tests.cpp`.

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation |
|----------|--------------------------|------------|
| 1 | Functional correctness | The programs must print the expected output for the assignment examples. The test file checks these outputs. Requirements FR-01 to FR-08 ([RTM](../05-rtm/README.md#functional-requirements)). |
| 2 | Reliability | The graph programs refuse input that does not fit their arrays, with exit code 1, instead of writing past them. FR-09 and NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)). |
| 3 | Usability (learnability) | The sum and Kadane files explain the idea, the complexity and an example before the code, because the files are study material (inferred). NFR-03 and NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)). Only partly met. |
| 4 | Portability | Standard C++17 and the standard library only, so each file builds with any C++17 compiler. NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)). |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Repository owner (named in the README) | Keeps the exercises correct, readable and publishable. |
| Learner who runs the programs (inferred) | Runs the programs and studies the algorithms. |
| Reviewer of the lab answers (inferred) | Reads the code and the explanations written for the assignment questions. |

Known defects are listed in [section 11](11-risks-and-technical-debt.md).

**Evidence:** `README.md`, `Problem Set 1/AIUB Lab Task Final.pdf`, `Problem Set 1/Problem 2.cpp`, `SUM Algorithms/Kadans.cpp`, `tests/algorithms_tests.cpp`
