# Algorithms: documentation index

This folder holds the architecture and requirements documentation for the Algorithms repository. The repository is a collection of C++ algorithm and data-structure exercises. See the root [README.md](../README.md) for the exercises and how to run them.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, sections 1 to 12 |
| [adr/](adr/README.md) | Architecture decision records (ADRs), the index and the blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: requirement, design, code, test and status |

Older root notes, written before this folder existed, are not part of this set: [ARCHITECTURE.md](../ARCHITECTURE.md) and [CLAUDE.md](../CLAUDE.md). Parts of them are out of date. See [section 11](architecture/11-risks-and-technical-debt.md).

## Docs as code

These rules apply to this repository.

- Docs live in the repository next to the code. They are Markdown files, and diagrams use Mermaid.
- A change that alters the structure, behaviour or requirements of the code updates the docs in the same pull request.
- A new architectural decision gets a new ADR. Do not rewrite an accepted ADR. To change a decision, write a new ADR that supersedes it, and mark the old one as superseded.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
- Keep the docs proportionate to the repository. Mark anything inferred from the code with "(inferred)".
- Every path written in backticks in these docs must exist in the repository.
