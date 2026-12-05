# Architectural Decision Records

One decision per file, numbered sequentially, never reused.
Skeleton: [`template.md`](template.md). Process rules: `AGENTS.md` §9.

## Index

| ID | Title | Status |
|---|---|---|
| [0001](0001-documentation-first-pinned-research.md) | Documentation-first development with pinned Goose research | Accepted |
| [0002](0002-windows-x64-primary-validation-platform.md) | Windows x64 as the primary validation platform | Accepted |
| [0003](0003-author-2d-collision-in-goose.md) | Author 2D collision in Goose instead of using `physics` | Proposed |

## What does not belong here

- Open design questions → `docs/architecture/overview.md` §Open questions.
- Planned work → `ROADMAP.md`.
- Current progress → `STATUS.md`.
- Unvalidated numeric targets (framerate, sprite counts) → milestone acceptance
  criteria, not decisions.

## Status lifecycle

`Proposed` → `Accepted` (when the validating task passes) → optionally
`Superseded by NNNN`. A decision can also be `Rejected`. Technical decisions
must not be `Accepted` before experimental validation, except constraints that
leave no real alternative; in that case say so under Alternatives.