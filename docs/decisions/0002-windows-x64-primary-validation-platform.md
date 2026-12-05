# 0002 — Windows x64 as the primary validation platform

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** founding project architect
- **Related:** [`../../ROADMAP.md`](../../ROADMAP.md) M0, M12,
  [`../../STATUS.md`](../../STATUS.md)

## Context

Gosforge must eventually build on Windows, Linux, and macOS. The research marks
the optional-package support matrix as UNKNOWN and states that `gfx` requires a
compiler built with the SDL3 submodule, with native link flags such as
`goose --gfx-link msvc|cc`.

The current development host is Windows 10 x64 (10.0.19045) running MSYS2/MINGW64
with `gcc` 16.2.0, CMake 4.4.4, and git available. No other platform was
available for inspection during foundation work. Validating three platforms at
once would triple the unknown surface before any engine code exists.

## Decision

Windows x64 is the primary validation platform for M0 and the P1 vertical
slice. Linux and macOS validation is deferred to M12, after the 2D renderer and
loop are proven. All acceptance criteria for M0/P1 are stated for Windows x64;
cross-platform claims are not made until M12 produces evidence.

## Alternatives

- **Linux-first.** Reasonable for toolchain familiarity, but not the host
  available now; would block validation on provisioning.
- **macOS-first.** Not available; would block.
- **All three simultaneously.** Rejected: multiplies UNKNOWNs (per-platform
  `gfx`/SDL behaviour, link flags, compiler families) before a single frame has
  been drawn.
- **Platform-agnostic development with CI-only verification.** Rejected for
  M0: a fast local loop is needed to debug the first window and texture, and
  `goose run` is a local convenience that CI cannot substitute for iteration.

## Consequences

- Positive: fastest path to a running window and a drawn sprite.
- Positive: toolchain decisions (MinGW `gcc` vs MSVC) are resolved once, early.
- Negative: a Windows-first renderer/input path may hide macOS/Linux issues
  until M12. Mitigated by keeping native-specific code confined to
  `src/platform/` and by M12's clean-checkout builds.
- Negative: documentation must be explicit that "works" currently means
  "works on Windows x64".
- Follow-up: M0.2 must record the exact C compiler family used and whether
  `msvc` or `cc` link flags are required. M12 owns the matrix.
- Validation: M0.2–M0.6 and P1, executed on Windows x64.