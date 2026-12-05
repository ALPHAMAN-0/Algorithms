# 3. Context and scope

This section says who and what the system talks to, and where its boundary lies.

## Business context

The repository is used by one learner, who edits the code in VS Code, compiles it and runs it in a terminal. The lab assignment defines the expected inputs and outputs. The code is public on GitHub.

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Learner | Keyboard input: two strings (LCS), a vertex count, edges and a source vertex (BFS and DFS). The sum and Kadane programs take fixed values from the code and read nothing. | Printed text in the terminal. |
| Lab assignment (`Problem Set 1/AIUB Lab Task Final.pdf`) | Example inputs and outputs, and the rules. | Defines the required behaviour. |
| Editor (VS Code, `.vscode/`) | Source files and task settings. | Compiles and runs the active file. |
| Compiler (clang++ or g++) | Source files. | Executable program. |

Out of scope: user accounts, storage, network calls and deployment.

## Technical context

The C4 context diagram is in [C4 Level 1: System Context](../03-c4-model/01-system-context.md). It shows the learner, the maintainer, the system, the C++ compiler and VS Code.

## Technical interfaces

| Interface | Form |
|-----------|------|
| Standard input and output | Text typed or piped into `cin`, and text printed with `cout`. Used by the three interactive programs (Problem 1, Problem 2 and Problem 3). |
| Exit code | Returns 1 after an input error (Problem 2 and Problem 3). Returns 0 otherwise. |
| Compiler command line | Compiles one file, or the test file, with `g++` or `clang++`. |
| VS Code tasks | Defined in `.vscode/tasks.json`. They run the compiler on the active file. |

## Scope

- Inside the system: the six programs, the test harness and the editor build settings.
- Outside the system: the lab's marking, the course platform, the GitHub hosting and the compiler and editor themselves.

**Evidence:** `Problem Set 1/AIUB Lab Task Final.pdf`, `.vscode/tasks.json`, `.vscode/launch.json`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `tests/algorithms_tests.cpp`
