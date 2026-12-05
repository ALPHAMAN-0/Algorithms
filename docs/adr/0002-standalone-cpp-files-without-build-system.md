# ADR-0002: Keep each exercise as a standalone C++ file with no build system

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown because no file in the repository records it.

## Context
The repository holds six programs, and each has its own `main()`. The programs are `Problem Set 1/Problem 1.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp` and `SUM Algorithms/Kadans.cpp`. The repository has no build manifest, such as CMake, a Makefile or a package file. The VS Code tasks compile the active file directly with clang++ or g++. The header of the test file shows one g++ command.

## Decision
We keep each exercise as a standalone `.cpp` file with its own `main()`, compiled directly with a C++17 compiler. We do not use a build system.

## Alternatives Considered
### Alternative 1: CMake project with one target per file
- **Pros**: Standard tool, fixed compiler flags and IDE support.
- **Cons**: Extra files to maintain. Each exercise still needs its own target.
- **Why not**: (inferred) Each exercise is compiled and run on its own, and the course uses single-file builds.

### Alternative 2: One program with a menu
- **Pros**: One executable.
- **Cons**: The solutions are mixed together, and no file can be run or submitted alone.
- **Why not**: (inferred) Each lab question is separate.

### Alternative 3: Shared headers between the exercise folders
- **Pros**: Less repeated code.
- **Cons**: The exercises would depend on each other.
- **Why not**: (inferred) No shared header exists, and each file is meant to compile alone.

## Consequences
### Positive
- Each file compiles and runs alone. A single file is easy to submit.
- The code is easy to read, because each file holds one solution.

### Negative
- Some functions are repeated between files. For example, `isEmpty` and `addEdge` appear in both `Problem Set 1/Problem 2.cpp` and `Problem Set 1/Problem 3.cpp`.
- No shared compiler settings exist.

### Risks
- Compiler flags differ between places. VS Code uses `-g`, and the test command uses `-std=c++17`. C++17 is set explicitly only in the test header and in `.vscode/c_cpp_properties.json`.
