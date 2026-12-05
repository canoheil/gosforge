# STATUS.md — Gosforge

Snapshot of the actual repository state. Update only with evidence.
Detailed milestone tasks live in `docs/milestones/`; scope lives in
`ROADMAP.md`.

_Last updated: 2026-12-05 (UTC)_

## Current development phase

**M0 — Foundation and validation.** M0.0 (documentation) and **M0.1 (toolchain
install, pin, and run verification) are complete**. The Goose compiler is
installed and working, `gfx` is verified to be compiled in and to render on
Direct3D 12. Next is M0.2, whose first task is closing the one remaining
toolchain gap: `goose build` of a `gfx` program with this host's `gcc`.

No engine code exists and none should be written until M0 and P1 pass.

## Completed work

- **M0.0 Documentation bootstrap** — project contract, roadmap, status,
  architecture proposal, ADR process, milestone breakdown, evidence log.
- **M0.1 Goose toolchain validation** (evidence:
  `docs/milestones/M0-evidence.md` §M0.1)
  - Downloaded `goose-v2026.5-windows-x64.zip` from the official releases page
    and verified its SHA-256 against the release's `SHA256SUMS` (`OK`).
  - **Fact:** release tag `v2026.5` is exactly the commit the research is
    pinned to (`3fcfb2fd38d8b96d21d7e6baa32c666ce0d60d22`). Research and
    toolchain are the same source.
  - Installed to `C:/Users/canoheil/goose/goose-v2026.5` with a `current`
    PATH entry; pinned in `.goose-version`.
  - `goose v2026.5 (runtime e5a0f153665a)`; `goose toolchain` reports
    `built in: physics, gfx, audio, ui` — **the research UNKNOWN is resolved:
    the stock release does contain `gfx`.**
  - `goose check`, `goose run`, and `goose build` verified on a plain program;
    built binary executes.
  - `gfx` verified: window opens, frames run, `gfx::driver()` = `direct3d12`,
    `screen_size` correct, clean shutdown. Verified with an **empty
    `GOOSE_HOME`**, so nothing was fetched from the network.
  - Official `27_gfx_cube` sample verified in-process: shaders, buffers,
    uniforms, pipelines, draw, screenshot.
  - `gfx` package rebuilt from source with MinGW (SDL 3.4.16, Nuklear 4.13.3,
    d3d12 + vulkan backends, 283/283 targets) and a native `gfx` executable
    linked and run successfully with `gcc`.
- **Research is preserved unmodified.** No file under `docs/research/goose/`
  was edited.

## Work in progress

- **M0.2 preparation.** The native `goose build` path for `gfx` programs needs
  a policy decision. A workaround is proven; it is not yet automated.

## Known blockers

1. **`goose build` of a `gfx` program fails with the host `gcc`.**
   The shipped `pkg/gfx/lib/*.lib` are MSVC-built; linking them with MinGW `ld`
   produces 1616 undefined-reference errors (`__security_cookie`,
   `__GSHandlerCheck`, `__chkstk`, MSVC CRT stdio). Upstream README states
   `goose build` on Windows needs Visual Studio 2022+ or clang. Neither is
   installed (`cl`, `clang-cl`, Windows SDK, `vswhere` all absent).
   **Not a Goose defect** — a host toolchain gap with two proven resolutions
   (see below). Blocks only the `gfx` + `goose build` combination, not the
   compiler, not `gfx`, and not P1's in-process path.
2. **Repository has no commits yet.** All foundation and M0.1 files are
   untracked on `main`.

## Resolutions available for blocker 1

| Option | Cost | Evidence |
|---|---|---|
| **A.** Rebuild the `gfx` package from source with MinGW and link manually | No new system software; proven | `libSDL3.a`/`libgoose_*.a` built, native exe linked and ran |
| **B.** Install Visual Studio 2022 Build Tools (`winget install Microsoft.VisualStudio.2022.BuildTools`) | ~2–6 GB install, system mutation | `winget` v1.30.310 present; package available (17.14.45) |
| **C.** Install `clang`/`clang-cl` + Windows SDK | Medium install | Not present; not tested |

Option A is preferred for M0 because it keeps the toolchain free of a
proprietary multi-GB install, matches upstream's documented "build the package
with your own C compiler" path, and was verified end to end. Choosing between
A and B is an ADR (native link policy) that must be written before M0.2
automates either path.

## Environment (verified)

| Item | Value |
|---|---|
| Host OS | Windows 10 (10.0.19045), x86_64 (AMD64) |
| Shell | MSYS2 / MINGW64 |
| Goose | **v2026.5**, runtime `e5a0f153665a`, installed at `C:/Users/canoheil/goose/current` |
| Goose built-in packages | `physics, gfx, audio, ui` |
| C compiler | `gcc` 16.2.0 (MinGW-W64 UCRT), goose id `gcc-16.2.0-0b42d488` |
| C++ compiler | `g++` 16.2.0, C++20 OK |
| CMake / Ninja / git | 4.4.4 / present / 2.54.0.windows.1 |
| GPU backend actually used | Direct3D 12 |
| MSVC / clang-cl | **not installed** |
| `GOOSE_HOME` | `C:/Users/canoheil/.goose` (default) |

Primary development platform remains **Windows x64** (ADR-0002).

## Technical risks

| Risk | Impact | Status |
|---|---|---|
| Host `gcc` cannot link shipped MSVC package archives | `goose build` unusable for gfx as shipped | **Confirmed**; two resolutions proven/costed |
| MinGW-built native `27_gfx_cube` hung on repeated runs | Unknown cause (sample, link order, or swapchain) | **Open**; must be triaged in M0.2 before relying on native builds |
| Hand-rolled link command is not yet scripted | Manual step is error-prone, not reproducible in CI | M0.2 + ADR |
| Optional packages change across Goose releases | API/ABI churn | Pin `v2026.5` + research commit; re-validate on upgrade |
| 2D renderer design unproven | M2 may need rework | M0.4 and P1 gate it |
| No 2D physics library | Engine owns collision | ADR-0003 (Proposed) |
| No audio-file decoding | Asset pipeline gap | M10 |
| No closures / runtime fn pointers / dynamic dispatch | Conventional ECS/plugin designs unusable | AGENTS.md §3.4 |
| Whole-program compilation, no hot reload | Slow iteration | M11 |
| Performance assumptions unbacked | Rendering/entity designs unvalidated | Benchmarks required per milestone |
| Case-insensitive filesystem + module paths | Import surprises | AGENTS.md §5 |

## Last verified build / test status

Verified 2026-12-05 on Windows 10 x64, Goose v2026.5, MinGW `gcc` 16.2.0:

| Command | Result |
|---|---|
| `goose version`, `goose toolchain`, `goose help build` | PASS |
| `goose check hello.goose` | PASS |
| `goose run hello.goose` | PASS |
| `goose build hello.goose` (plain program) | PASS |
| `goose check window.goose` (imports `gfx`) | PASS |
| `goose run window.goose` (window, 5 frames, D3D12) | PASS |
| `goose run 27_gfx_cube.goose -- --frames 2` | PASS |
| `goose build window.goose` (`gfx`) | **FAIL** (1616 MSVC symbols) |
| CMake build of `goose_gfx` v2 with MinGW | PASS (283/283) |
| Native gfx exe linked with MinGW libs and executed | PASS |
| Tests | none exist; no test framework chosen (UNKNOWN in research) |

Full command transcript: `docs/milestones/M0-evidence.md`.

## Exact next recommended task

**M0.2 — Verify and automate the `gfx` native build path, then the dependency
chain.**

1. **Write the native-link ADR** (`docs/decisions/0004-*`) choosing option A
   (MinGW-built package libs) or B (MSVC Build Tools) for `goose build`.
   Without it, M0.2 automation has no stable target.
2. Automate option A in `tools/build.sh`: configure + build `goose_gfx` v2, then
   emit C with `goose -o`, link with the verified gcc command, run.
3. **Triage the native `27_gfx_cube` hang** recorded above before depending on
   native builds.
4. Then continue M0.2 proper: `goose build --dry-run` survey, link-flag
   (`--gfx-link msvc|cc`) resolution, and the smallest `gfx` window program as
   a committed example.

Acceptance for M0.2 remains as written in `ROADMAP.md`: a committed program that
`check`s, `build`s, and runs, with the exact native commands recorded.

## Open questions blocking confidence

- **Licence is not chosen.** Required before distributing binaries. Owner:
  maintainer.
- Why did the MinGW-linked `27_gfx_cube` hang while `vis.exe` did not? (M0.2)
- Should the project ship MSVC or MinGW as the canonical Windows toolchain?
  (ADR needed; affects CI and every later platform claim)
- Is `gfx::delta_time()` clamping usable as-is for a 2D loop? (M0.3/M0.5)
- Does `mat::ortho` + `gfx` top-left texture origin need UV flipping? (M0.4)
- Which world y-axis? (not yet decided; validate in M0.4)

See `docs/architecture/overview.md` §Open questions for the full list.