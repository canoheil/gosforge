# Idiomatic patterns from official examples

Primary source: [`samples/README.md`](https://github.com/aardappel/goose/blob/3fcfb2f/samples/README.md),
plus targeted reads of the two game entry points. The samples are official
and compiled by the project's test suite
([samples index intro](https://github.com/aardappel/goose/blob/3fcfb2f/samples/README.md)).

## Patterns established by the docs and samples

| Pattern | Evidence | Engine use |
|---|---|---|
| Grow-only `T[>..]` as the default builder/arena | tutorial §5; `02_memory`, `16_records` | Scene/entity builders, pools, frame scratch |
| Stable references from `push`, stored as typed refs or 4-byte `in pool` links | tutorial §10; `05_shapes`, `14_bst` | Entity/node links without indices or heap pointers |
| Nested inline records, `varint` fields, and `u8[..k]` strings | tutorial §8; `16_records` | Compact serialized assets and ECS components |
| Variable-mode enums plus an index array for random access | tutorial §9–10; `05_shapes` | Tagged event/component variants where compactness matters |
| `slot_pool` for non-nesting lifetimes, `slice_pool` for contiguous child runs | tutorial §11; `26_file_tree`, `32_pool_worker_snapshots` | Resource registries, scene graphs, reusable entity slots |
| Caller-owned scratch and context structs of references for recursion | tutorial §13; `09_sorting`, `31_mini_doom` | Traversal, chunk meshing, BSP/clipping |
| `return … from` for deep errors; `try`/`throw` only where a handler is useful | tutorial §12; `04_errors`, `17_calc`, `18_json` | Asset-load failures, map validation, diagnostics |
| Workers plus typed flat queues for parallel work | tutorial §14; `23_mandelbrot_threads` | Terrain generation, decode/compression, batch jobs |
| `bytes_of` for zero-copy upload; verified `from_bytes` for untrusted saves | tutorial §15; `25_serialize`, `30_mini_minecraft` | GPU buffer upload and save files |
| Fixed-step accumulator over variable `delta_time()` | `30_mini_minecraft`, `31_mini_doom` entry loops | Deterministic simulation at 60/120 Hz |
| One update/draw loop with `while gfx::frame()`; early exit on zero-size screen | both game samples | Windowed game loop |
| Focus-loss pause, mouse capture, input edge/press/drag handling | both game samples | Desktop input policy |
| Manual mesh building into `[>..]`, uploaded through `bytes_of` | `30_mini_minecraft`, `31_mini_doom` | 2D sprite/tile batching |
| Tailored low-level asset parsing; `binary` helpers, slices into one buffer | `31_mini_doom` header/loader | Texture/audio/map loaders |
| HUD scaling independent of pixel density; draw HUD over scene | both game samples | Resolution-independent UI |

Both games draw their HUDs with `gfx` directly: `30_mini_minecraft` uses a
procedural bitmap font and `31_mini_doom` a texture atlas. The `ui` HUD recipe
is a separate documented path, not what either sample uses.

## What the game samples actually implement

`30_mini_minecraft` is a playable voxel game using only `gfx`, no physics or
UI package. The sample index says it includes procedural terrain, chunk
meshes, mouse look, fixed-step walking/swimming, ray-based mining/placement,
inventory/crafting, day/night, and atomic saves. Its entry point opens gfx,
creates pipelines/buffers, and runs a fixed-step loop with an accumulator
([sample](https://github.com/aardappel/goose/blob/3fcfb2f/samples/30_mini_minecraft.goose),
[README entry](https://github.com/aardappel/goose/blob/3fcfb2f/samples/README.md#a-small-game)).

`31_mini_doom` is an independent, approximate Doom-like game using `gfx` and
`audio`. Its index entry documents WAD parsing, palette/patch decoding, a
texture atlas, BSP-clipped floors, textured walls/sprites, collision, doors/
lifts, combat, four weapons/enemy types, and a single update/draw loop;
it explicitly omits music, saves, multiplayer, jumping, vertical aiming, and
monster pathfinding
([sample](https://github.com/aardappel/goose/blob/3fcfb2f/samples/31_mini_doom.goose),
[samples README](https://github.com/aardappel/goose/blob/3fcfb2f/samples/README.md#a-small-doom-like-game)).
Its collision is documented in-sample as 2D map-plane collision; a separate
physics world is unnecessary for that game.

## Idiomatic cautions

- Do not model build-then-use arrays as `T[]` while still growing them; use
  `T[>..]` and finish into a frozen `T[]` only when needed
  ([tutorial §5](https://aardappel.github.io/goose/docs/tutorial.html#5-the-array-family)).
- Do not index arrays of variable-size elements; iterate or maintain a
  reference index ([tutorial §8](https://aardappel.github.io/goose/docs/tutorial.html#8-nested-data-stays-inline)).
- Do not expect closures to escape or runtime callbacks to exist. Pass a
  generic function value at compile time
  ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
- Do not pass slices/references through worker queues; only flat values
  cross ([reference §22](https://aardappel.github.io/goose/docs/reference.html#22-threads)).
- Do not treat pool `free` as lifetime termination; stop using old
  references ([tutorial §11](https://aardappel.github.io/goose/docs/tutorial.html#11-lifetimes-that-do-not-nest)).

## Coverage note

The docs describe 31 samples; entries were read for all, while only
`30_mini_minecraft` and `31_mini_doom` entry/frame structure and `31`'s
loader approach were inspected in source. Other samples' source was not
read, so their detailed idioms are sourced only from the official index
summaries.