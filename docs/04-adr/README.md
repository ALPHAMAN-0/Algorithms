# Architecture Decision Records

This folder records the significant technical decisions of the Algorithms repository in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. Accepted records are not rewritten. A changed decision gets a new record that supersedes the old one.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-standalone-cpp-files-without-build-system.md) | Keep each exercise as a standalone C++ file with no build system | accepted | 2026-01-11 |
| [0003](0003-fixed-size-arrays-and-own-queue-and-stack.md) | Use fixed-size arrays and an own queue and stack for the graph problems | accepted | 2026-01-11 |
| [0004](0004-self-checking-test-harness.md) | Test with one self-checking harness that includes the sources unchanged | accepted | 2026-11-25 |

The dates are the earliest git evidence for each decision. ADR-0002 to ADR-0004 were written from the code on 2026-12-05 and converted to MADR on 2026-12-06. The original reasoning was not recorded, so points marked `(inferred)` in each record are reconstructed.

The [template](template.md) is the blank MADR 4.0 form. The decisions are also listed in [arc42 §9](../02-arc42/09-architecture-decisions.md).

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title-in-kebab-case.md`.
2. Fill it in with `status: proposed`, and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged. Add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new record and set the old one to `superseded by ADR-NNNN`. Do not edit the content of the old record.
