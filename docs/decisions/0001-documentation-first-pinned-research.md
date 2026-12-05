# 0001 — Documentation-first development with pinned Goose research

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** founding project architect
- **Related:** [`../research/goose/overview.md`](../research/goose/overview.md),
  [`../../AGENTS.md`](../../AGENTS.md) §4, §9

## Context

Gosforge is developed by multiple AI coding agents and humans working
asynchronously on a language that is young, sparsely documented in the wild, and
easy to misread by analogy with Rust or C. The available authoritative material
is a research pass pinned to one upstream commit
(`3fcfb2fd38d8b96d21d7e6baa32c666ce0d60d22`), which explicitly separates
**Fact**, **Inference**, and **UNKNOWN**.

Without a fixed convention, agents would invent Goose APIs, silently promote an
inference to a fact, and drift apart. Documentation would lag behind code.

## Decision

Development is documentation-first and research-pinned:

1. `docs/research/goose/` is the primary language reference and is treated as
   immutable except for additive refresh work that re-pins a commit and cites
   its source.
2. Any statement about Goose is one of Fact (cited), Inference (labelled), or
   UNKNOWN (not established).
3. Architectural choices are recorded as ADRs before the code that depends on
   them; unvalidated choices are `Proposed`, not `Accepted`.
4. `STATUS.md` is the only file that claims current progress, and it requires
   command evidence.
5. Work that adds scope updates `ROADMAP.md`; work that changes a decision
   writes a new ADR.

## Alternatives

- **Code-first with retrospective docs.** Rejected: agents cannot detect
  invented Goose semantics without a written source of truth, and the failure
  mode is silent — the program may typecheck against an API that does not exist
  only after a long debugging detour.
- **Wiki/external docs.** Rejected: not in the repository, not reviewable in
  the same commit, not available offline to agents.
- **Free-form docs without confidence labels.** Rejected: the research already
  distinguishes facts from unknowns; collapsing that distinction is how
  assumptions get laundered into "requirements".
- **Re-researching Goose per task.** Rejected: expensive and produces
  inconsistent conclusions across agents.

## Consequences

- Positive: agents share one verifiable reference; wrong assumptions are
  visible as missing citations; upgrades are auditable.
- Positive: a new contributor can reconstruct why the project looks the way it
  does.
- Negative: documentation overhead on every change; slow start before code
  exists.
- Negative: the pinned research itself can go stale relative to upstream Goose.
  Mitigated by the refresh rule in `AGENTS.md` and M13's documentation audit.
- Follow-up: M0.1 must pin the compiler version in `.goose-version` so research
  and toolchain drift are tracked together.
- Validation: process decision; validated by review, not by a build command.