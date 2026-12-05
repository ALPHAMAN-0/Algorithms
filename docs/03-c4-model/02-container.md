# C4 Level 2: Container, Algorithms Exercises

This diagram zooms into the Algorithms Exercises box. It shows the four containers inside it, and the people and external tools around them. It is for technical people.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    compiler["<b>C++ Compiler</b><br/>[External System: clang++ or g++]"]
    editor["<b>VS Code</b><br/>[External System]"]
    subgraph boundary ["Algorithms Exercises [Software System]"]
        ps1["<b>Problem Set 1 Programs</b><br/>[Container: C++17 console programs]<br/>LCS, BFS and DFS exercises"]
        sum["<b>SUM Algorithms Programs</b><br/>[Container: C++17 console programs]<br/>Prefix sum, suffix sum and Kadane demonstrations"]
        harness["<b>Test Harness</b><br/>[Container: C++17 console program]<br/>Checks the functions and the printed output"]
        tasks["<b>Editor Build Tasks</b><br/>[Container: VS Code tasks.json]<br/>Compiles and runs the active file"]
    end

    learner -->|"Types input and reads output using<br/>[stdin and stdout]"| ps1
    learner -->|"Reads the printed output of<br/>[stdout]"| sum
    maintainer -->|"Builds and runs using<br/>[g++ command line]"| harness
    maintainer -->|"Runs the build tasks in<br/>[VS Code]"| editor
    editor -->|"Starts the build in<br/>[shell]"| tasks
    harness -->|"Includes and calls the functions of<br/>[C++ include]"| ps1
    harness -->|"Includes and calls the functions of<br/>[C++ include]"| sum
    tasks -->|"Runs the compiler on the active file using<br/>[shell command]"| compiler
    compiler -->|"Builds the executables from<br/>[C++17 source]"| ps1
    compiler -->|"Builds the executables from<br/>[C++17 source]"| sum

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class ps1,sum,harness,tasks c4container
    class compiler,editor c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Problem Set 1 Programs | Container | C++17 console programs, one `main()` per file | Solve the three lab problems: LCS, BFS and DFS. |
| SUM Algorithms Programs | Container | C++17 console programs, one `main()` per file | Show prefix sums, suffix sums and Kadane's algorithm. |
| Test Harness | Container | C++17 console program | Check the functions and the printed output of all six programs. |
| Editor Build Tasks | Container | VS Code `tasks.json` and `launch.json` | Compile and run the active file from the editor. |
| Learner | Person | Terminal | Runs the programs. |
| Maintainer | Person | Git, VS Code | Builds and tests the code. |
| C++ Compiler | External system | clang++ or g++ | Builds the executables. |
| VS Code | External system | Editor | Runs the build tasks. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Problem Set 1 Programs | Types the input and reads the output | stdin and stdout |
| Learner | SUM Algorithms Programs | Reads the printed output | stdout |
| Maintainer | Test Harness | Builds and runs the checks | g++ command line |
| Maintainer | VS Code | Runs the build tasks | VS Code |
| VS Code | Editor Build Tasks | Starts the build | Shell |
| Test Harness | Problem Set 1 Programs | Includes the sources and calls their functions | C++ include |
| Test Harness | SUM Algorithms Programs | Includes the sources and calls their functions | C++ include |
| Editor Build Tasks | C++ Compiler | Compiles the active file | Shell command |
| C++ Compiler | Problem Set 1 Programs | Builds the executables | C++17 source |
| C++ Compiler | SUM Algorithms Programs | Builds the executables | C++17 source |

The containers share no data. Each one runs on its own, and the only shared resource is the standard output.

**Evidence:** `Problem Set 1/Problem 1.cpp`, `Problem Set 1/Problem 2.cpp`, `Problem Set 1/Problem 3.cpp`, `SUM Algorithms/Kadans.cpp`, `SUM Algorithms/prefix_Sum.cpp`, `SUM Algorithms/Suffix_sum.cpp`, `tests/algorithms_tests.cpp`, `.vscode/tasks.json`, `.vscode/launch.json`
