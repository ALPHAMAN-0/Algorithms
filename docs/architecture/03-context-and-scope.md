# 3. Context and scope

## Business context
The repository is used by one learner or student, who edits the code in VS Code, compiles it and runs it in a terminal. The lab assignment defines the expected inputs and outputs. The code is public on GitHub.

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Learner | Keyboard input: two strings (LCS), a vertex count, edges and a source vertex (BFS and DFS). The sum and Kadane programs take fixed values from the code. | Printed text in the terminal |
| Lab assignment (`Problem Set 1/AIUB Lab Task Final.pdf`) | Example inputs and outputs, and the rules | Defines the required behaviour |
| Editor (VS Code, `.vscode/`) | Source files and task settings | Compiles and runs the active file |
| Compiler (clang++ or g++) | Source files | Executable program |

Out of scope: user accounts, storage, network calls and deployment.

## Technical context

```mermaid
flowchart LR
    Learner["Learner at a terminal"]
    Editor["VS Code with .vscode settings"]
    Compiler["clang++ or g++"]
    Programs["Six standalone C++ programs"]
    Harness["tests/algorithms_tests.cpp"]
    Learner -->|"edits and runs"| Editor
    Editor -->|"compiles the active file"| Compiler
    Compiler -->|"builds an executable"| Programs
    Learner -->|"types input and reads output"| Programs
    Learner -->|"builds and runs"| Harness
    Harness -->|"includes and calls"| Programs
```

## Technical interfaces

| Interface | Form |
|-----------|------|
| Standard input and output | Text typed or piped into `cin`, text printed with `cout`. Used by the three interactive programs (Problem 1, Problem 2 and Problem 3). |
| Exit code | Returns 1 after an input error (`Problem 2` and `Problem 3`). Returns 0 otherwise. |
| Compiler command line | Compiles one file, or the test file, with `g++` or `clang++`. |
| VS Code tasks | Defined in `.vscode/tasks.json`. They run the compiler on the active file. |
