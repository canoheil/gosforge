# M0 evidence log

Paste real command output here as M0 tasks are performed. Never fill this file
prospectively. Each entry: date, task, exact commands, verbatim output summary,
pass/fail, and the resulting change to `STATUS.md`.

## Template

```
### M0.X — <task name>
- Date: YYYY-MM-DD
- Host: <OS / arch / shell>
- Commands:
  ```
  <exact commands>
  ```
- Output (verbatim excerpt):
  ```
  <output>
  ```
- Result: PASS | FAIL
- Notes: <what this proves, what remains UNKNOWN>
- Follow-up: <STATUS.md edits, ADR changes, new tasks>
```

---

## M0.1 — Install and pin the Goose toolchain

- **Date:** 2026-12-05 (UTC)
- **Host:** Windows 10 (10.0.19045) x86_64 AMD64, MSYS2/MINGW64, `gcc` 16.2.0
- **Result:** PASS (compiler install, pin, and run verification), with one
  recorded FAIL (`goose build` of a gfx program) that has a proven workaround.

### Research check before acting

Read `docs/research/goose/toolchain.md` and `sources.md` first. Facts used:

- Prebuilt compilers for Windows x64 exist on the releases page, with the
  graphics, audio, ui and physics packages compiled in (upstream `README.md`,
  "Install a release", verified locally at the pinned tree).
- `goose toolchain` reports C compiler, cmake, git, built-in packages,
  `GOOSE_HOME`.
- `goose run` uses TinyCC in-process; `goose build` needs a native C compiler.
- The research pin is commit `3fcfb2fd38d8b96d21d7e6baa32c666ce0d60d22`.

The pinned research did **not** establish whether a stock release binary
contains `gfx`/SDL3; that was an explicit UNKNOWN. It is resolved here.

### 1. Distribution discovered

```
$ git -C /tmp/goose-official rev-parse HEAD
3fcfb2fd38d8b96d21d7e6baa32c666ce0d60d22
$ git -C /tmp/goose-official rev-list -n1 v2026.5
3fcfb2fd38d8b96d21d7e6baa32c666ce0d60d22
$ git -C /tmp/goose-official describe --tags
v2026.5
```

**Fact:** the pinned research commit is exactly release tag `v2026.5`, so the
release asset and the research describe the same source.

GitHub releases API (`releases?per_page=5`) listed:

```
v2026.5  goose-v2026.5-windows-x64.zip  13251909
v2026.5  goose-v2026.5-linux-x64.tar.gz
v2026.5  goose-v2026.5-macos-arm64.tar.gz
v2026.5  goose-v2026.5-macos-x64.tar.gz
v2026.5  SHA256SUMS
```

### 2. Download and checksum

```
$ curl -L -o goose-v2026.5-windows-x64.zip \
    https://github.com/aardappel/goose/releases/download/v2026.5/goose-v2026.5-windows-x64.zip
HTTP:200 SIZE:13251909

$ sha256sum goose-v2026.5-windows-x64.zip
2dbf66970368896cd02c2f04c1cd0a722d4a0bd11cc30b178aff2e825c2842aa *goose-v2026.5-windows-x64.zip

$ sha256sum -c --ignore-missing SHA256SUMS
goose-v2026.5-windows-x64.zip: OK
```

Pass rule met: checksum matches the release's published `SHA256SUMS`.

### 3. Install

Unpacked to `C:/Users/canoheil/goose/goose-v2026.5`; a `current` directory
beside it is the PATH entry. Archive layout:

```
goose.exe  stdlib/  tcclib/  pkg/{gfx,physics}/  docs/  samples/  vscode/  man/
```

### 4. Version and toolchain

```
$ goose.exe version
goose v2026.5 (runtime e5a0f153665a)

$ goose.exe toolchain
C compiler:   gcc 16.2.0, found on PATH
              C:\Users\canoheil\...\mingw64\bin\gcc.exe
C++ compiler: C:\Users\canoheil\...\mingw64\bin\g++.exe
style:        cc
id:           gcc-16.2.0-0b42d488
cmake:        ...\mingw64\bin\cmake.exe (4.4.4)
git:          C:\Program Files\Git\mingw64\bin\git.exe (2.54.0.windows.1)
built in:     physics, gfx, audio, ui
GOOSE_HOME:   C:/Users/canoheil/.goose
```

**Fact:** `built in: physics, gfx, audio, ui`. This resolves the research
UNKNOWN — the stock Windows release has `gfx` compiled in.

### 5. Smallest valid program

`hello.goose`:

```goose
fn main() {
    print("gosforge: goose toolchain ok\n");
}
```

```
$ goose check hello.goose
(no output)              # exit 0

$ goose run hello.goose
gosforge: goose toolchain ok
                          # exit 0

$ goose build hello.goose
compiling the runtime for gcc 16.2.0
built hello.exe           # exit 0

$ ./hello.exe
gosforge: goose toolchain ok
                          # exit 0
```

Pass rule met: `check`, `run`, `build`, and executing the built binary all
succeed from a clean `GOOSE_HOME`.

### 6. gfx program, in-process

`window.goose` imports `os` and `gfx`, opens a 320x200 hidden window, runs
five frames, calls `gfx::quit()`, reports state, and closes via `defer`.

```
$ goose check window.goose
(no output)              # exit 0

$ goose run window.goose
frames=5 gfx_frame_count=6 screen=320x200
                          # exit 0
```

Then with a visible resizable window:

```
$ goose run vis.goose
frames=5 driver=direct3d12
                          # exit 0
```

**Fact:** a real window is created, frames are produced, and the GPU backend
is **Direct3D 12** (`gfx::driver()` returns `direct3d12`). Also verified with a
fully empty `C:/Users/canoheil/.goose`, proving `gfx` needs no package fetch
and no network.

Official sample, in-process:

```
$ goose run 27_gfx_cube.goose -- --frames 2
drew 2 frames; cube in the middle: true; saved gfx_cube.png: true
                          # exit 0
```

This exercises the full pipeline: `embed_shader`, vertex/index buffers,
uniforms, pipelines, draw, screenshot/readback.

### 7. `goose build` of a gfx program — FAIL

```
$ goose build window.goose
... ld.exe: ...SDL3-static.lib(...SDL_asyncio_generic.obj):
        undefined reference to `__security_cookie'
... ld.exe: ...SDL3-static.lib(...): undefined reference to `__GSHandlerCheck'
collect2.exe: error: ld returned 1 exit status
```

Error census:

```
607  __security_check_cookie
542  __security_cookie
328  __GSHandlerCheck
 51  __chkstk
 23  snprintf
 11  __report_rangecheckfailure
 10  fprintf
 10  __isa_available
  2  __local_stdio_scanf_options
---
1616 undefined references
```

Sources of the references:

```
1527  SDL3-static.lib
  73  goose_gfx.lib
  22  goose_audio.lib
```

Diagnosis: the shipped `pkg/gfx/lib/*.lib` are **MSVC-built** objects
(`.text$mn` sections, `__security_cookie`, `__GSHandlerCheck`) linked against
the MSVC/UCRT C runtime. The host linker is MinGW `gcc`'s `ld`, which supplies
no such symbols. Upstream README states the requirement directly:

> `goose build` also needs a C compiler: Visual Studio 2022 or later, or
> clang, on Windows; gcc or clang elsewhere.

`--standalone` does not help (1606 errors: it still links the package libs).
`--cc msvc` fails with:

```
cannot find the C compiler msvc (--cc) on PATH or in Visual Studio
```

`vswhere.exe` is absent; there is no `cl`, `clang-cl`, or Windows SDK. This is
an environment gap, not a Goose defect.

**Result: FAIL**, with the exact blocker recorded.

### 8. Resolution probe — rebuild the gfx package from source with MinGW

Cheapest path that avoids installing a multi-GB MSVC toolchain, and the path
upstream documents for a compiler built without built-in packages.

```
$ git clone --depth 1 --branch v2 https://github.com/aardappel/goose_gfx
$ cd gfxprobe && git submodule update --init --depth 1
Submodule 'third_party/SDL'    -> fa2c02bb6e21974a89ea9824bc53c9932abe5f9c
Submodule 'third_party/nuklear'-> 9f7750296f176e506c2b24ff55bc24495e2db750

$ cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
...
-- Enabled backends:
--   Video drivers: dummy offscreen windows
--   GPU drivers: d3d12 vulkan
--   Audio drivers: disk dsound dummy wasapi
--   Joystick drivers: dinput hidapi rawinput virtual wgi xinput
-- gfx: SDL 3.4.16 and Nuklear 4.13.3, static
-- Configuring done / Generating done

$ cmake --build build --config Release --parallel
...
[278/283] Linking CXX static library SDL\libSDL3.a
[279/283] Linking C static library libgoose_gfx.a
[280/283] Linking C static library libgoose_audio.a
[282/283] Linking C static library libgoose_ui.a
                          # exit 0, 283/283 targets
```

**Fact:** the gfx package builds cleanly with MinGW `gcc` 16.2.0 + Ninja in
this environment. SDL 3.4.16 builds static with both D3D12 and Vulkan GPU
backends.

### 9. Native gfx executable with MinGW-built libraries — PASS

Emitted C, then linked against the MinGW-built archives:

```
$ goose -o vis.c vis.goose
$ gcc -O2 -Wl,--stack,67108864 vis.c \
    <GOOSE_HOME>/build/runtime/*/*/goose_runtime.o \
    build/libgoose_gfx.a build/libgoose_audio.a build/SDL/libSDL3.a \
    build/libgoose_ui.a \
    -lkernel32 -luser32 -lgdi32 -lwinmm -limm32 -lole32 -loleaut32 \
    -lversion -luuid -ladvapi32 -lsetupapi -lshell32 -ldinput8 \
    -o vis.exe
                          # exit 0

$ ./vis.exe
frames=5 driver=direct3d12
                          # exit 0
```

The official sample was linked the same way (`cube.exe`, 4,713,449 bytes,
link exit 0).

**Known limitation observed:** on repeated runs the natively built
`27_gfx_cube` sample hangs (timeout 124) whereas the trivial window programs run
reliably both in-process and natively. Whether this is a sample bug, a MinGW
link-order issue, or a D3D12 swapchain behaviour under the hand-rolled link is
**UNKNOWN** and must be investigated in M0.2 before any engine work relies on
it. It does not block M0.1's compiler/pin/run acceptance criteria.

### 10. Build-failure isolation to a single cause

- Non-gfx `goose build`: **PASS** (MinGW).
- gfx `goose run` (TinyCC in-process, package compiled into the compiler):
  **PASS**.
- gfx `goose build` with shipped MSVC libs: **FAIL** (1616 MSVC-symbol errors).
- gfx `goose build` equivalent with MinGW-built libs: **link PASS**, run PASS
  for simple programs.

Conclusion: the compiler, the `gfx` package, SDL3, and the D3D12 path are all
functional on this host. Only the *shipped prebuilt package archives* are
ABI-incompatible with the host `gcc` linker.

### Outcome against M0.1 acceptance

| Criterion | Result |
|---|---|
| `goose version` succeeds | PASS |
| `goose toolchain` recorded | PASS |
| Pinned identifier written to `.goose-version` | PASS |
| Blocker 1 in `STATUS.md` removed | PASS (see STATUS.md) |

**M0.1 status: DONE.**
The `goose build` gfx gap is carried into M0.2 as its first task, with the
workaround proven and the native-link policy awaiting an ADR.