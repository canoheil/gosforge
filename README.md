# Gosforge

Gosforge is a **2D game engine written in the
[Goose programming language](https://github.com/aardappel/goose)**.

It aims to provide a small, honest, ownable core for real-time 2D games on
desktop Linux, macOS, and Windows: a deterministic game loop, a 2D renderer
over Goose's low-level `gfx` package, input handling, resource lifetimes,
scenes, entities, 2D collision, animation, and audio.

## Why Goose

Goose is a memory-safe systems language with no heap allocator, garbage
collector, or lifetime annotations. Values live on compiler-assigned data
stacks and are reclaimed at scope exit, which is an excellent fit for engines
built on preallocated pools, frame arenas, and stable references. Goose also
ships optional native packages for graphics (`gfx`, SDL3 over Direct3D 12 /
Vulkan / Metal), audio, a 3D physics backend, and immediate-mode UI — enough to
host a real-time game, but **not** a 2D engine abstraction. Gosforge is the
missing layer.

## Current status

**Phase: M0 — Foundation and validation. No engine code exists yet.**

The repository currently contains the verified Goose language research, the
project's operating rules, roadmap, and architecture proposals.

**Toolchain status:** Goose **v2026.5** is installed and checksum-verified; it
is the exact release corresponding to the pinned research commit. `gfx` is
confirmed compiled into the release and confirmed rendering a window on
Direct3D 12 from this machine. A native `gfx` executable has also been built
and run using a local MinGW build of the gfx package, because the release's
prebuilt package archives are MSVC-built and do not link with the host `gcc`.

Nothing here is advertised as working until it appears in
[`STATUS.md`](STATUS.md) with evidence. Do not expect compilable engine modules
in this repository today.

## Documentation

| Document | What it is |
|---|---|
| [`STATUS.md`](STATUS.md) | Actual current state, blockers, next task |
| [`ROADMAP.md`](ROADMAP.md) | Milestones, dependencies, acceptance criteria |
| [`AGENTS.md`](AGENTS.md) | Development contract for humans and AI agents |
| [`docs/research/goose/`](docs/research/goose/overview.md) | Verified Goose language and library facts (pinned upstream commit) |
| [`docs/architecture/overview.md`](docs/architecture/overview.md) | Proposed engine modules and open questions |
| [`docs/decisions/`](docs/decisions/README.md) | Architectural decision records |
| [`docs/milestones/M0-first-validation.md`](docs/milestones/M0-first-validation.md) | The first validation milestone, in tasks |
| [`docs/milestones/M0-evidence.md`](docs/milestones/M0-evidence.md) | Recorded commands and results for M0 tasks |
| [`.goose-version`](.goose-version) | Pinned Goose compiler release, commit, checksum, and host toolchain facts |

## Development principles

1. **Documentation first.** Decisions are recorded before code.
2. **No invented Goose.** Facts come from the pinned research; anything else
   is labelled a proposal or UNKNOWN.
3. **Small verified slices.** Every milestone task has a command that proves it.
4. **Respect the memory model.** Preallocated data, stable references, scope
   reclamation — no ad hoc allocation patterns.

Read [`AGENTS.md`](AGENTS.md) before contributing.

## License

Not yet chosen. This must be resolved before distributing binaries or
accepting external contributions; see `STATUS.md` open items.