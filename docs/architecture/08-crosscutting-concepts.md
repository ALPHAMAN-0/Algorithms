# 8. Crosscutting concepts

## Input handling
- The interactive programs read with `cin >>`. This skips spaces and newlines, so an LCS string cannot contain a space (`Problem Set 1/Problem 1.cpp`).
- The graph programs read integers. They check that each value is a number, that each vertex is in the range 0 to 99, and that the input stream is still valid after each read (`Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`).
- The sum and Kadane programs take their input from fixed arrays in the code. They do not read input.
- Function arguments are not checked. For example, `getRangeSum` in `SUM Algorithms/prefix_Sum.cpp` does not test whether the indices are in range.

## Error handling
- BFS and DFS print a message that starts with "Invalid input" or "Invalid edge", then return exit code 1.
- LCS has no error path. An empty string is handled, because the table has size 1 for it.
- The sum and Kadane programs have no error path. An empty array is not handled (see [section 11](11-risks-and-technical-debt.md), R-06).

## Logging and output
- Output goes to standard output with `cout`. There is no logging library and no log file.
- Prompts such as "Number of Vertex: " are printed before each read. The messages follow the assignment's wording.

## Data and state
- Graph programs keep their state in global arrays. The programs rely on the zero values that globals start with. The test harness resets the arrays between runs.
- LCS and the sum programs use `std::vector`. Their memory is freed automatically.
- No manual `new` or `delete` appears in the code (observed).

## Persistence
Not applicable: nothing is saved. Every run starts from zero state.

## Testing
One self-checking harness covers all six programs. See [ADR-0004](../adr/0004-self-checking-test-harness.md) and [section 6](06-runtime-view.md).

## Authentication and authorisation
Not applicable: the programs have no users, accounts or network access.

## Internationalisation
Not applicable: all messages are in English.

## Naming and style (observed)
- Every file has `using namespace std;`.
- Names mix styles: `buildPrefixSum` and `kadaneWithIndices` use camelCase, while Suffix_sum.cpp and prefix_Sum.cpp use underscores in their file names.
- The sum files open with a block comment. Their step-by-step text is written by hand (see R-09 in [section 11](11-risks-and-technical-debt.md)).
