# 12. Glossary

Terms are sorted alphabetically. The list holds the algorithm terms used in the code and the acronyms used in these docs.

| Term | Meaning in this repository |
|------|----------------------------|
| Adjacency list | The neighbours of each vertex. Here it is a fixed 2D array `adj`, with the count of neighbours for each vertex in `adjSize`. |
| ADR | Architecture decision record: one file per significant decision, in [04-adr](../04-adr/README.md). |
| arc42 | The 12-section template for an architecture description. This folder is [02-arc42](README.md). |
| Back edge (BE) | An edge from a vertex to an ancestor that is still in progress in the DFS. A back edge creates a cycle. |
| BFS | Breadth-first search. It visits vertices in order of their distance from the source. |
| C4 model | The four-level set of architecture diagrams (context, container, component, code) in [03-c4-model](../03-c4-model/README.md). |
| Colour (DFS) | The state of a vertex during DFS: 0 is not yet visited, 1 is in progress (on the stack), 2 is finished. |
| Cross edge (CE) | An edge to a finished vertex that was discovered before the current vertex. |
| DFS | Depth-first search. It goes as deep as possible before it backtracks. |
| Discovery and finish time | The step numbers at which DFS first reaches a vertex and at which it finishes it. |
| Dynamic programming (DP) | A method that fills a table of sub-results, so that each result is computed once. |
| Edge classification | The label of each edge in DFS: tree (TE), back (BE), forward (FE) or cross (CE). |
| Forward edge (FE) | An edge from a vertex to a descendant that is already finished. |
| Harness | The test file `tests/algorithms_tests.cpp`. It includes the sources and checks their results. |
| Kadane's algorithm | A linear-time method that finds the maximum sum of a contiguous subarray. |
| LCS | Longest common subsequence of two strings. The characters keep their order, but need not be next to each other. |
| MADR | Markdown Architectural Decision Records, the format of the ADRs in this repository. |
| Prefix sum | An array where each cell holds the sum of all values up to that index. |
| Range sum query | The sum of the values between two indices. |
| RTM | Requirements traceability matrix: each requirement with its design, code, test and status. See [05-rtm](../05-rtm/README.md). |
| Self loop | An edge from a vertex to itself. The DFS program treats it as a back edge. |
| Source vertex | The start vertex for BFS, or the vertex from which distances are measured. |
| Standalone program | A file with its own `main()`, which compiles and runs without the other files. |
| Suffix sum | An array where each cell holds the sum of all values from that index to the end. |
| Tree edge (TE) | An edge to a vertex that was not yet visited when the edge was classified. |

**Evidence:** `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`, `SUM Algorithms/Kadans.cpp`, `docs/04-adr/0001-use-markdown-architectural-decision-records.md`
