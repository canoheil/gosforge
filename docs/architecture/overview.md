# Gosforge architecture overview

Status: **Proposal.** Nothing here is validated by a running build. This
document describes the intended high-level shape and the constraints that
shape it. It is intentionally shallow: subsystems are designed only when their
milestone is reached and after the milestone's validation tasks pass.

Confidence labels follow `docs/research/goose/`:
**Fact** = cited from the pinned Goose research; **Inference** = our design
reasoning; **UNKNOWN** = not established by the inspected documentation.

## 1. Platform facts that shape everything

| Fact | Source | Effect |
|---|---|---|
| Goose compiles the whole program to C; no separate compilation or shared Goose libraries | `modules-and-packages.md` | Engine is a source tree imported by the root program, not a linkable binary library |
| No heap, GC, refcounting, or destructors; values reclaimed on scope exit from compiler-assigned data stacks | `memory-model.md` | Engine storage is preallocated pools + frame arenas; lifetimes are lexical |
| At most one resizable value live per data stack; growth never moves data | `memory-model.md` | Stable references are natural; per-frame scratch must be scoped |
| Arrays of variable-size elements cannot be indexed | `type-system.md`, `limitations-and-open-questions.md` | Hot data must be fixed-size; variable payloads need parallel index arrays |
| No escaping closures, runtime function pointers, or dispatch beyond ADT tags | `language-syntax.md` | No callback/vtable/plugin architecture; behaviour is data + compile-time selection |
| `gfx` is a low-level SDL3 GPU API; no sprite batcher, tilemap, text, or 2D engine | `standard-library.md` | Every 2D abstraction is Gosforge's job |
| `physics` is 3D Box3D; no 2D physics API | `standard-library.md` | 2D collision is authored in Goose by us |
| `audio` is procedural PCM only; no file decoding | `standard-library.md` | Audio import needs an external/in-engine decoder |
| `audio`/`physics`/`ui` are main-thread-only; `gfx` thread rule UNKNOWN | `concurrency.md` | Engine runs its frame pipeline on the main thread; workers only produce flat data |
| Threaded programs require `goose build` | `toolchain.md` | Any threading feature forces the build path, not `goose run` |

## 2. Proposed module map

Layers are strictly one-directional: a lower layer never imports a higher one.
Directory layout rationale is in `AGENTS.md` §5.

```
                 +------------------------------+
  layer 5        |  app / game / examples       |
                 +------------------------------+
  layer 4        |  scene  |  entity  |  anim     |
                 +------------------------------+
  layer 3        |  render |  input | physics2d    |
                 +------------------------------+
  layer 2        |  resource | assets | audio      |
                 +------------------------------+
  layer 1        |  time | loop | error conventions |
                 +------------------------------+
  layer 0        |  native: gfx / audio / os / mat / std |
                 +------------------------------+
```

### Layer 1 — kernel

- **`engine/time`** — fixed timestep accumulator, clamped variable delta,
  frame counter, interpolation alpha. Inference from both official game loops
  (`samples-and-idioms.md`).
- **`engine/loop`** — the `while gfx::frame()` shell, zero-size-screen early
  exit, focus-loss hooks, phase ordering (input → fixed steps → render).
- **`engine/error`** — one project-wide failure convention. Goose has no
  exception type and no mandated convention; `bool`, `T?`, and
  `return … from` are documented options (`language-syntax.md`). The
  convention is not yet chosen; see Open questions.

### Layer 2 — services

- **`engine/resource`** — generation-checked handles over `slot_pool<T>`
  registries for textures, samplers, pipelines, buffers, sounds, and atlases.
  Pool `free` does not end lifetimes (`memory-model.md`), so the engine adds
  logical liveness checks. Handle shape is not yet decided.
- **`engine/assets`** — manifest loading, texture import through `gfx`'s
  PNG/BMP loaders, atlas metadata, audio PCM import strategy, versioned data
  formats with verified `from_bytes` for untrusted files.
- **`engine/audio`** — device/voice wrapper over the `audio` package within its
  documented limits (≤256 sounds, ≤64 voices, main thread).

### Layer 3 — systems

- **`engine/render`** — the 2D renderer: orthographic camera (`mat::ortho`,
  near -1/far 1), world↔screen transforms, sprite/quad batching, atlas
  regions, layers, tint/transform, pipeline wrapper over embedded shaders,
  resize handling. The largest unknown; designed in M2 and validated first in
  M0.4.
- **`engine/input`** — keyboard/mouse/gamepad state, edge detection, focus
  policy, action/axis mapping as data (no function pointers).
- **`engine/physics2d`** — uniform-grid broad phase, AABB/circle narrow phase,
  swept tests, positional correction, triggers, deterministic ordering.

### Layer 4 — composition

- **`engine/scene`** — a stack of scenes with enter/exit/update/render/pause
  semantics. Goosed by the no-escaping-closures constraint: scene behaviour is
  selected at compile time or via ADT tags, not stored function pointers.
- **`engine/entity`** — generation-tagged entity ids, structure-of-arrays
  fixed-size components, spawn/despawn with slot reuse, stable iteration order.
- **`engine/anim`** — plain-data clip state driven by the fixed step.

### Layer 5 — application

- **`app/`** — program entry helper that owns the loop and top-level state.
- **`examples/`** — one runnable program per capability.
- **`tests/`** — standalone Goose programs using `assert`, run by
  `tools/test.sh` until a framework is chosen.

## 3. Frame model (proposal)

```
main thread
  begin frame (gfx::frame / delta_time)
    gather worker results from typed queues      # flat values only
    input poll + action mapping
    while accumulator >= fixed_dt:
        tick simulation (entities, physics2d, anim)
        accumulator -= fixed_dt
    build render data (frame-scoped scratch)
    submit (render, ui overlay)
  end frame
```

Constraints: `audio`, `ui`, and any `gfx` GPU submission stay on the main
thread because those APIs are documented main-thread or unverified. Workers may
decode/generate flat data only and cannot touch GPU handles or scene graph
objects (`concurrency.md`).

## 4. Data-shape rules (proposal)

- Hot components: fixed-size, inline, in fixed arrays.
- Entity identity: `{u32 slot, u32 generation}` value type.
- Anything needing random access must be a fixed/inline array or be paired with
  a parallel index of references.
- Grow-only `T[>..]` is for construction; freeze the shape once built.
- Never let a reference to a pooled slot outlive the logical resource; pass
  handles across module boundaries, not raw references.
- Frame scratch is scoped per frame and released by scope exit, matching the
  official game samples' pattern (`samples-and-idioms.md`).

## 5. Explicit non-decisions

These are deliberately left open and must not be pre-empted by code:

- Batching strategy: rebuild vertex data per frame vs persistent
  `update_buffer` (ADR after M2 profiling).
- Camera/world coordinate convention: y-up vs y-down, and the corresponding
  `ortho` setup (not yet decided; validate in M0.4).
- Scene dispatch mechanism: compile-time selection vs ADT-tagged scenes.
- Entity storage layout: SoA fixed arrays vs `slot_pool` vs hybrid (ADR after
  M6 benchmark).
- Test framework: UNKNOWN in research; until chosen, tests are standalone
  programs.
- Renderer abstraction depth: whether Gosforge ever needs a backend interface
  at all, given `gfx` already abstracts D3D12/Vulkan/Metal.
- Threading scope in rendering: `gfx` thread rules are UNKNOWN; do not design a
  threaded renderer.

## 6. Open questions

Carried from `docs/research/goose/limitations-and-open-questions.md` plus
project-specific ones:

1. Does the available Goose build include `gfx` (SDL3)? Blocks everything.
2. What are `gfx`'s thread rules, if any?
3. Is `mat::ortho` directly usable for a 2D sprite quad, including texture
   origin handling? (M0.4)
4. What is actual 2D draw throughput on the primary platform? (M2)
5. Which asset formats can be supported without writing native codecs? (M10)
6. How large can the generated C unit and compile times grow for a mid-size
   game? (M11)
7. Does platform support for optional packages differ from the docs on
   Windows with the MinGW toolchain observed here? (M0.2, M12)
8. What is the practical cost of `slot_pool` generation checks in hot loops?
   (M6)

## 7. Validation gate

No subsystem beyond layer 1 should be designed in depth until the P1 vertical
slice passes (`docs/milestones/M0-first-validation.md`). The research's own
recommendation is that the platform is sufficient to justify a prototype, not
to commit to a full engine.