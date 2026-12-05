# Goose research overview

## Source snapshot

Research is based on the official documentation in the
[`aardappel/goose`](https://github.com/aardappel/goose) repository at commit
[`3fcfb2f`](https://github.com/aardappel/goose/tree/3fcfb2fd38d8b96d21d7e6baa32c666ce0d60d22)
(1 Dec 2026), the source of
[aardappel.github.io/goose/docs](https://aardappel.github.io/goose/docs/).
The rendered site could not be fetched in this environment (service 403), so
pages were read from that exact repository commit. Links below cite the
official rendered page and its Markdown source where useful. See
[`sources.md`](sources.md) for coverage and limits.

## What Goose is, according to the documentation

- A memory-safe systems language with no heap allocator, garbage collector,
  reference counting, destructors, or lifetime annotations
  ([README](https://github.com/aardappel/goose/blob/3fcfb2f/README.md), intro;
  [tutorial §1](https://aardappel.github.io/goose/docs/tutorial.html#1-the-core-idea)).
- Values are stored inline and grown on compiler-assigned **data stacks**;
  scope exit restores a stack pointer
  ([tutorial §4](https://aardappel.github.io/goose/docs/tutorial.html#4-where-values-live);
  [reference §4](https://aardappel.github.io/goose/docs/reference.html#4-where-values-live)).
- A whole program is compiled to C, then built by a native C compiler; the
  in-process TinyCC path compiles and runs without producing an executable
  ([tutorial §2](https://aardappel.github.io/goose/docs/tutorial.html#2-running-something);
  [command line §2](https://aardappel.github.io/goose/docs/command_line.html#2-running-a-program)).
- Its syntax is C/Rust-like, but values, arrays, references, generics,
  errors, and threading follow Goose-specific rules. Do not substitute
  another language's semantics.

## Documented language shape

| Area | Summary | Detail |
|---|---|---|
| Declarations | `let` immutable binding, `var` reassignable binding, `const` read-only contents; types follow names and are often inferred | [syntax](language-syntax.md) |
| Types | Static typing; sized integers/floats, structs, enums/ADTs, fixed/variable/resizable array family, slices, references, optionals | [types](type-system.md) |
| Memory | No general heap; data stacks, inline nesting, scope-exit reclamation, non-moving growth, compiler-proven reference lifetimes | [memory](memory-model.md) |
| Functions | Free functions, overloads, defaults, multiple results, compile-time generics/function values, nested functions; no methods/`impl` | [syntax](language-syntax.md) |
| Errors | Application-chosen return conventions plus statically checked `return … from`; `exception` module wraps it; no language exception type | [syntax](language-syntax.md) |
| Concurrency | Workers share no managed memory; separate program copies of globals; typed queues carry flat values | [concurrency](concurrency.md) |
| Interop | `extern fn`/`extern "lib"` call C; `export fn` exposes Goose to C; whole program compiled to one C unit | [modules](modules-and-packages.md) |
| Library | Twenty modules including collections, math/vector/matrix/quaternion, OS, serialization, and optional `gfx`, `audio`, `physics`, `ui` | [standard library](standard-library.md) |
| Tooling | `goose` runs, builds, checks, formats, serves LSP, fetches packages; `gfx`/`audio`/`physics`/`ui` have extra link steps | [toolchain](toolchain.md) |

## Engine-relevant headline

The official samples include a playable voxel game using only `gfx`
(`30_mini_minecraft`) and a Doom-like 2.5D game using `gfx` + `audio`
(`31_mini_doom`), plus physics, UI, GPU, and widget samples
([samples index](https://aardappel.github.io/goose/samples/index.html)).
This is direct evidence that Goose can host a real-time interactive game.
It is not evidence that it has a 2D engine abstraction: graphics are a
low-level GPU API, physics is 3D rigid-body middleware, and the games
implement their own simulation and asset pipelines. See
[game engine implications](game-engine-implications.md).

## Confidence convention used in this directory

- **Fact**: stated in the cited official source.
- **Inference**: a design consequence drawn by this research, explicitly
  labeled and not attributed to Goose.
- **UNKNOWN**: not established by inspected documentation. Absence of a
  statement is not proof that a feature is absent.

Engine package APIs and core language behavior are documented well enough
for architecture research. Exact normative edge cases in the specification,
and runtime behavior of optional engine packages on each target platform,
still require targeted verification before production use. The release
notes document prebuilt compilers for Windows x64, Linux x64, and macOS
Apple-silicon/Intel, and the project test suite is documented to run on
Windows, macOS, and Linux; no build was executed in this research
([README installation section](https://github.com/aardappel/goose/blob/3fcfb2f/README.md#install-a-release)).

## Directory map

- [Sources and coverage](sources.md)
- [Syntax and control flow](language-syntax.md)
- [Type system](type-system.md)
- [Memory model](memory-model.md)
- [Modules, packages, and C interop](modules-and-packages.md)
- [Concurrency](concurrency.md)
- [Standard library and engine APIs](standard-library.md)
- [Toolchain](toolchain.md)
- [Official samples and idioms](samples-and-idioms.md)
- [Limitations and open questions](limitations-and-open-questions.md)
- [Game-engine implications](game-engine-implications.md)