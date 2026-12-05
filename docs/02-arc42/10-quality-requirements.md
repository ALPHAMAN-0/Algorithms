# 10. Quality requirements

This section turns the quality goals of [section 1](01-introduction-and-goals.md) into scenarios. The related NFR and FR IDs link to the [traceability matrix](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
    Quality["Quality of the repository"]
    Quality --> Correctness["Functional correctness"]
    Quality --> Reliability["Reliability"]
    Quality --> Usability["Usability (learnability)"]
    Quality --> Portability["Portability"]
    Correctness --> QS01["QS-01 LCS output"]
    Correctness --> QS02["QS-02 BFS distances"]
    Correctness --> QS03["QS-03 Range sums"]
    Reliability --> QS04["QS-04 Oversized input"]
    Reliability --> QS05["QS-05 Vertex 0 in BFS"]
    Usability --> QS06["QS-06 Explained code"]
    Portability --> QS07["QS-07 Standard C++17"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response. "Covered by test" means that `tests/algorithms_tests.cpp` has a check for the scenario. It does not mean that the test was run for this document.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Functional correctness | The learner types X = "abcd" and Y = "bd" into the LCS program. The response is length 2 and the LCS "bd". | Exact text of the output, checked in the test file. | FR-01 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-02 | Functional correctness | The learner types the assignment graph with source 1. The response is distances 0, 1, 1, 2, 2 and 3 for nodes 1 to 6. | Exact text of the output, checked in the test file. | FR-02, FR-10 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Functional correctness | The prefix and suffix functions are given the array 2, 4, 6, 8, 10. The response to a range sum from index 1 to 3 is 18. | Range sums compared with a plain loop, checked in the test file. | FR-06, FR-07 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-04 | Reliability | The learner types 200 vertices into the BFS program. The response is an "Invalid input" message and exit code 1, and no write past the arrays. | Exit code 1 and the message, checked in the test file. | FR-09, NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Reliability | The learner types the edges 1 0 and 0 2 with source 1. The expected response is distance 2 for node 2. | Target not defined. The code gives -1 (risk R-01). Not covered by a test. | FR-02 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-06 | Usability (learnability) | A reader opens a sum file and finds the idea, the complexity and an example before the code. | Target not defined. Checked by reading: met for the three sum files, not met for the three Problem Set 1 files. | NFR-03, NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-07 | Portability | Each file builds with a C++17 compiler, using the standard library only. | Target not defined. Standard headers only (observed). Not compiled for this document. | NFR-01, NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Quality measures in use

- The number of automated checks passed out of the total. The harness prints this count.
- The exit code: 0 for success, 1 for a failed check or a refused input.

**Evidence:** `tests/algorithms_tests.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`, `SUM Algorithms/Kadans.cpp`
