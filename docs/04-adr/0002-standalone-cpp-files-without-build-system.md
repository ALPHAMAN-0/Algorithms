---
status: accepted
date: 2026-01-11
decision-makers: project maintainers
---

# Keep each exercise as a standalone C++ file with no build system

## Context and Problem Statement

The repository holds six programs, and each has its own `main()`: `Problem Set 1/Problem 1.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp` and `SUM Algorithms/Kadans.cpp`. The repository has no build manifest, such as CMake, a Makefile or a package file. How should these programs be built and kept apart?

## Decision Drivers

* Each lab question is run and submitted on its own.
* The learner needs no build tool to run an exercise.
* The VS Code tasks compile the active file directly (observed in `.vscode/tasks.json`).

## Considered Options

* Standalone `.cpp` files, each compiled directly with a C++17 compiler (chosen)
* CMake project with one target per file
* One program with a menu
* Shared headers between the exercise folders

## Decision Outcome

Chosen option: "Standalone `.cpp` files, each compiled directly with a C++17 compiler", because each file compiles and runs alone, which suits a lab where every question is answered and submitted separately, and it needs no build tool.

### Consequences

* Good, because each file compiles and runs alone, and a single file is easy to submit.
* Good, because each file holds one solution and is easy to read.
* Bad, because some functions are repeated between files. For example, `isEmpty` and `addEdge` appear in both `Problem Set 1/Problem 2.cpp` and `Problem Set 1/Problem 3.cpp`.
* Bad, because no shared compiler settings exist. `-std=c++17` is set explicitly only in the test header and in `.vscode/c_cpp_properties.json`, while the VS Code build task uses `-g` only.

### Confirmation

The repository file list has no build manifest, each `.cpp` file has exactly one `main()`, and the test harness includes every file (see [ADR-0004](0004-self-checking-test-harness.md)).

## Pros and Cons of the Options

### CMake project with one target per file

* Good, because it is a standard tool with fixed compiler flags and IDE support (inferred).
* Bad, because it adds files to maintain, and each exercise still needs its own target.
* Bad, because each exercise is compiled and run on its own, and the course uses single-file builds (inferred).

### One program with a menu

* Good, because it produces one executable.
* Bad, because the solutions are mixed together, and no file can be run or submitted alone (inferred).

### Shared headers between the exercise folders

* Good, because it reduces repeated code.
* Bad, because the exercises would depend on each other. No shared header exists, and each file is meant to compile alone (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Problem Set 1/Problem 1.cpp`, `SUM Algorithms/Kadans.cpp`, `.vscode/tasks.json`, `tests/algorithms_tests.cpp`. The first commit that adds the Problem Set 1 files is `36f1efb` (2026-01-11). The original reasoning was not recorded; points marked (inferred) are reconstructed. See the [ADR index](README.md).
