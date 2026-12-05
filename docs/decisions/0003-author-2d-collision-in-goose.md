# 0003 — Author 2D collision in Goose instead of using `physics`

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** founding project architect
- **Related:** [`../architecture/overview.md`](../architecture/overview.md),
  [`../research/goose/standard-library.md`](../research/goose/standard-library.md),
  [`../../ROADMAP.md`](../../ROADMAP.md) M7

## Context

**Fact (research):** Goose's `physics` package is an optional rigid-body API
over Box3D, in the separate `goose_physics` package, using metres/kilograms/
seconds and defaulting gravity to -10 on **y** in a world with no built-in up
direction (`standard-library.md#physics`). Its shapes, joints, character mover,
and queries are 3D. The docs document **no 2D physics API**
(`limitations-and-open-questions.md`, "Documented engine-package constraints").

**Fact (research):** `31_mini_doom` implements its collision in-sample as 2D
map-plane collision and does not use a physics world
(`samples-and-idioms.md#what-the-game-samples-actually-implement`).

**Fact (research):** native packages are outside worker isolation and their
main-thread rules differ; `physics` is documented main-thread.

**Inference:** For 2D games, a Box3D rigid-body world used with one locked axis
is possible in principle, but adds a heavyweight native dependency, a 3D
type system (`physics::float3`, `Quat`, `Transform`) that does not convert
implicitly to `vec`/`quat`, and a broad feature surface (nine joint kinds,
hulls, height fields, recordings) with no 2D-specific guarantees.

## Decision

Gosforge will implement its 2D collision and motion system in Goose
(`engine/physics2d`) rather than wrapping the 3D `physics` package.

Planned shape (proposal, refine in M7): uniform-grid broad phase over
preallocated fixed arrays; AABB and circle narrow phase; swept tests for fast
bodies; positional correction with restitution/friction; trigger volumes;
deterministic iteration order tied to the fixed step.

## Alternatives

- **Wrap `physics` (Box3D) with a 2D lock.** Rejected for the default path:
  3D rigid-body semantics, types, and main-thread native cost for a problem
  that 2D games usually solve cheaply. Reconsider only if a project needs full
  rigid-body dynamics with joints in 2D.
- **Third-party 2D C library via `extern fn`.** Rejected for now: adds an
  unvalidated native dependency, ABI/layout risk (Goose structs are packed, not
  naturally aligned; generated C names are not a stable ABI), and
  platform-specific build work before the base engine exists. Could be recorded
  as a new ADR later if Goose-side collision proves too slow.
- **No collision system; games roll their own.** Rejected: collision is a core
  engine capability across the roadmap (M7) and every 2D game needs some form.

## Consequences

- Positive: no `goose_physics` or Box3D native dependency; fewer link flags and
  platform unknowns.
- Positive: the system follows Goose's memory model directly — fixed arrays,
  caller-owned scratch, deterministic order.
- Negative: Gosforge owns correctness and performance for collision, including
  tunneling and resting-stability edge cases.
- Negative: no rigid-body joints/dynamics in 2D unless separately designed.
- Follow-up: M7 must record benchmarks (1k dynamic + 1k static bodies) and a
  determinism replay test before this ADR becomes `Accepted`.
- Validation: `docs/milestones/M0-first-validation.md` P1 does **not** validate
  this; M7 does. Until then the status stays `Proposed`.

## Status history

| Date | Change | By |
|---|---|---|
| 2026-12-05 | Created as Proposed | founding architect |