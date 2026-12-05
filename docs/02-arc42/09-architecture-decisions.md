# 9. Architecture decisions

Every significant decision is recorded as a MADR file in the [ADR folder](../04-adr/README.md). The table lists each one, and new decisions are added the same way (see the [ADR index](../04-adr/README.md#adding-a-decision)).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-standalone-cpp-files-without-build-system.md) | Keep each exercise as a standalone C++ file with no build system | accepted | 2026-01-11 |
| [0003](../04-adr/0003-fixed-size-arrays-and-own-queue-and-stack.md) | Use fixed-size arrays and an own queue and stack for the graph problems | accepted | 2026-01-11 |
| [0004](../04-adr/0004-self-checking-test-harness.md) | Test with one self-checking harness that includes the sources unchanged | accepted | 2026-11-25 |

The dates are the earliest git evidence for each decision (backfilled, see each ADR's "More Information").

**Evidence:** `docs/04-adr/README.md`, `docs/04-adr/0001-use-markdown-architectural-decision-records.md`, `docs/04-adr/0002-standalone-cpp-files-without-build-system.md`, `docs/04-adr/0003-fixed-size-arrays-and-own-queue-and-stack.md`, `docs/04-adr/0004-self-checking-test-harness.md`
