# arc42 architecture documentation

**Last updated:** 2026-12-06 (commit `197216c`)

The Algorithms repository is a set of standalone C++17 exercise programs from a university algorithms course (Fall 25-26, as the assignment PDF states). It also has a self-checking test file and VS Code settings. It has no service, no database and no deployment. Each program reads its input from the keyboard or from fixed values in its code, and prints its result to the terminal.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The six exercise programs, their features, four quality goals and the stakeholders. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | C++17 and the standard library only, no build system, fixed array sizes, console only. |
| 3 | [Context and scope](03-context-and-scope.md) | A learner at a terminal, the editor, the C++ compiler and the assignment. |
| 4 | [Solution strategy](04-solution-strategy.md) | Small standalone files, own queue and stack, fixed arrays, one test harness. |
| 5 | [Building block view](05-building-block-view.md) | Problem Set 1 Programs, SUM Algorithms Programs, Test Harness and the editor settings. |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: LCS, BFS with input checks, DFS edge types and the test run. |
| 7 | [Deployment view](07-deployment-view.md) | Not deployed: each program is compiled and run on the learner's machine. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Input checks, error exits, console output, global state and testing. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Four MADR records, all accepted. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and seven quality scenarios. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known defects and gaps found by reading the code, most serious first. |
| 12 | [Glossary](12-glossary.md) | Algorithm terms and the acronyms used in these docs. |

The C4 diagrams are in [03-c4-model](../03-c4-model/README.md). The decisions are in the [ADR index](../04-adr/README.md). The requirements are in the [traceability matrix](../05-rtm/README.md).

## Quick tour

For a ten-minute overview, read §1, §3, §4 and §5, then the [C4 Level 2 container diagram](../03-c4-model/02-container.md).

**Evidence:** `README.md`, `Problem Set 1/AIUB Lab Task Final.pdf`, `tests/algorithms_tests.cpp`
