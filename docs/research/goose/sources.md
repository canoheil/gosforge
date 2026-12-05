# Sources inspected and research coverage

## Official source snapshot

- Documentation site: <https://aardappel.github.io/goose/docs/>
- Repository: <https://github.com/aardappel/goose>
- Commit read: `3fcfb2fd38d8b96d21d7e6baa32c666ce0d60d22`
  (2026-12-01). Local research copy: `/tmp/goose-official`.
- The docs index says the static site is built from the repository Markdown
  ([`docs/index.md`](https://github.com/aardappel/goose/blob/3fcfb2f/docs/index.md);
  [`docs/site/README.md`](https://github.com/aardappel/goose/blob/3fcfb2f/docs/site/README.md)).
  The website fetch failed with a service-level 403; the repository at the
  same commit was available. No compiler source was studied.

## Pages read

| Source | Coverage |
|---|---|
| [`docs/index.md`](https://github.com/aardappel/goose/blob/3fcfb2f/docs/index.md) | Documentation map and canonical reading order |
| [`README.md`](https://github.com/aardappel/goose/blob/3fcfb2f/README.md) | Positioning, features, installation/build context |
| [`docs/tutorial.md`](https://github.com/aardappel/goose/blob/3fcfb2f/docs/tutorial.md) | Complete tutorial, all 20 sections |
| [`docs/reference.md`](https://github.com/aardappel/goose/blob/3fcfb2f/docs/reference.md) | Targeted sections: 3, 4, 5, 10, 17, 21, 22, 23 |
| [`docs/goose_spec.md`](https://github.com/aardappel/goose/blob/3fcfb2f/docs/goose_spec.md) | Section map only; exact rules cited through the reference/tutorial where read |
| [`docs/stdlib.md`](https://github.com/aardappel/goose/blob/3fcfb2f/docs/stdlib.md) | Module conventions, `exception`, `dictionary`, `vec`, `mat`, `quat`, `math`, `os`, `ffi`; full `gfx`, `audio`, `physics`, `ui`; targeted serialization context |
| [`docs/packages.md`](https://github.com/aardappel/goose/blob/3fcfb2f/docs/packages.md) | Complete packages/build guide |
| [`docs/command_line.md`](https://github.com/aardappel/goose/blob/3fcfb2f/docs/command_line.md) | Complete command, build, check, package, C interop, format, LSP, environment guide |
| [`samples/README.md`](https://github.com/aardappel/goose/blob/3fcfb2f/samples/README.md) | Complete sample catalogue, including both games |
| [`samples/30_mini_minecraft.goose`](https://github.com/aardappel/goose/blob/3fcfb2f/samples/30_mini_minecraft.goose) | Entry point/frame loop and game architecture, not every line |
| [`samples/31_mini_doom.goose`](https://github.com/aardappel/goose/blob/3fcfb2f/samples/31_mini_doom.goose) | Header, asset loading approach, entry/frame loop, audio use; not every line |

Pages were not reread wholesale after extraction. The specification's
grammar and full normative rules, compiler internals, editor/debugger guides,
and design notes were not researched beyond the index map.

## Evidence rules

Facts in the topic notes cite an inspected source and section. Inferences
are explicitly marked and are not attributed to Goose. **UNKNOWN** marks a
question not answered by the inspected material. A documented omission can
only be described as an omission if the docs state it (for example, the
tutorial's limitations list); otherwise absence is UNKNOWN.

## Maintenance rule

If the research is extended, pin a newer commit, cite file/section in the
same style, and update only the affected topic note. Do not present platform
behavior or performance as measured in this repository; the docs' benchmark
claims were not independently reproduced.