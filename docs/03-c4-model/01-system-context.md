# C4 Level 1: System Context, Algorithms Exercises

This diagram shows the Algorithms Exercises as one box, the two people who use it, and the external tools it depends on. It is for everyone.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs the programs and reads their output"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Writes, builds and tests the code"])
    system["<b>Algorithms Exercises</b><br/>[Software System]<br/>Six C++ exercise programs and their test harness"]
    compiler["<b>C++ Compiler</b><br/>[External System: clang++ or g++]<br/>Builds each program into an executable"]
    editor["<b>VS Code</b><br/>[External System]<br/>Editor with build and run tasks"]

    learner -->|"Types input and reads output using<br/>[terminal, stdin and stdout]"| system
    maintainer -->|"Edits and runs the tests using<br/>[source files and command line]"| system
    system -->|"Is compiled by<br/>[clang++ or g++ command line]"| compiler
    maintainer -->|"Builds and runs the active file using<br/>[VS Code tasks]"| editor
    editor -->|"Starts the compiler using<br/>[shell command]"| compiler

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class system c4system
    class compiler,editor c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Terminal | Runs the programs and types the input. |
| Maintainer | Person | Git, VS Code | Writes, builds and tests the code. |
| Algorithms Exercises | Software system | C++17 | Prints the results of six algorithm exercises. |
| C++ Compiler | External system | clang++ or g++ | Turns each source file into an executable. |
| VS Code | External system | Editor, JSON tasks | Runs the build and run tasks for the active file. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Algorithms Exercises | Types input and reads output | Terminal, stdin and stdout |
| Maintainer | Algorithms Exercises | Edits and runs the tests | Source files and command line |
| Algorithms Exercises | C++ Compiler | Is compiled by | clang++ or g++ command line |
| Maintainer | VS Code | Builds and runs the active file | VS Code tasks |
| VS Code | C++ Compiler | Starts the compiler | Shell command |

The system has no network connection, no database and no external service (observed).

**Evidence:** `README.md`, `tests/algorithms_tests.cpp`, `.vscode/tasks.json`, `.vscode/launch.json`, `Problem Set 1/Problem 2.cpp`
