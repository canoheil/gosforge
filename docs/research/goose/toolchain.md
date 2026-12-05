# Compilation, build tooling, packages, and debugging

Primary source: [command line reference](https://aardappel.github.io/goose/docs/command_line.html)
and [packages guide](https://aardappel.github.io/goose/docs/packages.html).

## Compilation model

- Goose compiles the whole program to C, then a native C compiler builds the
  generated C with the runtime and native package parts
  ([tutorial §2](https://aardappel.github.io/goose/docs/tutorial.html#2-running-something)).
- `goose run` uses the bundled TinyCC backend in-process; no executable is
  written. It cannot run threaded programs, does not optimize for timing, and
  resolves only documented math C functions plus declared shared libraries
  ([command line §2](https://aardappel.github.io/goose/docs/command_line.html#2-running-a-program)).
- `goose build` writes an executable beside the root file (or `-o`) using
  MSVC, clang-cl, clang, gcc, or cc, selected by `--cc`, `GOOSE_CC`, config,
  or discovery. The generated C is optimized (`/O2` or `-O2`) except under
  `--debug` ([command line §3](https://aardappel.github.io/goose/docs/command_line.html#3-building-an-executable)).
- The docs list no separate compilation or Goose shared-code library; there
  is whole-program compilation and monomorphization
  ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).

## Commands

Facts from [command line §1](https://aardappel.github.io/goose/docs/command_line.html#1-commands):

| Command | Purpose |
|---|---|
| `goose run file.goose` / `goose file.goose` | Compile to C in memory, run via TinyCC |
| `goose build file.goose` | Executable via native C compiler; `--shared` for a library |
| `goose check file.goose` | Parse/typecheck only; no output or execution |
| `goose fetch file.goose` | Fetch declared packages for offline work |
| `goose format file.goose\|dir...` | Rewrite `.goose` files in standard layout; `--check` lists unformatted files |
| `goose toolchain` | Report C compiler, cmake, git, built-in packages, `GOOSE_HOME` |
| `goose version` | Compiler and runtime version |
| `goose lsp` | Language Server Protocol over stdin/stdout |
| `goose completion <shell>` | Shell completion script |
| `goose help [command]` | Help |

## Options relevant to an engine build

From [command line §5](https://aardappel.github.io/goose/docs/command_line.html#5-options-for-run-build-and-check)
and [§3](https://aardappel.github.io/goose/docs/command_line.html#3-building-an-executable):

- `-O0/-O1/-O2` controls Goose inlining; the C compiler's optimization is
  separate.
- `--debug` enables overflow, cast-range, and tag checks and builds C with
  debug info; `-g`/`--debug-info` also maps Goose source lines for stepping.
- `-D NAME[=VALUE]` defines C macros in generated code, including runtime
  switches such as `GS_DEBUG`, `GS_STACK_RESERVE`, `GS_MAX_STACKS`,
  `GS_THREAD_STACK`, `GS_STACK_GAP`, `GS_STACK_BUDGET`, and `GS_SIMD`.
- `--stack-reserve size` changes the per-data-stack address reservation
  (64K..256T; default 2G).
- `--stacks` and `--stats` report stack assignment and compilation facts;
  `--bce-lines`/`--no-bce` inspect or disable bounds-check elimination.
- `--diagnostics json` emits machine-readable errors/warnings.
- `--dry-run` prints build commands; `-v` shows commands and their output.
- `--standalone` embeds the runtime; `-o out.c`, `--emit-runtime`, and
  `--include header.h` support external build systems.
- `--shared --header out.h` builds a shared library with a C host API.

## Native engine dependencies

- `gfx` needs a compiler built with `third_party/SDL`; `audio` and `ui` are
  part of `goose_gfx`; `physics` is in `goose_physics`. The inspected docs
  show response-file flags `goose --gfx-link`, `--ui-link`, and
  `--physics-link`; they say `goose build` links `audio` as part of the gfx
  package, and do not document a separate audio-link flag ([stdlib](https://aardappel.github.io/goose/docs/stdlib.html);
  [command line §8](https://aardappel.github.io/goose/docs/command_line.html#8-writing-the-c-yourself)).
- A compiler without these packages can typecheck and emit C but cannot run
  such a program in-process ([stdlib: gfx](https://aardappel.github.io/goose/docs/stdlib.html#gfx)).
- `goose run` builds package C into a loadable library unless compiled in;
  `goose build --dry-run` shows the exact native commands
  ([packages §1–2](https://aardappel.github.io/goose/docs/packages.html)).

## Packages and cache

- Blessed packages are fetched at pinned tags into
  `GOOSE_HOME/pkg`, built once per C compiler under `GOOSE_HOME/build`, or
  supplied compiled-in with `-DGOOSE_BUILTIN_LIBS=all`
  ([packages §§1–2, 5](https://aardappel.github.io/goose/docs/packages.html)).
- Root-file `import name from "source";` pins a git ref or directory; only
  the root declares packages; dependencies are flat and single-version
  ([packages §2](https://aardappel.github.io/goose/docs/packages.html#2-using-a-package)).
- `goose fetch` supports later `--offline`. The LSP never fetches packages
  ([command line §7](https://aardappel.github.io/goose/docs/command_line.html#7-packages)).
- Native parts use plain C sources, CMake targets, or headers; the compiler
  builds them with the selected C compiler
  ([packages §4](https://aardappel.github.io/goose/docs/packages.html#4-making-a-package)).

## Debugging and tooling

- `goose build -g` provides Goose-source stepping, a `.debug.json` describing
  Goose types/scopes, and disabled inlining unless `-O` overrides
  ([command line §3](https://aardappel.github.io/goose/docs/command_line.html#3-building-an-executable)).
- The LSP offers diagnostics, hover, definition/references/rename, symbols,
  semantic highlighting, signatures, completion, inlay hints, folding, code
  lenses, and formatting
  ([command line §10](https://aardappel.github.io/goose/docs/command_line.html#10-the-language-server)).
- The official docs also include a dedicated [debugging guide](https://aardappel.github.io/goose/docs/debugger.html);
  it was not read in this research pass.

## Engine-relevant implications

- Fact: the toolchain can produce native executables and shared libraries,
  and supports C code integration. The docs name Windows, Linux, and macOS
  prerequisites; this establishes the mechanism for desktop distribution
  but no built game was verified here.
- Inference: a desktop game distribution is feasible with `goose build`, but
  assets, native packages, and platform behavior still need a release test.
- Fact: threaded builds, real optimization, and package native linking
  require an external C toolchain; the in-process runner is a development
  convenience, not the shipping path.
- Inference: CI should pin the Goose commit and native package refs, install
  the C/CMake/git prerequisites, and exercise `goose build` on every target.
  The docs do not promise a hermetic toolchain.
- Inference: choose a single C compiler family per shipped platform, because
  package native parts are built per compiler and C ABI/layout details matter.

## UNKNOWN

- Supported target operating systems/architectures for each optional engine
  package beyond the SDL3/Box3D backend statements.
- Exact release/versioning policy and long-term API stability of Goose and
  `goose_gfx`/`goose_physics`.
- The exact native link command for an audio-only program. The docs state
  that audio is part of the gfx package and that `goose build` links it, but
  do not show a standalone audio-link flag in the inspected sections.
- Cross-compilation support; the inspected docs describe native C compiler
  discovery, not a cross-compilation workflow.