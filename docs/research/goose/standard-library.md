# Standard library and engine APIs

Primary source: [standard library reference](https://aardappel.github.io/goose/docs/stdlib.html),
with samples from [`samples/README.md`](https://github.com/aardappel/goose/blob/3fcfb2f/samples/README.md).

## Library shape

The docs list twenty modules: `std`, `dictionary`, `slot_pool`, `slice_pool`,
`vec`, `mat`, `quat`, `math`, `os`, `ffi`, `binary`, `base64`, `csv`, `json`,
`regex`, `audio`, `gfx`, `physics`, `ui`, and `exception`
([stdlib intro](https://aardappel.github.io/goose/docs/stdlib.html)).
Most are written in Goose; platform/GPU/mixer/physics portions are C behind
`extern fn` and live in the separate `goose_gfx` and `goose_physics`
repositories.

### Engine-neutral essentials

- `std`: scalar/bit helpers, hashing, RNG, array search/transform/sort,
  byte sets, strings and formatting
  ([stdlib: std](https://aardappel.github.io/goose/docs/stdlib.html#std)).
- `dictionary<K,V>`: open-addressed hash table; fixed-size keys/values;
  string keys as slices into caller-owned text; a `bool` value makes a set
  ([stdlib: dictionary](https://aardappel.github.io/goose/docs/stdlib.html#dictionary)).
- `slot_pool<T>` and `slice_pool<T>`: root-struct pools for stable slots and
  contiguous runs. Freeing reuses storage but does not end lifetimes
  ([stdlib: slot_pool](https://aardappel.github.io/goose/docs/stdlib.html#slot_pool);
  [slice_pool](https://aardappel.github.io/goose/docs/stdlib.html#slice_pool)).
- `vec`: generic 2/3/4-component vectors; `float2/3/4`, `double*`, `int*`;
  dot/cross/length/normalize/distance/lerp; built-in elementwise arithmetic
  and scalar broadcast ([stdlib: vec](https://aardappel.github.io/goose/docs/stdlib.html#vec)).
- `mat`: square column-major matrices, 2D and 3D transforms, `mul`,
  `perspective`, `ortho`, `look_at`; matrix `*` is elementwise, so use `mul`
  ([stdlib: mat](https://aardappel.github.io/goose/docs/stdlib.html#mat)).
- `quat`: quaternion rotation, interpolation, Euler conversions, matrix
  conversion, compose ([stdlib: quat](https://aardappel.github.io/goose/docs/stdlib.html#quat)).
- `math`: libm at f32/f64, constants, angle conversion, `clamp`/`lerp`,
  `fract`, `smoothstep`, `inverse_lerp`, `wrap_angle`
  ([stdlib: math](https://aardappel.github.io/goose/docs/stdlib.html#math)).
- `os`: file read/write/append/atomic write, directory operations, stdin/
  stdout/stderr, arguments, environment, resource directory, clocks, sleep,
  entropy. Subprocesses and networking are absent in v1
  ([stdlib: os](https://aardappel.github.io/goose/docs/stdlib.html#os)).
- `binary`, `base64`, `csv`, `json`, `regex`: checked external-format
  readers/writers and text/data utilities
  ([stdlib](https://aardappel.github.io/goose/docs/stdlib.html)).
- `exception`: packet over `return … from`; see
  [language syntax](language-syntax.md#errors-and-failure).

## gfx

Facts from [stdlib: gfx](https://aardappel.github.io/goose/docs/stdlib.html#gfx):

- SDL3 GPU API backend over Direct3D 12, Vulkan, or Metal. Optional: requires
  a compiler built with the `third_party/SDL` submodule; native linking uses
  `goose --gfx-link msvc|cc` response files. A compiler without it can still
  typecheck/generate C but cannot run the program in-process.
- Window/device lifecycle: `open`, `open_headless`, `close`, `frame`, `quit`,
  `flush`, `error`; flags include resizable, hidden, fullscreen, no-vsync,
  debug, wait-when-idle, and window-only.
- Frame data: `screen()` RGBA8 texture, `screen_depth()`, `screen_size()`,
  `pixel_density()`, `display_scale()`, `time()`, `delta_time()`,
  `frame_count()`, native window/display handles.
- Input: keyboard by SDL key name, mouse buttons/position/delta/wheel,
  clipboard, scancodes, raw ordered `events()`, text input, focus handling,
  mouse capture/relative mode, cursor shapes; gamepad state, axes, rumble.
- Resources: `Buffer`, `Texture`, `Sampler`, `Pipeline`, `ComputePipeline`
  with generation-checked ids; `release`; explicit `error`/`check` behavior.
- Drawing: `begin_pass`/`begin_screen`, `bind`, vertex/index buffers,
  `uniforms<T>` (flat struct), textures/samplers, storage resources,
  viewport/scissor, `draw`/`draw_instanced`/`draw_indexed*`, `end_pass`.
- Textures: 2D/array/3D/cube, mips, render/depth targets, load PNG/BMP,
  update, read back, generate mips, save PNG, screenshot, format checks.
- Shaders: `embed_shader(stage, parts…)` compiles GLSL 450 to SPIR-V, MSL,
  and HLSL at program compile time, with binding/slot checks. No doubles or
  geometry/tessellation stages; storage-buffer shape limits.
- Compute: compute pipelines, `begin_compute`, `dispatch`, `end_compute`.
- Matrices in `gfx`: column-major `mat4`, translate/scale/rotate/perspective/
  ortho/look_at; clip space is y-up, depth 0..1, texture origin top-left.
- Text: gfx itself has no text renderer; use `ui` for text/HUDs.

## audio

Facts from [stdlib: audio](https://aardappel.github.io/goose/docs/stdlib.html#audio):

- Procedural PCM over SDL3, independent of a window/GPU. It is a module of
  the `goose_gfx` package: compiled into the compiler with
  `-DGOOSE_BUILTIN_LIBS=all`, otherwise built on first use
  ([stdlib: audio](https://aardappel.github.io/goose/docs/stdlib.html#audio)).
- Device and offline modes: `open(sample_rate)`, `open_offline`, `render`.
- Sounds are `create_sound(samples, rate, channels)` with owned copies;
  `play` creates independent voices with volume/pan/pitch/looping; voice
  control includes stop/seek/position/playing; `error`, `error_into`.
- Limits: up to 256 sounds and 64 simultaneous voices, sample rates
  8000..192000 Hz, mono or interleaved stereo PCM in [-1,1].
- No file decoding, streaming input, recording, or effects. Main-thread only.

## physics

Facts from [stdlib: physics](https://aardappel.github.io/goose/docs/stdlib.html#physics):

- Optional rigid-body API over Box3D in the separate `goose_physics` package;
  native link via `goose --physics-link`.
- 3D worlds/bodies/shapes/joints: sphere, capsule, box/hull, mesh, height
  field, compound; nine joint kinds; contacts/sensors/hits/move/joint events;
  ray/shape casts and overlap queries; character mover; recording/replay.
- Uses meters/kilograms/seconds and has no built-in up direction; gravity
  defaults to -10 on y. Handles carry generations. Main-thread API; internal
  Box3D workers are configurable via `WorldDef.workers`.
- Not included: custom contact filters, pre-solve callbacks, debug drawing,
  and the standalone dynamic tree.
- **This is a 3D physics engine.** No 2D physics API is documented here.

## ui

Facts from [stdlib: ui](https://aardappel.github.io/goose/docs/stdlib.html#ui):

- Optional immediate-mode UI over Nuklear, rendered through `gfx`; needs
  `third_party/nuklear` and `goose --ui-link` (plus gfx's response file).
- Contexts, input injection/`input_from_gfx`, scaling, clipboard, fonts/
  atlases, windows, rows/layout spaces, groups, trees, list views, widgets,
  text editing, popups/combo boxes/menus/tooltips, charts, styles/colors,
  images, drawing, command/triangle extraction, `render` to the screen or a
  target texture.
- Provides text rendering and game HUD guidance; a HUD uses a context,
  hidden window background, `WINDOW_NO_INPUT | WINDOW_NO_SCROLLBAR`,
  `draw_text`, and draws after the scene.
- Main-thread only; misuse aborts at the next `input_begin`, `convert`,
  `render`, `destroy(context)`, or `check()`; handles have generations.

## Engine-relevant gaps

- The library has no documented 2D physics module, tilemap renderer, sprite
  batcher, animation system, scene graph, audio-file decoder, or 2D
  collision API. These are **UNKNOWN** as library facilities and must not be
  assumed.
- Facts in the samples show a viable low-level path: build vertex/index
  data manually, use `gfx` pipelines/textures, implement simulation in Goose,
  and optionally use `physics` for 3D or write custom 2D collision.
- `ui` can serve debug overlays and simple HUD text, but the docs explicitly
  leave world-space sprites, billboard orientation, and sprite animation to
  the game's own renderer
  ([stdlib: text rendering and game HUDs](https://aardappel.github.io/goose/docs/stdlib.html#text-rendering-and-game-huds)).