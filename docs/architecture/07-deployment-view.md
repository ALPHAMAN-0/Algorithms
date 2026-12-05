# 7. Deployment view

## Hosting and deployment
Not applicable: the programs are not deployed. There is no server, container, cloud service or scheduled job. Each program runs on the learner's machine after it is compiled.

## Environment variables
None. The code and the build settings do not read any environment variable (observed).

## Build and run

The commands below come from the test file header and the VS Code tasks. They have not been run as part of this documentation.

Compile and run one program. Run these from the repository root, and remove the executable afterwards. The `.gitignore` file covers only the three Problem Set 1 executables and files with the out and exe extensions.

```bash
g++ -std=c++17 -g "Problem Set 1/Problem 2.cpp" -o problem2
./problem2
rm problem2
```

Build and run the self-checking harness. Run it from the repository root.

```bash
g++ -std=c++17 tests/algorithms_tests.cpp -o tests/algorithms_tests.out && ./tests/algorithms_tests.out
```

The expected last line is a count of passed checks in the form "N/N checks passed". The exit code is 0 when all checks pass.

## VS Code tasks (macOS)
- "C/C++: clang++ build active file" runs the system clang++ (/usr/bin/clang++) on the active file. It is the default build task.
- "C/C++: clang build active file" runs the Homebrew LLVM clang (/opt/homebrew/opt/llvm/bin/clang).
- "C/C++: Build and Run" runs g++, then runs the program and deletes the executable.
- "C/C++: Run" in `.vscode/launch.json` uses lldb and builds with the clang++ task first.

`.vscode/launch.json` also has entries for Go, Python, Java, C# and Node.js. The repository has no such code. These entries come from a template (inferred).

## Artifacts
No artifacts are published. Executables are created only on the local machine and are not committed.
