# M0 — First validation milestone

This document defines **M0 tasks** and the **P1 vertical slice**. It is the
executable detail behind `ROADMAP.md` M0 and P1, and the thing `STATUS.md`
reports against.

Nothing here is implemented. Each task is independently verifiable: it has a
command, an observable result, and a pass/fail rule. Tasks may be reordered only
where dependencies allow.

Evidence for each task is recorded in `docs/milestones/M0-evidence.md` as it is
performed. Do not mark a task passed without pasted command output.

## Language-fact basis

Every verification program below must use only facilities documented in
`docs/research/goose/`. The relevant facts:

- `gfx` lifecycle: `open`, `frame`, `quit`, `flush`, `error`, `screen_size`,
  `delta_time`, `begin_screen`, `end_pass`/`begin_pass`
  (`standard-library.md#gfx`).
- Input: keyboard by SDL key name, mouse, raw ordered `events()`
  (`standard-library.md#gfx`).
- Textures: `load_texture` supports PNG/BMP; render targets and readback exist
  (`standard-library.md#gfx`).
- `mat::ortho` has a four-argument form with near -1/far 1 for 2D; `gfx` clip
  space is y-up, depth 0..1, texture origin top-left (`standard-library.md#gfx`,
  `type-system.md`).
- Fixed-step accumulator over `delta_time()` is the documented sample pattern
  (`samples-and-idioms.md`).
- `goose run` cannot run threaded programs and is not the shipping path;
  `goose build` uses a native C compiler (`toolchain.md`).
- Native link flags: `goose --gfx-link msvc|cc` (`toolchain.md`).

If a needed API is missing from these notes, stop and record it as an UNKNOWN
(`AGENTS.md` §3.1, §11) rather than guessing.

---

## M0.0 — Documentation bootstrap

**Objective:** Establish the project contract, roadmap, status, architecture
proposal, ADR process, and the milestone breakdown itself.

**Tasks**

- Write `AGENTS.md`, `ROADMAP.md`, `STATUS.md`, `README.md`.
- Write `docs/architecture/overview.md`.
- Write `docs/decisions/` README, template, and the decisions actually made.
- Write this document.

**Verification:** all listed files exist and are internally consistent; no
research file modified.

**Pass rule:** `git status` shows only added documentation; every cross-link in
the new documents resolves to an existing path.

**Status:** Done (2026-12-05).

---

## M0.1 — Install and pin the Goose toolchain

**Objective:** Have a working Goose compiler on the primary platform, pinned.

**Tasks**

1. Obtain a Goose release (or build from source) for Windows x64 at or after
   upstream commit `3fcfb2fd38d8b96d21d7e6baa32c666ce0d60d22`.
2. Add it to `PATH`.
3. Record version and environment.
4. Write the pinned identifier to `.goose-version`.
5. Add `.goose-version` to the documentation map in `AGENTS.md` §12 if the file
   becomes load-bearing.

**Commands**

```
goose version
goose toolchain
goose help build
```

**Pass rule:** `goose version` succeeds; `goose toolchain` output is pasted into
the evidence file and shows the C compiler, CMake, git, built-in packages, and
`GOOSE_HOME`. Blocker 1 in `STATUS.md` is removed.

**Status:** Blocked — compiler not installed on the host (see `STATUS.md`).

**Risk note:** If the release has no `gfx` support, M0.2 fails early. Check
`goose toolchain`'s built-in package list before attempting M0.2.

---

## M0.2 — Verify the `gfx` native dependency chain

**Objective:** Prove that the installed compiler can actually build and run
`gfx` programs, not merely typecheck them.

**Tasks**

1. Write the smallest possible `gfx` program: import `gfx`, `open` a window,
   one `frame`, `quit`. No rendering.
2. Run `goose check` on it.
3. Run `goose run` on it.
4. Run `goose build` on it, then execute the binary.
5. Inspect `goose build --dry-run` output to learn the exact native link
   commands.
6. Record whether `--gfx-link msvc` or `--gfx-link cc` is required for the
   MinGW `gcc` toolchain present.

**Commands**

```
goose check m0_window.goose
goose run   m0_window.goose
goose build m0_window.goose --dry-run
goose build m0_window.goose
./m0_window.exe
```

**Pass rule:** `check` passes, and at least one of `run`/`build`+execute opens a
window and exits with code 0. The dry-run command line is recorded verbatim.

**Status:** Planned.

**Known UNKNOWN:** whether a stock Goose binary includes SDL3/`gfx`.

---

## M0.3 — Window lifecycle and clean shutdown

**Objective:** Verify open → frames → close without leaks, aborts, or hangs,
including the zero-size-screen early exit from the official samples.

**Tasks**

1. Extend the M0.2 program to run N frames (fixed count, not until-close) and
   exit.
2. Log `screen_size()` each frame; exit early when it reports zero.
3. Verify `quit`/`flush` ordering and that the process returns 0.
4. Repeat with the window closed by the user mid-run.
5. Time the run to check for a startup hang or a busy-spin loop.

**Pass rule:** every run exits non-zero-free within a bounded wall-clock time;
no abort text; the early-exit path is exercised at least once and recorded.

**Status:** Planned.

---

## M0.4 — Texture load, draw, and orthographic projection

**Objective:** Prove the riskiest rendering facts before committing to a 2D
renderer design: texture sampling direction, `ortho` convention, quad winding,
and vertex upload.

**Tasks**

1. Load a small PNG with `load_texture`; assert success and record the
   returned error/`check` behaviour on a missing file.
2. Build a quad in a grow-only array, upload via `bytes_of`, draw with a
   minimal pipeline and embedded shader.
3. Draw at 1:1 zoom and compare against the source image using
   `screenshot`/readback. Record whether vertical UV flipping is needed.
4. Apply `mat::ortho(0, width, 0, height, -1, 1)` and record which y direction
   appears on screen.
5. Resize the window and verify the quad stays anchored as expected with a
   recomputed projection.

**Pass rule:** a drawn quad reproduces the source texture within a documented
tolerance; the texture-origin and y-axis findings are recorded as facts in the
evidence file; resize behaviour is described precisely.

**Status:** Planned.

**Why this is a gate:** M2's camera, batching, and atlas code all depend on
these answers, and the research marks the exact combination UNKNOWN.

---

## M0.5 — Input and fixed-step loop

**Objective:** Verify the two runtime behaviours every later milestone assumes:
input polling and a deterministic accumulator.

**Tasks**

1. Read keyboard state by SDL key name; log press/hold/release transitions for
   one key.
2. Handle focus loss (`events()` or focus API) and record what happens to held
   keys.
3. Implement the accumulator pattern over `delta_time()`, clamped (record the
   clamp used), and log step count per frame.
4. Print step counts for a 5-second run and check the count is close to
   `duration × step_rate` with a stated tolerance.
5. Simulate a stall (e.g. sleep or heavy work) and confirm the clamp prevents a
   catch-up storm.

**Pass rule:** transitions are logged correctly for press/hold/release and
focus loss; step count over a known duration is within the documented
tolerance; clamped stall does not produce unbounded steps.

**Status:** Planned.

---

## M0.6 — Build gate on the primary platform

**Objective:** Establish the exact, repeatable commands that later milestones
will use as their build gate.

**Tasks**

1. Combine M0.2–M0.5 findings into `examples/p1-vertical-slice.goose` (P1 below).
2. Run `goose check`, `goose build`, and the binary.
3. Record the C compiler family and version used for the build.
4. Write the commands into `tools/build.sh` and `tools/test.sh` (or the
   documented equivalent for the current phase).
5. Confirm a clean rebuild works after deleting build artifacts.

**Pass rule:** from a clean tree, the documented two commands reproduce a
running binary; compiler family/version is recorded; no manual steps are
undocumented.

**Status:** Planned.

---

## M0.7 — Toolchain knobs we intend to rely on

**Objective:** Verify the flags the engine plans to use, so later milestones do
not discover them late.

**Tasks**

1. `--debug` (overflow/cast-range/tag checks) on the validation program.
2. `-O0`/`-O2` (Goose inlining) and note the effect on build time and runtime
   step timing.
3. `--stack-reserve` at a smaller value; observe failure mode.
4. `--stacks` and `--stats`; record output shape.
5. `-g` build; locate the generated `.debug.json` and note what a debugging
   workflow would look like.

**Pass rule:** each flag's observed effect is recorded; at least one stack
exhaustion behaviour is documented with its message; debug build produces the
documented artifacts.

**Status:** Planned.

---

## P1 — First playable vertical slice

**Objective:** A minimal 2D application that proves the platform end to end.

Required capabilities (each independently checkable):

| # | Capability | Check |
|---|---|---|
| 1 | Initialize Goose and the graphics subsystem | `gfx::open` succeeds; errors are captured, not ignored |
| 2 | Open a window | window is created with expected size and is resizable per config |
| 3 | Render a texture | loaded PNG draws at a known position (screenshot/readback check) |
| 4 | Render and move a 2D sprite | sprite position changes deterministically with input or scripted input |
| 5 | Handle keyboard input | documented key transitions drive movement; focus loss handled |
| 6 | Stable game loop | fixed-step accumulator with clamp; step count matches duration within tolerance; no busy spin |
| 7 | Build on the primary platform | `goose check` + `goose build` produce a working Windows x64 binary |

**Scope:** one file (or one small set), one texture, one moving sprite, no
engine abstractions beyond what M0/M1 has proven, no physics, no audio, no
scene system.

**Dependencies:** M0.1–M0.6.

**Acceptance criteria**

1. All seven capabilities pass with recorded evidence.
2. The program exits cleanly with code 0 in every documented scenario,
   including user-closed window.
3. `goose check` and `goose build` both pass with recorded output.
4. Frame-time and step-count observations are recorded; startup and shutdown are
   bounded.
5. `STATUS.md` and `ROADMAP.md` list P1 as Done only after 1–4 hold.

**Status:** Planned.

---

## Suggested order

M0.1 → M0.2 → M0.3 → M0.5 (input/loop can precede rendering; it needs only a
window) → M0.4 → M0.6 → M0.7 → P1.

M0.5 depends only on a window, not on a renderer, so it can run in parallel with
the rendering investigations if a second agent is available.

## What M0 deliberately does not do

- No engine module structure beyond throwaway validation programs.
- No sprite batcher, camera class, resource registry, or scene system.
- No second platform.
- No asset pipeline beyond loading one PNG.
- No performance claims.

Those belong to M1 onward and must not be smuggled into M0 deliverables.