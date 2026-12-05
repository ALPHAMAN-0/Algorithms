# 8. Crosscutting concepts

This section covers the concerns that span several programs: input, errors, output, state, testing and style.

## Input handling

- The interactive programs read with `cin >>`. This skips spaces and newlines, so an LCS string cannot contain a space (`Problem Set 1/Problem 1.cpp`).
- The graph programs read integers. After each read they check that the stream is still valid. Problem 2 checks that the vertex count is 0 to 99, that each edge vertex is 0 to 99, that the source is 0 to 99, and that no row of `adj` would pass 100 neighbours. A self loop takes two slots in its row (`Problem Set 1/Problem 2.cpp`).
- Problem 3 checks that the vertex count is 0 to 99, that the edge count is at most 1000, that each edge vertex is 0 to 99, and that no vertex has more than 100 outgoing edges (`Problem Set 1/Problem 3.cpp`).
- The sum and Kadane programs take their input from fixed arrays in the code. They do not read input.
- Function arguments are not checked. For example, `getRangeSum` in `SUM Algorithms/prefix_Sum.cpp` does not test whether the indices are in range (risk R-08).

## Error handling

- BFS and DFS print a message that starts with "Invalid input" or "Invalid edge", then return exit code 1.
- LCS has no error path. An empty string is handled, because the table then has size 1 for it.
- The sum and Kadane programs have no error path. An empty array is not handled (risk R-06).

## Logging and output

- Output goes to standard output with `cout`. There is no logging library and no log file.
- Prompts such as "Number of Vertex: " are printed before each read. The messages follow the assignment's wording.
- The graph programs print the results in the format of the assignment: `Node i: distance` for BFS, and `Edge_UV: TYPE` lines followed by the cycle line for DFS.

## Data and state

- Graph programs keep their state in global arrays. The programs rely on the zero values that globals start with. The test harness resets the arrays between runs (`resetProblem2` and `resetProblem3` in `tests/algorithms_tests.cpp`).
- LCS and the sum programs use `std::vector`. Their memory is freed automatically.
- No manual `new` or `delete` appears in the code (observed).

## Persistence

Not applicable: nothing is saved. Every run starts from zero state.

## Testing

One self-checking harness covers all six programs. See [ADR-0004](../04-adr/0004-self-checking-test-harness.md) and [section 6](06-runtime-view.md). The harness covers the refusals of oversized and malformed input, and the example outputs of the assignment.

## Authentication and authorisation

Not applicable: the programs have no users, accounts or network access.

## Internationalisation

Not applicable: all messages are in English.

## Naming and style (observed)

- Every file has `using namespace std;`.
- Names mix styles: `buildPrefixSum` and `kadaneWithIndices` use camelCase, while `Suffix_sum.cpp` and `prefix_Sum.cpp` use underscores in their file names.
- The sum files open with a block comment. Their step-by-step text is written by hand (risk R-09).

**Evidence:** `Problem Set 1/Problem 1.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`, `SUM Algorithms/Kadans.cpp`, `tests/algorithms_tests.cpp`
