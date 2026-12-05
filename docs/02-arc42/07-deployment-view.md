# 7. Deployment view

This section describes how the programs are built and run. Nothing is deployed to a server.

## Hosting and deployment

Not applicable: the programs are not deployed. There is no server, container, cloud service, CI workflow or scheduled job. Each program is compiled on the learner's machine and runs in a terminal. The [C4 deployment diagram](../03-c4-model/05-deployment.md) shows this local setup.

## Environments

Only one environment is visible: the developer machine. The editor settings are for macOS (see [section 2](02-architecture-constraints.md)). No production environment is defined.

## Build and run

The commands below come from the test file header and the VS Code tasks. They were not run for this document.

Compile and run one program from the repository root, then remove the executable.

```bash
g++ -std=c++17 -g "Problem Set 1/Problem 2.cpp" -o problem2
./problem2
rm problem2
```

Build and run the self-checking harness from the repository root.

```bash
g++ -std=c++17 tests/algorithms_tests.cpp -o tests/algorithms_tests.out && ./tests/algorithms_tests.out
```

The last line of output has the form "N/N checks passed". The exit code is 0 when all checks pass, and 1 when any check fails.

## VS Code tasks (macOS)

- "C/C++: clang++ build active file" runs `/usr/bin/clang++` on the active file. It is the default build task.
- "C/C++: clang build active file" runs the Homebrew LLVM clang.
- "C/C++: Build and Run" runs `g++`, then runs the program and deletes the executable.
- "C/C++: Cleanup" deletes the executable and its `.dSYM` folder.
- "C/C++: Run" in `.vscode/launch.json` uses lldb, and builds with the clang++ task first.

`.vscode/launch.json` also has entries for Go, Python, Java, C# and Node.js. The repository has no such code. These entries come from a template (inferred).

## Artifacts

No artifacts are published. Executables are created only on the local machine. `.gitignore` covers `*.out`, `*.exe`, `*.dSYM/` and the three Problem Set 1 executables, which have no extension.

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| None | The code and the build settings do not read any environment variable (observed). | Not applicable |

**Evidence:** `.vscode/tasks.json`, `.vscode/launch.json`, `.vscode/settings.json`, `.gitignore`, `tests/algorithms_tests.cpp`, `Problem Set 1/Problem 2.cpp`
