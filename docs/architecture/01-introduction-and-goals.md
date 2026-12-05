# 1. Introduction and goals

## Purpose
The repository collects C++ exercises in algorithms and data structures. It covers prefix sums, suffix sums, Kadane's maximum subarray, the longest common subsequence (LCS), breadth-first search (BFS) for shortest distances, and depth-first search (DFS) for edge classification and cycle detection. The root README describes the repository as coursework exercises. The assignment PDF in `Problem Set 1/` is a Final-Term lab assignment for the Algorithms course (Fall 25-26).

## Key features
- Print the length and one LCS string for two input strings (`Problem Set 1/Problem 1.cpp`).
- Print the shortest distance, in edges, from a source vertex to every vertex of an undirected, unweighted graph, using an own queue (`Problem Set 1/Problem 2.cpp`).
- Classify every edge of a directed graph as tree, back, forward or cross edge, and name the edge that creates a cycle, using an own stack (`Problem Set 1/Problem 3.cpp`).
- Build prefix and suffix sum arrays, and answer range sums in constant time (`SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`).
- Find the maximum subarray sum and its indices with Kadane's algorithm, and print a step-by-step trace (`SUM Algorithms/Kadans.cpp`).
- Check all six programs with one self-checking test file (`tests/algorithms_tests.cpp`).

## Quality goals
1. **Correct results.** The programs print the expected output for the examples in the assignment. The test file checks this.
2. **Safe input handling.** The graph programs refuse input that does not fit their fixed arrays, with exit code 1, instead of writing past them.
3. **Learnability.** The sum and Kadane files explain their algorithm in a header comment and print a worked example.
4. **Self-contained code.** Each file uses only the C++ standard library and runs alone.

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Repository maintainer (the ALPHAMAN-0 account, per the README) | Keeps the exercises correct, readable and publishable |
| Learner who runs the programs (inferred) | Runs the programs and studies the algorithms |
| Reviewer of the lab answers (inferred) | Reads the code and the explanations written for the assignment questions |

Known defects are listed in [section 11](11-risks-and-technical-debt.md).
