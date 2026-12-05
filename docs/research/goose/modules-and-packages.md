# Modules, packages, imports, and C interoperability

Primary sources: [reference §§21, 24](https://aardappel.github.io/goose/docs/reference.html),
[packages guide](https://aardappel.github.io/goose/docs/packages.html), and
[tutorial §§16, 19](https://aardappel.github.io/goose/docs/tutorial.html).

## Modules and namespaces

- A program is compiled whole from a **root file** named on the command line
  ([reference §21](https://aardappel.github.io/goose/docs/reference.html#21-program-structure)).
- `import a.b.c;` loads `a/b/c.goose` once. Resolution order: package root,
  declared package module, standard library. A leading dot resolves relative
  to the importing file ([reference §21](https://aardappel.github.io/goose/docs/reference.html#21-program-structure)).
- `namespace image;` places declarations in `image`; access is
  `image::name`. `::name` reaches a shadowed global/builtin. Namespace aliases
  are file-local. There is no privacy, re-export, or nested namespaces
  ([reference §21](https://aardappel.github.io/goose/docs/reference.html#21-program-structure)).
- UFCS and the `format` hook resolve through the receiver's type namespace
  ([reference §21](https://aardappel.github.io/goose/docs/reference.html#21-program-structure)).

## Packages

- A package is a directory with an entry `name.goose`, optional further
  modules, and optional C. Packages the compiler knows by name are
  *blessed* (`src/blessed.txt`); the docs demonstrate blessed `gfx` and
  `physics` imports. `audio` and `ui` are modules of the `goose_gfx`
  package. A compiler configured with `-DGOOSE_BUILTIN_LIBS=all` can compile
  these in ([packages §2](https://aardappel.github.io/goose/docs/packages.html#2-using-a-package);
  [stdlib intro](https://aardappel.github.io/goose/docs/stdlib.html)).
- Import syntax for a non-blessed package:
  `import mylib from "joe/mylib@v2";` (GitHub/tag),
  `import mylib from "github.com/joe/mylib@commit";`,
  `import mylib from "https://host/repo.git@branch";`, or
  `import mylib from "../mylib";` for a directory
  ([packages §2](https://aardappel.github.io/goose/docs/packages.html#2-using-a-package)).
- **Only the root file declares packages.** Other files, including library
  files, express requirements that the root must satisfy. Dependencies are
  flat, pinned, and single-version
  ([packages §2](https://aardappel.github.io/goose/docs/packages.html#2-using-a-package)).
- A program's native sidecar is `foo.build` beside `foo.goose`, with keys
  such as `c_sources`, `c_include`, `c_defines`, `c_flags_cc`, `c_libs`,
  platform-suffixed variants, `dylibs_linux`, and `output`
  ([packages §3](https://aardappel.github.io/goose/docs/packages.html#3-a-program-with-c-of-its-own)).
- A package may build plain C, a CMake target, or only headers, and may
  declare `main_thread_only = true;` to make calls from `thread_fn` a
  compile error ([packages §4](https://aardappel.github.io/goose/docs/packages.html#4-making-a-package)).
- `embed_file("path")` reads a file at compile time as `const u8[:]` static
  data; `embed_shader` does the same for GLSL and compiles it for gfx
  ([reference §21](https://aardappel.github.io/goose/docs/reference.html#21-program-structure);
  [stdlib: shaders](https://aardappel.github.io/goose/docs/stdlib.html#shaders)).

## Calling C from Goose

- `extern fn name(...) -> ...;` binds a Goose signature to a C symbol;
  `= "symbol"` selects a different symbol. `extern "lib" { ... }` loads a
  shared library by name at startup
  ([tutorial §16](https://aardappel.github.io/goose/docs/tutorial.html#16-calling-c);
  [packages §4](https://aardappel.github.io/goose/docs/packages.html#4-making-a-package)).
- Crossable types are documented as C-shaped scalars, `bool`, flat
  fixed-size structs/arrays (by value or reference), slices of those (passed
  as `{data, len}`), and `u8[>..]&` builders; other types are rejected at
  declaration ([tutorial §16](https://aardappel.github.io/goose/docs/tutorial.html#16-calling-c)).
- `ffi::cstr` and `ffi::bytes` copy foreign memory into Goose storage; the
  pointer and length are trusted as in C
  ([stdlib: ffi](https://aardappel.github.io/goose/docs/stdlib.html#ffi)).

## Calling Goose from C

- `export fn` (optionally `export "symbol" fn`) makes a Goose function
  callable from C. With `--header`, generated C has no `main`; the C host
  calls `goose_init(argc, argv)`, then exported functions, and
  `goose_exit()` afterwards ([tutorial §19](https://aardappel.github.io/goose/docs/tutorial.html#19-calling-goose-from-c)).
- Generated exports are not thread-safe; call them on the thread that
  called `goose_init` ([tutorial §19](https://aardappel.github.io/goose/docs/tutorial.html#19-calling-goose-from-c)).
- `goose --standalone --header hello.h -o hello.c hello.goose` produces a C
  file and header for a C host ([tutorial §19](https://aardappel.github.io/goose/docs/tutorial.html#19-calling-goose-from-c)).
- Goose structs are packed, not naturally aligned; generated C names are
  not a stable binary ABI contract. Adapters must account for the foreign
  API's actual representation
  ([packages: Using Goose types in a C header](https://aardappel.github.io/goose/docs/packages.html#using-goose-types-in-a-c-header)).

## Engine-relevant implications

- Fact: the module system is whole-program and monomorphized; the docs list
  no separate compilation or Goose shared libraries
  ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
- Inference: platform backends, third-party libraries, and asset codecs
  should be reached through native packages/`extern fn`, not through a Goose
  plugin ABI. Hot reload of Goose gameplay code is not supported by the
  documented compilation model.
- Inference: package pinning and the flat dependency rule simplify build
  reproducibility, but native dependencies still require git, CMake, and/or
  a C toolchain as documented.