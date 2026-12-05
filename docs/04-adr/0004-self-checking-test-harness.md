---
status: accepted
date: 2026-11-25
decision-makers: project maintainers
---

# Test with one self-checking harness that includes the sources unchanged

## Context and Problem Statement

The repository has no test framework and no build manifest. Each source file has its own `main()`, so the functions and programs cannot be linked into one test binary without changes. The checks of all six programs must run with one command, and the student's source files must stay as they are. How should the programs be tested?

## Decision Drivers

* The source files are the submitted work and should not change.
* No dependency should need to be installed.
* One command should run all the checks.

## Considered Options

* One self-checking harness that includes the sources unchanged (chosen)
* Google Test or Catch2
* One test program per exercise
* Move each `main()` into a separate file

## Decision Outcome

Chosen option: "One self-checking harness that includes the sources unchanged", because the source files stay as they are, no dependency is needed, and one command runs the checks for all six programs.

### Consequences

* Good, because the source files stay unchanged.
* Good, because one command runs the checks, and no dependency is needed.
* Bad, because the macro rename and the include order are fragile. `#define main programMain` renames each `main`, and the standard headers used by the sources must be included first. The header comment of `tests/algorithms_tests.cpp` says so.
* Bad, because the global state is reset by hand between runs.
* Bad, because no continuous integration runs the harness, so a failing check is seen only when someone runs it.

### Confirmation

`tests/algorithms_tests.cpp` includes each source file in its own namespace, after `#define main programMain`. Its build command, given in its header, prints the number of passed checks and exits with 1 when a check fails. This document does not record a run of the harness.

## Pros and Cons of the Options

### Google Test or Catch2

* Good, because it gives standard assertion output and test discovery.
* Bad, because it is a dependency to install, and a build file to keep up to date. The repository has no manifest and no package setup (inferred).

### One test program per exercise

* Good, because each test is simple.
* Bad, because it means six builds and more files to maintain. One harness is simpler for a small repository (inferred).

### Move each `main()` into a separate file

* Good, because linking would be cleaner.
* Bad, because it changes the student's solutions. The source files are the submitted work (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `tests/algorithms_tests.cpp` (first added in commit `df4bc99`, 2026-11-25), with its header comment. The original reasoning was not recorded; points marked (inferred) are reconstructed. See the [ADR index](README.md) and [arc42 §8](../02-arc42/08-crosscutting-concepts.md#testing).
