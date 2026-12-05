---
status: accepted
date: 2026-01-11
decision-makers: project maintainers
---

# Use fixed-size arrays and an own queue and stack for the graph problems

## Context and Problem Statement

The lab assignment for Problem 2 (BFS) and Problem 3 (DFS) says that the queue and the stack must be created by the student (`Problem Set 1/AIUB Lab Task Final.pdf`). The graph programs need storage for the vertices and edges. How should they store the graph and the queue or stack, within the assignment rules?

## Decision Drivers

* The assignment requires the student to create the queue and the stack.
* Every memory size should be visible in the code.
* Input that does not fit must be refused, not written past the arrays.

## Considered Options

* Own array-based queue and stack, and a graph in fixed global arrays (chosen)
* Standard containers (`std::queue`, `std::stack`, `std::vector`)
* Dynamically sized adjacency lists

## Decision Outcome

Chosen option: "Own array-based queue and stack, and a graph in fixed global arrays", because the assignment requires the student to create the queue and the stack, and fixed arrays keep every size visible in the code.

### Consequences

* Good, because nothing is allocated dynamically, and every size is visible in the code.
* Good, because out-of-range input is refused with exit code 1, and the program does not write past an array.
* Bad, because the graph is limited to 100 vertices (numbers 0 to 99), 100 neighbours per vertex, and 1000 edges in the DFS program.
* Bad, because the global state must be reset between runs. The test harness does this by hand (see [ADR-0004](0004-self-checking-test-harness.md)).

### Confirmation

`Problem Set 1/Problem 2.cpp` and `Problem Set 1/Problem 3.cpp` declare the fixed arrays, and their `main` checks the input against them. The test harness in `tests/algorithms_tests.cpp` checks the refusals of oversized and malformed input.

## Pros and Cons of the Options

### Standard containers (`std::queue`, `std::stack`, `std::vector`)

* Good, because it is less code, has no size limit and needs no global state.
* Bad, because it breaks the assignment rule. The assignment says "The Queue data structure needs to be created by you" and "The Stack data structure needs to be created by you".

### Dynamically sized adjacency lists

* Good, because there is no limit on the number of vertices.
* Bad, because it departs from the array model of the course (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `Problem Set 1/AIUB Lab Task Final.pdf`. The first commit that adds the two files is `36f1efb` (2026-01-11). The input checks were extended in `df4bc99` (2026-11-25). The original reasoning was not recorded; points marked (inferred) are reconstructed. Risks that follow from this decision: vertex 0 (R-01 and R-02) and vertex numbers above the vertex count (R-03), see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md). See the [ADR index](README.md).
