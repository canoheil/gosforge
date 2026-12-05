# ROADMAP.md — Gosforge

Incremental plan for building a 2D game engine in Goose.

Status values: `Done`, `In progress`, `Planned`, `Blocked`, `Deferred`.
Only `STATUS.md` claims day-to-day progress; this file owns scope and ordering.
A milestone is `Done` only when every acceptance criterion has recorded
evidence. Nothing below is `Done` except M0.0 (documentation bootstrap).

Facts used throughout are cited from `docs/research/goose/`. Where a plan
depends on something the research marks UNKNOWN, the milestone includes a
validation task before implementation.

## Overview

| ID | Milestone | Depends on | Status |
|---|---|---|---|
| M0 | Foundation and validation | — | In progress |
| M1 | Core engine shell | M0 | Planned |
| M2 | 2D rendering | M1 | Planned |
| M3 | Input | M1 | Planned |
| M4 | Resource management | M1 | Planned |
| M5 | Scene management | M2, M4 | Planned |
| M6 | Entity/component architecture | M4, M5 | Planned |
| M7 | 2D physics and collision | M6 | Planned |
| M8 | Animation | M2, M6 | Planned |
| M9 | Audio | M4 | Planned |
| M10 | Asset pipeline | M4 | Planned |
| M11 | Developer tools | M1, M2 | Planned |
| M12 | Cross-platform builds | M2, M9, M10 | Planned |
| M13 | Documentation and examples | M2+ | Planned |
| P1 | First playable vertical slice (prototype) | M0–M3 | Planned |

`P1` is the concrete validation target defined in
`docs/milestones/M0-first-validation.md`. It is deliberately *not* a full
engine; it is a single small application that exercises the riskiest pieces of
M0–M3 at once. Engine milestones M1–M13 continue after P1 proves the base.

---

## M0 — Foundation and validation

**Objective:** Make the project buildable, testable, and honest before writing
engine code. Establish that Goose and the optional `gfx` package actually run
on the primary development platform.

**Scope**

- Repository conventions, docs, ADR process (M0.0).
- Install/pin the Goose toolchain and record exact versions (M0.1).
- Verify native dependencies for `gfx`: SDL3 submodule build path, C compiler,
  CMake, git (M0.2). Includes resolving the shipped-MSVC-archive vs host-`gcc`
  link mismatch and automating the verified MinGW package rebuild.
- Verify window creation, one frame, clean shutdown (M0.3).
- Verify texture load and draw, orthographic projection (M0.4).
- Verify keyboard input and a fixed-step loop (M0.5).
- Verify `goose check` / `goose build` both pass on the sample program (M0.6).
- Verify the tuning knobs we intend to rely on: `--stack-reserve`, `-O`,
  `--debug`, `--dry-run` (M0.7).

**Explicitly out of scope:** engine abstractions, sprite batching, ECS,
physics, audio, asset formats.

**Dependencies:** none. This milestone is the gate for everything else.

**Acceptance criteria**

1. `docs/milestones/M0-first-validation.md` exists with one task per check and
   each task has a command and pass/fail rule.
2. A pinned Goose version/commit is recorded in `.goose-version` (or
   equivalent) and in `STATUS.md`.
3. `goose toolchain` output is pasted into the M0 evidence file.
4. The validation program opens a window, draws one texture and one moving
   sprite, reads keyboard input, runs a clamped fixed-step loop, and exits
   cleanly with code 0.
5. `goose check` and `goose build` both pass on that program with recorded
   commands and output.
6. Every UNKNOWN from the research that blocks P1 is either resolved with
   evidence or explicitly carried forward as a risk in `STATUS.md`.

**Status:** In progress. **M0.0 Done.** **M0.1 Done** — Goose v2026.5
installed, SHA-256 verified against the release `SHA256SUMS`, pinned in
`.goose-version`; tag `v2026.5` proven to be the exact commit the research is
pinned to; `goose toolchain` reports `built in: physics, gfx, audio, ui`;
window, frames, and Direct3D 12 verified in-process with an empty
`GOOSE_HOME`. Open gap: `goose build` of a `gfx` program fails against the
shipped MSVC-built package archives with the host `gcc` — a MinGW source
rebuild + manual link was proven to work. Native-link policy ADR required
before M0.2 automation. M0.2–M0.7 planned.

---

## M1 — Core engine shell

**Objective:** A reusable engine skeleton: application lifecycle, fixed-step
clock, frame orchestration, error conventions.

**Scope**

- `engine/app`: open/close `gfx`, `while gfx::frame()` loop, early exit on
  zero-size screen, focus-loss handling hooks.
- `engine/time`: fixed step (default 60 Hz), accumulator, clamped
  `delta_time()`, frame counter, interpolation alpha.
- `engine/error`: one project-wide failure convention over Goose's trailing
  `bool`/`T?`/`return … from` options (ADR required).
- Module import skeleton under the `src/engine/` layout proposed in
  `docs/architecture/overview.md`.

**Dependencies:** M0.

**Acceptance criteria**

- A program using only the engine shell opens a window, runs N fixed steps for
  a known wall-clock budget, renders nothing, and exits cleanly.
- The clock is deterministic in a seeded/headless mode: same step count for the
  same synthetic delta sequence.
- Long stall simulation (> `delta_time` clamp) produces a bounded catch-up
  without unbounded step accumulation.
- `goose check` and `goose build` pass; loop behaviour covered by a test.

**Status:** Planned.

---

## M2 — 2D rendering

**Objective:** A 2D renderer over `gfx` with camera, sprites, and layers.

**Scope**

- Orthographic camera using `mat`'s four-argument `ortho` (near -1, far 1),
  world↔screen transforms, viewport on resize.
- Quad/sprite batching: build vertex+index data per frame (grow-only `T[>..]`,
  uploaded with `bytes_of`), or persistent buffers with `update_buffer` —
  choice requires profiling (ADR).
- Texture atlas model, sampling/filtering policy, texture-origin assumptions
  verified against `gfx`'s top-left texture space.
- Layer/sort order, depth convention (0..1), tint, transform.
- Camera transform convention and y-axis direction (ADR: proposed y-up world
  to match `gfx` clip space; must be validated visually).
- Shader/pipeline wrapper with embedded shaders.

**Dependencies:** M1.

**Acceptance criteria**

- 10k quads from one atlas at 60 fps on the primary platform with measured
  frame time recorded.
- Sprite positions map exactly to screen pixels at 1:1 zoom, verified with a
  screenshot/readback comparison test.
- Resize keeps aspect and world scaling correct.
- Batching allocation does not grow unbounded across 10k frames (stack/frame
  scratch check).

**Status:** Planned.

---

## M3 — Input

**Objective:** Deterministic keyboard/mouse/gamepad state with action mapping.

**Scope**

- Edge/press/release state from `gfx` keyboard, mouse buttons/position/delta/
  wheel, scancodes, raw `events()`, text input.
- Focus-loss handling: drop held state, pause policy.
- Action/axis mapping layer; no runtime function pointers (maps are data).
- Mouse capture / relative mode helpers for later action games.

**Dependencies:** M1.

**Acceptance criteria**

- A test program asserts press/hold/release transitions across synthetic or
  scripted input, including focus loss.
- Action mapping resolves to engine actions deterministically.
- Input state never leaks between frames (test).

**Status:** Planned.

---

## M4 — Resource management

**Objective:** Stable handles for GPU and audio resources with liveness checks.

**Scope**

- Handle type with generation counter; `slot_pool<T>` based registries.
- Acquisition/release policy, double-release detection, stale-handle detection.
- Texture, sampler, pipeline, buffer, sound, and (later) atlas registries.
- Frame-scoped scratch arenas vs persistent resources.
- Explicit policy for pool `free` semantics (research: free does not end a
  lifetime).

**Dependencies:** M1.

**Acceptance criteria**

- A test frees and reuses slots and proves stale handles are rejected.
- No resource leak across a long run (counts stable).
- Registry API is thread-affinity documented; calling from a worker is a
  compile error where the underlying package enforces it.

**Status:** Planned.

---

## M5 — Scene management

**Objective:** Scene stack with enter/exit, transitions, and update/render.

**Scope**

- Scene as data + fixed-size callbacks chosen at compile time (no escaping
  closures, no runtime function pointers — research constraint).
- Push/pop/replace, pause of lower scenes, transition fades.
- Scene-owned resources and lifetimes; unload discipline.
- Deferred destruction queue applied at a safe frame boundary.

**Dependencies:** M2, M4.

**Acceptance criteria**

- Push/pop test leaves no leaked resources and no dangling scene pointers.
- Paused scenes receive no update but render as specified.
- Transition completes in a bounded, deterministic number of frames.

**Status:** Planned.

---

## M6 — Entity/component architecture

**Objective:** Preallocated entity storage with stable references and hot-path
layout that respects the Goose memory model.

**Scope**

- Structure-of-arrays component storage in fixed-size arrays; entity id with
  generation.
- Spawn/despawn with slot reuse and generation bump.
- Iteration order stability; system execution order.
- Optional variable-size payloads behind index arrays (research: sequential
  arrays are not indexable).
- Benchmark: 10k entities update cost, comparison of layouts.

**Dependencies:** M4, M5.

**Acceptance criteria**

- 10k entities with 3 component types update within a recorded frame budget.
- Despawn + reuse + stale-id access is rejected in a test.
- No unbounded storage growth over 10k frames; layout benchmark recorded and
  the winning layout captured in an ADR.

**Status:** Planned.

---

## M7 — 2D physics and collision

**Objective:** A Goose-authored 2D collision/motion system. The documented
`physics` package is 3D Box3D and is **not** a 2D solution (research fact).

**Scope**

- Broad phase: uniform grid or sweep-and-prune over preallocated arrays.
- Narrow phase: AABB and circle; swept tests to avoid tunneling.
- Resolution: positional correction, restitution, friction, triggers.
- Update integrated with the fixed step; determinism with seeded ordering.
- Optional broad-phase parallelism only if worker/queue validation passes
  (flat payloads only).

**Dependencies:** M6.

**Acceptance criteria**

- Deterministic replay: same initial state + input produces identical
  positions across runs.
- No tunneling at max speed in a documented torture test.
- 1k dynamic bodies + 1k static in a recorded frame budget.
- Collision resolution stable (no jitter in resting-stack test).

**Status:** Planned.

---

## M8 — Animation

**Objective:** Sprite animation driven by a trimmed animation controller.

**Scope**

- Frame clips, atlas-region lookup, loop/ping-pong/once, speed, events.
- Time source tied to fixed step; animation state as plain data.
- Blend/transition policy between clips.

**Dependencies:** M2, M6.

**Acceptance criteria**

- A clip advances exactly N frames for a known step count.
- Animation events fire once per crossing in a test.
- Atlas region lookup is O(1) and validated against atlas bounds.

**Status:** Planned.

---

## M9 — Audio

**Objective:** Sound playback over the `audio` package for procedural PCM.

**Scope**

- Device open/close, sample rate policy, voice pool limits (research: ≤256
  sounds, ≤64 voices, 8k–192k Hz, mono/interleaved stereo).
- Volume/pan/pitch/loop wrappers; voice stealing policy.
- File decoding is **not** provided by `audio` — import must be solved in M10.
- Main-thread affinity enforcement documented.

**Dependencies:** M4.

**Acceptance criteria**

- A generated tone plays through the device on the primary platform (manual
  check plus automated state assertions).
- Voice pool never exceeds documented limits in a stress test.
- Offline render path produces expected sample counts (automated).

**Status:** Planned.

---

## M10 — Asset pipeline

**Objective:** Load art/audio/game data reproducibly with pinned formats.

**Scope**

- Texture import: `gfx` loaders cover PNG/BMP (research fact); anything else
  needs a Goose decoder or native codec (ADR).
- Atlas packing tool (Goose or external; must be reproducible and pinned).
- Audio import: decode to PCM outside `audio` (research gap); choose a
  supported format and document the tool.
- Data formats: JSON via `json`, or custom binary via `binary` + `bytes_of`
  with verified `from_bytes` for untrusted saves.
- Source-asset provenance and licence notes in `assets/`.
- Manifest with format version.

**Dependencies:** M4.

**Acceptance criteria**

- A clean checkout can build every runtime asset with one documented command.
- Runtime loads a manifest, reports missing/corrupt assets with a clear error.
- Save/load round-trip verified with `from_bytes` validation.
- No asset format is adopted without an ADR and a decoded-on-platform test.

**Status:** Planned.

---

## M11 — Developer tools

**Objective:** Practical iteration and debugging inside a whole-program
compiled language (research: no hot reload, no separate compilation).

**Scope**

- `tools/build.sh` / `tools/test.sh` / `tools/format.sh` wrapping `goose`
  commands with pinned flags.
- Debug profile: `goose build -g`, overflow/cast/tag checks, source stepping,
  generated `.debug.json` handling.
- Deterministic headless mode for CI (gfx headless facility); fixed frame
  counts, screenshots.
- Frame profiler overlay: timings, counters, resource counts (may use `ui` or
  direct `gfx` text).
- Error/diagnostic conventions surfaced in one place.
- If `ui` is used, record link flags and main-thread constraints.

**Dependencies:** M1, M2.

**Acceptance criteria**

- CI runs `goose check`, `goose build`, and a headless deterministic test.
- A documented debug workflow exists (build flags + how to get a stack/assert
  location) and is exercised once.
- Profiler overlay reports frame time and resource counts accurately.

**Status:** Planned.

---

## M12 — Cross-platform builds

**Objective:** Reproducible builds on Windows, Linux, and macOS.

**Scope**

- Per-platform C compiler selection and native link flags for `gfx`
  (`goose --gfx-link msvc|cc`) plus audio (research: linked as part of gfx).
- Pinned dependency refs, offline fetch path, clean-build scripts.
- Platform-specific focus/resize/input quirks documented.
- Packaging: app directory layout, asset paths via `os` resource directory.
- CI matrix; no cross-compilation commitment (research: UNKNOWN).

**Dependencies:** M2, M9, M10.

**Acceptance criteria**

- Clean build succeeds on Windows (primary), Linux, and macOS in CI from a
  fresh checkout, with toolchain versions recorded.
- Same validation scene renders equivalently on all three (screenshot
  comparison or documented tolerance).
- Release packaging command documented and exercised.

**Status:** Planned.

---

## M13 — Documentation and examples

**Objective:** Keep documentation truthful and provide runnable examples that
match shipped capabilities.

**Scope**

- One focused example per capability, each with exact commands.
- API reference generated or hand-maintained per module.
- Migration notes per breaking change.
- Documentation audit each milestone: no unbuilt feature advertised.
- Research refresh procedure: re-pin Goose commit, update affected
  `docs/research/goose/` notes with new citations.

**Dependencies:** M2 onward.

**Acceptance criteria**

- Every example in `examples/README.md` builds and runs with recorded commands.
- `README.md` feature claims are limited to `STATUS.md` verified capabilities.
- The research directory is re-validated against its pinned commit and its
  stale entries are flagged.

**Status:** Planned.

---

## P1 — First playable vertical slice

Defined in detail in `docs/milestones/M0-first-validation.md`. Summary:

A minimal 2D application that initializes Goose + `gfx`, opens a window,
renders a texture, renders and moves a sprite under keyboard control, runs a
stable fixed-step loop, and builds on the primary platform. No engine
abstraction is required beyond whatever M0/M1 has proven.

**Dependencies:** M0 (all tasks), M1.

**Acceptance criteria:** the seven P1 capabilities pass as executable checks
with recorded commands and outputs; status flipped only with evidence.

**Status:** Planned.

---

## Sequencing rule

Do not start a milestone whose dependencies are not `Done` unless the task is
explicitly a validation task that reduces risk. Prefer finishing M0 fully:
every later milestone inherits its toolchain conclusions.