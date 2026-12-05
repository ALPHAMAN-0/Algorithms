# Algorithms: documentation

The Algorithms repository is a set of standalone C++17 exercise programs from a university algorithms course: the longest common subsequence, breadth-first and depth-first search on small graphs, and prefix, suffix and Kadane sums. Each program reads its input from the keyboard or from fixed values in its code, and prints its result to the terminal. The root [README](../README.md) describes the exercises and how to get them.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [C4 Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) and [arc42 §11 Risks](02-arc42/11-risks-and-technical-debt.md) |
| Running the programs | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside this `docs/` folder. They are early working notes, partly out of date, and not part of this set. Known gaps in them are listed in [arc42 §11](02-arc42/11-risks-and-technical-debt.md) (R-13 and R-17).

- [README.md](../README.md): the repository overview and the run steps.
- [ARCHITECTURE.md](../ARCHITECTURE.md): an earlier architecture note.
- [CLAUDE.md](../CLAUDE.md): notes for AI coding tools.
- [Problem_Set_1.md](../Problem_Set_1.md): a short note on the Problem Set 1 folder.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `197216c` | Whole repository. Migrated from the 2026-12-05 layout: arc42, ADRs and RTM moved into the numbered folders and converted. The C4 model, the Docs as Code guide and this index were added. |
