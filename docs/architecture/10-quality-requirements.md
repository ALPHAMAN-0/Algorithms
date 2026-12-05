# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Quality["Quality of the repository"]
    Quality --> Correctness["Correctness"]
    Quality --> Robustness["Robustness"]
    Quality --> Learnability["Learnability"]
    Quality --> Portability["Portability"]
    Correctness --> QS01["QS-01 LCS output"]
    Correctness --> QS02["QS-02 BFS distances"]
    Correctness --> QS03["QS-03 Range sums"]
    Robustness --> QS04["QS-04 Oversized input"]
    Robustness --> QS05["QS-05 Vertex 0 in BFS"]
    Learnability --> QS06["QS-06 Explained code"]
    Portability --> QS07["QS-07 Standard C++17"]
```

## Quality scenarios

Status describes what the code and the test file show. "Covered by test" means the test file has a check for the scenario. It does not mean the test was run for this document.

| ID | Quality | Scenario | Status |
|----|---------|----------|--------|
| QS-01 | Correctness | The LCS program is given X = "abcd" and Y = "bd". It prints length 2 and the string "bd". | Covered by test |
| QS-02 | Correctness | The BFS program is given the assignment graph with source 1. It prints distances 0, 1, 1, 2, 2 and 3 for nodes 1 to 6. | Covered by test |
| QS-03 | Correctness | The prefix and suffix functions are given the array 2, 4, 6, 8, 10. A range sum from index 1 to 3 is 18. | Covered by test |
| QS-04 | Robustness | The BFS program is given 200 vertices. It prints "Invalid input" and exits with code 1. | Covered by test |
| QS-05 | Robustness | The BFS program is given the edges 1 0 and 0 2 with source 1. Node 2 should be at distance 2. | Defect: the code gives -1 (see R-01). Not covered by test. |
| QS-06 | Learnability | A reader opens a sum file and finds the idea, the complexity and an example before the code. | Met for the three sum files. Not met for the three Problem Set 1 files. |
| QS-07 | Portability | Each file builds with a C++17 compiler using the standard library only. | Standard headers only (observed). Not compiled in this documentation pass. |

## Quality measures in use
- Number of automated checks passed out of the total. The harness prints this count.
- Exit code: 0 for success, 1 for a failed check or a refused input.
