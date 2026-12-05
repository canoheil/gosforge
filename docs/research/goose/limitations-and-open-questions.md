# Limitations, risks, and open questions

## Documented language/engine limitations

These are facts from the official tutorial's limitations list and related
library sections, not inferred shortcomings.

1. **Lifetime placement is an explicit design concern.** Data must be owned
   by a variable/scope; non-nesting lifetimes use library pools
   ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
2. **Recursive functions cannot hold growable data across a recursive call.**
   Scratch must end before recursion or be caller-owned/passed in
   ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
3. **Arrays of variable-size elements cannot be indexed**, only iterated,
   unless a second reference/index array is kept
   ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
4. **ADT mode tradeoff:** fixed-mode enums cannot be pointed into;
   variable-mode enums cannot be overwritten and are sequential
   ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
5. **No escaping closures, runtime function pointers, or dynamic dispatch
   beyond ADT tags.** This blocks a conventional plugin system
   ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
6. **Non-standard FFI packages are outside worker isolation**; Goose
   guarantees do not cover foreign shared native state
   ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
7. **Whole-program compilation; no separate compilation or shared Goose-code
   libraries** ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
8. **Pools do not end lifetimes.** Freed storage remains valid but can be
   reused; stale logical references can read replacement values
   ([tutorial §11](https://aardappel.github.io/goose/docs/tutorial.html#11-lifetimes-that-do-not-nest)).
9. **v1 omissions listed by the tutorial:** no move for resizables, no nested
   owning root structs/arrays of them, no labeled break, no namespace privacy,
   and no subprocesses or networking in the library yet
   ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).

## Documented engine-package constraints

- **`gfx` is optional and build-coupled.** It requires a compiler built with
  SDL3; without that, programs typecheck/emit C but cannot run in-process
  ([stdlib: gfx](https://aardappel.github.io/goose/docs/stdlib.html#gfx)).
- **`physics` is optional, 3D, and Box3D-specific**; no 2D physics API is
  documented ([stdlib: physics](https://aardappel.github.io/goose/docs/stdlib.html#physics)).
- **`audio` is procedural PCM only**; no file decoding, streaming input,
  recording, or effects are documented
  ([stdlib: audio](https://aardappel.github.io/goose/docs/stdlib.html#audio)).
- **`ui` is immediate-mode and gfx-backed**, with main-thread restrictions
  and no world-space sprite system
  ([stdlib: ui](https://aardappel.github.io/goose/docs/stdlib.html#ui)).
- **Main-thread APIs:** audio, physics, and ui explicitly reject or fail to
  compile calls reachable from a `thread_fn`. The inspected gfx sections do
  not state a thread rule; official games call gfx from `main`. Treat gfx
  worker-call behavior as **UNKNOWN**.
- **Threaded programs require `goose build`**, not the in-process runner
  ([tutorial §14](https://aardappel.github.io/goose/docs/tutorial.html#14-threads-that-share-nothing)).

## UNKNOWN / not established by this research

- Whether Gosforge can rely on a stable engine-package ABI or long-term API
  compatibility across Goose releases.
- Exact support matrix for Windows/Linux/macOS, GPUs/drivers, and optional
  packages. The docs name D3D12/Vulkan/Metal and the three desktop OSes, but
  no tested matrix was inspected.
- Real performance for 2D workloads, many sprites/tiles, large entity counts,
  and frame-time stability. No benchmark was run.
- Whether a practical asset pipeline can be built with the documented
  loaders (`load_texture` PNG/BMP; audio PCM only) without extra native
  decoders.
- Fine-grained behavior of optional packages on device loss, resize, focus,
  and resource exhaustion beyond documented summaries. The docs give useful
  policy but platform verification is still required.
- Exact normative edge cases in the language specification (grammar,
  layout/ABI details, and all diagnostics) were not exhaustively studied.
- Cross-compilation, headless CI rendering, and packaged distribution of
  native dependencies were not documented in the inspected pages.

## Research risks and mitigation

- **Risk: overgeneralizing from samples.** Mitigation: treat the games as
  evidence of feasibility, not as an engine API.
- **Risk: assuming a 2D backend.** Mitigation: `gfx` is a general GPU layer;
  a 2D renderer must be designed by Gosforge.
- **Risk: underestimating memory/lifetime constraints.** Mitigation:
  prototype entity storage, scene traversal, and frame scratch early.
- **Risk: hidden native build complexity.** Mitigation: pin package refs and
  verify clean builds on each target with the documented native link flags.
- **Risk: documentation drift.** Mitigation: re-pin and re-cite when
  upgrading Goose; do not silently carry these facts forward.

## Remaining research, prioritized

1. **Prototype validation (highest):** small 2D scene with sprites/tiles,
   fixed-step loop, input, audio, HUD, and save/load on Windows first, then
   Linux/macOS.
2. **Memory/architecture validation:** entity pools vs arrays, stable
   references, variable-size components, frame scratch, and worker result
   queues under realistic loads.
3. **Native/toolchain validation:** build from source with SDL/Box3D/Nuklear
   submodules, record exact commands and versions, and test release packaging.
4. **Specification pass:** read the exact normative sections for types,
   lifetime/store rules, threads, exports, and optional-package APIs.
5. **Asset pipeline:** evaluate texture formats, decoding, audio import, and
   serialization/verification for game data.
6. **Performance measurement:** benchmark a 2D renderer and simulation; do
   not rely on the docs' generalized benchmark claims.

**Estimated remaining work:** core language and engine-capability research is
substantially complete for architecture planning. A focused second phase of
roughly 3–5 validation tasks (2D prototype, memory model stress test,
platform builds, asset/save pipeline, performance baseline) is needed before
committing to an engine architecture.