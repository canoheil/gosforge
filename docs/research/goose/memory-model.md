# Memory model and ownership

Primary sources: [tutorial §§1, 4, 7–12, 17–18](https://aardappel.github.io/goose/docs/tutorial.html)
and [reference §§4–5, 8–14](https://aardappel.github.io/goose/docs/reference.html).

## Documented model

- A program uses the native call stack, static data for literals/constants,
  and **N compiler-assigned data stacks**. There is no `malloc`, free list,
  GC, reference counting, or destructor
  ([reference §4](https://aardappel.github.io/goose/docs/reference.html#4-where-values-live)).
- A data stack is a large address-space reservation with a bump pointer.
  Values are pushed in lifetime order and reclaimed en masse by restoring the
  pointer at scope exit. At most one **resizable** value is live per stack,
  so growth never moves data and never checks capacity
  ([reference §4](https://aardappel.github.io/goose/docs/reference.html#4-where-values-live)).
- Non-fixed values are constructed directly in their final destination,
  through calls and branches. Returning a growable array by value does not
  copy it ([reference §4](https://aardappel.github.io/goose/docs/reference.html#4-where-values-live)).
- References into a growing array remain valid because elements never move.
  `push` returns a reference to the new element
  ([tutorial §4](https://aardappel.github.io/goose/docs/tutorial.html#4-where-values-live)).
- Fixed-size values copy on assignment; variable/resizable values bind by
  reference unless explicitly copied
  ([reference §4](https://aardappel.github.io/goose/docs/reference.html#4-where-values-live)).

## Ownership and lifetime checking

- Every reference/slice carries a static **root**: the variable bounding its
  target's lifetime. A reference must not outlive that root or observe the
  target as another type. Functions are specialized by root
  ([tutorial §7](https://aardappel.github.io/goose/docs/tutorial.html#7-slices-that-cannot-dangle)).
- There are no lifetime annotations and no aliasing/exclusivity rules;
  aliasing is allowed because managed values do not share memory across
  threads ([tutorial §7](https://aardappel.github.io/goose/docs/tutorial.html#7-slices-that-cannot-dangle)).
- A grow-only array can still shrink (`pop`, `pop_n`, `resize`, `clear`)
  when the compiler proves no live reference points into it. A grow-shrink
  array's references may live only in variables, not storage
  ([tutorial §5](https://aardappel.github.io/goose/docs/tutorial.html#5-the-array-family)).
- Pools (`slot_pool`, `slice_pool`) safely reuse storage but **do not end
  lifetimes**. `free` adds a slot to a freelist; old references remain
  memory-safe but their contents can be replaced. Stale logical references
  are a program bug ([tutorial §11](https://aardappel.github.io/goose/docs/tutorial.html#11-lifetimes-that-do-not-nest)).

## Consequences for data layout

- Nested records stay inline in one contiguous block. An array of
  variable-size records is sequential (iterable, not indexable); pair it
  with an index of references when random access is required
  ([tutorial §8](https://aardappel.github.io/goose/docs/tutorial.html#8-nested-data-stays-inline)).
- Relative references make compact linked structures and position-independent
  images; `to_bytes`, `bytes_of`, and verified `from_bytes` support saving and
  trusting-by-verification of such data
  ([tutorial §§10, 15](https://aardappel.github.io/goose/docs/tutorial.html#15-saving-and-loading-data-as-bytes)).
- `root struct` bundles independently stored fields, including multiple
  resizable arrays, but may only be a local/global owner and cannot be
  copied, reassigned, or placed inside another value
  ([reference §8, Root structs](https://aardappel.github.io/goose/docs/reference.html#root-structs)).

## Engine-specific constraints and opportunities

- Fact: recursive functions cannot hold growable state across a recursive
  call; scratch must end before recursion or be passed in as caller-owned
  storage ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
- Fact: the docs' game samples use fixed-size arrays and caller-owned
  growable scratch for frame-local vertex/HUD meshes, freeing it at frame
  scope end
  ([`30_mini_minecraft`](https://github.com/aardappel/goose/blob/3fcfb2f/samples/30_mini_minecraft.goose);
  [`31_mini_doom`](https://github.com/aardappel/goose/blob/3fcfb2f/samples/31_mini_doom.goose)).
- Inference: this model favors frame arenas, preallocated pools, stable
  handles/references, and structure-of-arrays data for hot engine paths.
  It does not favor ad hoc per-object allocation or graph structures whose
  lifetime does not nest.
- Inference: stable references and no move-on-grow are a strong fit for
  entities, scene nodes, and asset handles; pools must still enforce logical
  liveness separately.

## UNKNOWN

- Default and maximum number of data stacks depends on program shape; the
  default reservation is documented as 2 GB and `GS_MAX_STACKS` as 1024
  ([command line §5](https://aardappel.github.io/goose/docs/command_line.html#5-options-for-run-build-and-check)),
  but a large engine's actual stack assignment and address-space behavior
  were not measured.
- Performance and cache behavior for large 2D workloads are not measured in
  this research. The documentation's benchmark claims were not reproduced.
- Exact failure behavior when a data stack is exhausted beyond the documented
  abort/`--stack-reserve` guidance was not experimentally verified.