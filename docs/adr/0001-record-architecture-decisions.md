# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown because no file in the repository records it.

## Context
The repository holds exercises, and their structure and choices are not written down in one place. Earlier notes exist at the root, in `ARCHITECTURE.md` and `CLAUDE.md`. They are plain notes and are partly out of date (see [section 11](../architecture/11-risks-and-technical-debt.md)). Later changes, such as a new exercise set or a new test approach, need a reason that a reader can find.

## Decision
We record architecture decisions as numbered ADRs in `docs/adr`, in the format of [template.md](template.md), based on the Nygard style from adr.github.io. An accepted ADR is not rewritten. A changed decision gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions only in the root notes
- **Pros**: One file, and it already exists at the root.
- **Cons**: No numbers, no status and no history of changes. Notes and decisions are mixed.
- **Why not**: (inferred) The root files are working notes, not a log of decisions.

### Alternative 2: Write no decisions down
- **Pros**: No upkeep.
- **Cons**: The reasons for choices, such as the own queue and the fixed arrays, live only in people's heads.
- **Why not**: (inferred) The repository is used for study and review, and there the reasons matter.

## Consequences
### Positive
- Each choice has a number, a status and a reason.
- A reader can see when a decision changed.

### Negative
- A change to the structure needs one more file to be written.

### Risks
- ADRs go out of date if contributors skip them. The [docs index](../README.md) asks for an ADR in the same pull request as the change.
