# Game-engine implications for Gosforge

Primary sources: [standard library](https://aardappel.github.io/goose/docs/stdlib.html),
[game samples](https://github.com/aardappel/goose/blob/3fcfb2f/samples/README.md),
[tutorial](https://aardappel.github.io/goose/docs/tutorial.html), and
[types/reference](https://aardappel.github.io/goose/docs/reference.html).

This file separates **facts** from **inferences**. No engine code is implied.

## What is proven feasible by official material

- **A real-time windowed game is feasible.** `30_mini_minecraft` is playable
  using only `gfx`; `31_mini_doom` uses `gfx` + `audio`
  ([samples](https://github.com/aardappel/goose/blob/3fcfb2f/samples/README.md#a-small-game)).
- **GPU rendering exists:** windows, input, buffers, textures/samplers,
  pipelines, render and compute passes, uniforms, indexed/instanced draws,
  shader embedding, screenshots/readback
  ([stdlib: gfx](https://aardappel.github.io/goose/docs/stdlib.html#gfx)).
- **Audio exists as procedural PCM with voices and offline rendering**;
  games must decode/import audio themselves
  ([stdlib: audio](https://aardappel.github.io/goose/docs/stdlib.html#audio)).
- **3D rigid-body physics exists** through Box3D; 2D physics is not documented
  ([stdlib: physics](https://aardappel.github.io/goose/docs/stdlib.html#physics)).
- **UI/HUD and debug-tool UI exist** through immediate-mode Nuklear over gfx
  ([stdlib: ui](https://aardappel.github.io/goose/docs/stdlib.html#ui)).
- **Deterministic fixed-step loops are demonstrated** with
  `gfx::delta_time()` and an accumulator in both games
  ([`30_mini_minecraft`](https://github.com/aardappel/goose/blob/3fcfb2f/samples/30_mini_minecraft.goose);
  [`31_mini_doom`](https://github.com/aardappel/goose/blob/3fcfb2f/samples/31_mini_doom.goose)).
- **Serialization/verification exists** for flat structures of self-relative
  links; `30_mini_minecraft` implements a save format with Goose serialization
  and validation ([tutorial §15](https://aardappel.github.io/goose/docs/tutorial.html#15-saving-and-loading-data-as-bytes)).

## Architecture implications (inference, explicitly not Goose claims)

### Rendering

- Fact: `gfx` is low-level. Inference: Gosforge needs a 2D renderer layer over
  `gfx`: sprite/tile batching, an orthographic projection (`mat` or gfx's
  `ortho`), texture atlases, sorting/layers, camera transforms, and a
  shader/pipeline abstraction.
- Fact: `mat` includes a four-argument `ortho` with near -1/far 1 explicitly
  for 2D. Inference: use that coordinate convention consistently and test
  y-axis/depth/texture-origin assumptions against `gfx`'s documented y-up,
  depth 0..1, top-left top-left texture space.
- Fact: `30_mini_minecraft` builds vertex data in `T[>..]` and uploads via
  `bytes_of`. Inference: rebuild dynamic sprite batches per frame or use
  persistent buffers with `update_buffer`; decide based on profiling.

### Simulation and time

- Inference: keep a fixed simulation step (60 or 120 Hz) with an accumulator
  and a capped variable render delta; both official games do this. Clamp
  `delta_time()` to avoid huge catch-up after stalls (the games use 0.05/0.1).
- Inference: 2D collision/physics should be a Goose-side system or a new
  native backend. The documented `physics` package is 3D and not a drop-in
  2D solution.

### Entities and resources

- Inference: use preallocated arrays/`slot_pool<T>` and stable references for
  entity/resource identity. Avoid per-frame heap-style churn that Goose's
  model does not provide.
- Inference: keep hot components fixed-size and inline; use variable-size
  payloads only where iteration (not random indexing) is acceptable, or keep
  an index array. This follows the documented sequential-array rule.
- Inference: model asset handles as explicit resources with generation
  checks, as gfx/audio/physics do, and avoid dangling logical handles after
  release/free.

### Loading and concurrency

- Inference: worker jobs can decode/generate flat data and return it through
  typed queues, but cannot pass slices, references, GPU handles, or scene
  objects. Main thread then uploads/registers results.
- Inference: audio, UI, and physics access must stay on the main thread
  under the documented APIs; keep rendering on the main thread as well unless
  a targeted gfx test says otherwise. Build frame orchestration that gathers
  worker results before submission.
- Inference: asset pipelines will need Goose-side decoding or native
  codecs; the library provides PNG/BMP texture loading and raw PCM, not a
  general audio-file importer.

### Tooling and shipping

- Inference: ship native executables via `goose build`, with pinned Goose and
  native package refs; the in-process runner is unsuitable for production
  threading and performance testing.
- Inference: generated C is the integration seam for platform APIs; keep
  engine-native boundaries narrow and document their ownership/thread rules.
- Inference: whole-program compilation rules out hot-reloading gameplay code
  in the shipped binary. Development iteration can use rebuild/relaunch; a
  script/plugin system would require a separate design outside documented
  Goose facilities.

## Recommended first vertical slice (research prototype, not implementation yet)

1. Window + fixed-step loop + input + clean shutdown.
2. Orthographic camera and one textured sprite batch; resize handling.
3. A tilemap or sprite scene using fixed-size data and an atlas.
4. A simple 2D collision/movement system authored in Goose.
5. HUD text via `ui`; one procedural sound via `audio`.
6. Save/load using verified Goose serialization or a documented byte format.
7. Headless mode or deterministic frames for CI, following gfx's headless and
   frame-loop facilities.

## Decision status

The documented platform is **sufficient to justify a prototype**, not to
commit to a full engine. The central remaining risks are 2D renderer design,
asset-pipeline scope, optional-package/platform support, and performance
under realistic 2D workloads. See
[limitations and open questions](limitations-and-open-questions.md).