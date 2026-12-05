# ADR-0003: Use fixed-size arrays and an own queue and stack for the graph problems

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown because no file in the repository records it.

## Context
The lab assignment for Problem 2 and Problem 3 says that the queue (for BFS) and the stack (for DFS) must be created by the student. The graph programs store their data in global arrays. The arrays hold 100 vertices, 100 neighbours per vertex and 1000 edges (`Problem Set 1/Problem 2.cpp` and `Problem Set 1/Problem 3.cpp`). Each program checks its input against these sizes and exits with code 1 when the input does not fit.

## Decision
We build the queue and the stack from arrays of 1000 `int` values, and we store the graph in fixed global arrays. The programs refuse input that does not fit these sizes.

## Alternatives Considered
### Alternative 1: Standard containers (std::queue, std::stack, std::vector)
- **Pros**: Less code, no size limit and no global state.
- **Cons**: Breaks the assignment rule that the student creates the structures.
- **Why not**: The assignment text for Problem 2 and Problem 3 requires the student to create them.

### Alternative 2: Dynamically sized adjacency lists
- **Pros**: No limit on the number of vertices.
- **Cons**: Departs from the array model of the course.
- **Why not**: (inferred) The course model uses fixed arrays, and the programs follow it.

## Consequences
### Positive
- No dynamic allocation. Every size is visible in the code.
- Out-of-range input is refused, and the program never writes past an array.

### Negative
- At most 100 vertices (numbers 0 to 99) and 1000 edges.
- The global state must be reset between runs. The test harness does this by hand.

### Risks
- Vertex 0 passes the input checks, but BFS and DFS do not handle it correctly. See [section 11](../architecture/11-risks-and-technical-debt.md), R-01 and R-02.
- The input vertex numbers are not checked against the vertex count. See R-03 in [section 11](../architecture/11-risks-and-technical-debt.md).
