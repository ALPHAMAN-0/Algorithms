# C4 Deployment: developer machine (supplementary)

The repository has no deployment evidence: no Dockerfile, no compose file, no hosting configuration and no CI workflow. The diagram shows how the programs run locally: the learner compiles a program with the C++ compiler and runs it in a terminal. Production hosting does not exist.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    subgraph dev ["Developer machine [Deployment node: local computer with a C++17 compiler]"]
        ps1I["<b>Problem Set 1 Programs</b><br/>[Container: compiled executables]"]
        sumI["<b>SUM Algorithms Programs</b><br/>[Container: compiled executables]"]
        harnessI["<b>Test Harness</b><br/>[Container: compiled test executable]"]
    end

    learner -->|"Runs in the terminal using<br/>[stdin and stdout]"| ps1I
    learner -->|"Runs in the terminal using<br/>[stdout]"| sumI
    learner -->|"Runs in the terminal using<br/>[stdout]"| harnessI

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class learner c4person
    class ps1I,sumI,harnessI c4container
    style dev fill:none,stroke:#444444
```

## Deployment nodes

| Node | Environment | Containers on it | Evidence |
|------|-------------|------------------|----------|
| Developer machine | Local computer. The editor settings are for macOS (inferred from the absolute paths in `.vscode/tasks.json`). | Problem Set 1 Programs, SUM Algorithms Programs, Test Harness, each as compiled executables that are not committed. | `.vscode/tasks.json`, `.gitignore` |

The executables are built with the commands in [arc42 §7](../02-arc42/07-deployment-view.md#build-and-run). They are removed after a run, or ignored by `.gitignore`.

**Evidence:** `.vscode/tasks.json`, `.vscode/settings.json`, `.gitignore`, `tests/algorithms_tests.cpp`
