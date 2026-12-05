# ADR-0004: Test with one self-checking harness that includes the sources unchanged

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown because no file in the repository records it.

## Context
The repository has no test framework and no build manifest. Each source file has its own `main()`, so the functions and programs cannot be linked into one test binary without changes. The file `tests/algorithms_tests.cpp` checks the results of all six programs. Its header comment describes the approach and the compile command.

## Decision
`tests/algorithms_tests.cpp` includes each source file inside its own namespace, after `#define main programMain`, so that every file's `main()` is renamed. The tests call the functions directly. They run the interactive programs with `std::cin` and `std::cout` redirected to strings. The file prints the number of checks that passed, and it exits with code 1 when a check fails.

## Alternatives Considered
### Alternative 1: Google Test or Catch2
- **Pros**: Standard assertion output and test discovery.
- **Cons**: A dependency to install and a build file to keep up to date.
- **Why not**: (inferred) The repository has no manifest and no package setup.

### Alternative 2: One test program per exercise
- **Pros**: Each test is simple.
- **Cons**: Six builds and more files to maintain.
- **Why not**: (inferred) One harness is simpler for a small repository.

### Alternative 3: Move each main() into a separate file
- **Pros**: Cleaner linking.
- **Cons**: Changes the student's solutions.
- **Why not**: (inferred) The source files are the submitted work.

## Consequences
### Positive
- The source files stay unchanged.
- One command runs the checks for all six programs. No dependency is needed.

### Negative
- The macro rename and the include order are fragile. A standard header used by a source file must be included in the harness first. The header comment says so.
- Global state is reset by hand between runs.

### Risks
- No continuous integration runs the harness. A failing check is seen only when someone runs it.
