# 2. Architecture constraints

This section lists the limits the design must respect. Each row names the evidence.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| C++17 language standard | `.vscode/c_cpp_properties.json` sets `c++17`. The header of `tests/algorithms_tests.cpp` compiles with `-std=c++17`. |
| C++ standard library only, no third-party code | Every source file includes standard headers only. |
| No build system: no CMake, Makefile or package manifest | The file list of the repository (`git ls-files`). |
| Compilers: clang++ on macOS, or g++ | `.vscode/tasks.json` (`/usr/bin/clang++`, Homebrew LLVM clang and `g++`) and the header of `tests/algorithms_tests.cpp`. |
| Fixed-size arrays: 100 vertices, 100 neighbours per vertex, 1000 edges, 1000-slot queue and stack | `Problem Set 1/Problem 2.cpp` and `Problem Set 1/Problem 3.cpp`. |
| Console input and output only: no files, no network, no threads | The source files use `cin` and `cout` only (observed). |
| macOS editor paths | `.vscode/tasks.json` uses absolute macOS paths to the Homebrew LLVM clang and to `/usr/bin/clang++`. `.vscode/c_cpp_properties.json` uses the `macos-clang-arm64` IntelliSense mode. |

## Organisational constraints

- The assignment rules come from `Problem Set 1/AIUB Lab Task Final.pdf`. Problem 2 allows only BFS for the shortest-distance task. Problems 2 and 3 require the student to create the queue and the stack. The output format is fixed by the assignment.
- No continuous integration is configured. The test file is run by hand.
- The README says the code is released under the MIT License, but no LICENSE file exists in the repository. See [section 11](11-risks-and-technical-debt.md), R-13.

## Conventions (observed)

- One `.cpp` file per algorithm or problem, each with its own `main()`.
- Every source file has `using namespace std;`.
- The three sum and Kadane files open with a block comment that names the technique, its complexity and an example. The three Problem Set 1 files have no such comment.
- Graph state lives in global arrays with fixed sizes.
- File names mix spaces (for example `Problem 1.cpp`) and underscores (for example `Suffix_sum.cpp`).
- Function names use camelCase in most files (`buildPrefixSum`, `kadaneWithIndices`).

**Evidence:** `.vscode/c_cpp_properties.json`, `.vscode/tasks.json`, `tests/algorithms_tests.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/Kadans.cpp`, `README.md`
