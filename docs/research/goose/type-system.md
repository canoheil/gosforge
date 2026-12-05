# Type system

Primary sources: [reference §§3–5, 8–11](https://aardappel.github.io/goose/docs/reference.html)
and [tutorial §§3–10](https://aardappel.github.io/goose/docs/tutorial.html).
This is a practical summary for engine design, not a full normative grammar.

## Static, sized types

- Goose is statically typed and monomorphizes generics. An untyped parameter
  is generic; `<T>` can require equal types or name a type not carried by an
  argument ([tutorial §13](https://aardappel.github.io/goose/docs/tutorial.html#13-generics-and-blocks-that-disappear)).
- Integer types: `i8 i16 i32 i64` and `u8 u16 u32 u64`, two's complement.
  `i64` is the conventional count/index type. Float types are `f32` and
  `f64` (IEEE). `bool` is one byte
  ([reference §3](https://aardappel.github.io/goose/docs/reference.html#3-scalars-and-arithmetic)).
- Arithmetic occurs at the operands' width. Implicit widening is allowed
  (for example `u8` into `i64`), but there is no silent common promotion to
  64 bits when the operand types do not unify; narrowing requires `as`
  (checked in debug) or `as!` (unchecked). Mixed same-width signed/unsigned
  or `u64`/signed values require a cast
  ([reference §3](https://aardappel.github.io/goose/docs/reference.html#3-scalars-and-arithmetic)).
- Integer `/` truncates toward zero; `%` is Euclidean and nonnegative. `std`
  supplies `rem` and `div_euclid` ([tutorial §3](https://aardappel.github.io/goose/docs/tutorial.html#3-familiar-syntax)).
- Unsigned overflow wraps in every build. Signed overflow aborts in debug and
  wraps in release. Division/remainder by zero aborts
  ([reference §3](https://aardappel.github.io/goose/docs/reference.html#3-scalars-and-arithmetic)).

## Aggregate and dynamic types

- `struct` fields are packed in declaration order. Fields may be fixed,
  variable-size, or a single resizable tail. Explicit `pad` fields can match
  a foreign layout ([reference §§5, 8](https://aardappel.github.io/goose/docs/reference.html#8-structs)).
- `enum` is the ADT (tagged union). **Fixed mode** (`Shape`) stores the
  largest variant in every value and is indexable/overwritable. **Variable
  mode** (`Shape..`) stores each variant at its own size and can be referred
  into, but not overwritten or indexed
  ([tutorial §9](https://aardappel.github.io/goose/docs/tutorial.html#9-enums-in-two-sizes)).
- `match` is exhaustive and can bind payloads. Case functions overload on
  variant types and provide checked dispatch without vtables
  ([tutorial §9](https://aardappel.github.io/goose/docs/tutorial.html#9-enums-in-two-sizes)).
- The array family differentiates fixed (`T[k]`), frozen variable (`T[]`,
  `T[varint]`), capacity-limited (`T[..k]`, `T[..]`), grow-only (`T[>..]`),
  and grow-shrink (`T[>..<]`) arrays. All are `[metadata][elements]`, inline
  and packed. Fixed values live on the native stack/in registers; variable
  and resizable values are stored on data stacks as part of their owning
  value. Only the two resizable kinds are subject to the one-resizable-per-
  stack rule ([reference §§4–5](https://aardappel.github.io/goose/docs/reference.html#5-the-array-family)).
- Strings are any `u8` array type. `u8[>..]` is a builder, `u8[]` a frozen
  inline string, `u8[..k]` a small inline string, and `u8[:]` a view.
  String literals are `const u8[:]` in static read-only data
  ([tutorial §6](https://aardappel.github.io/goose/docs/tutorial.html#6-strings-are-byte-arrays)).

## References, slices, and optionals

- `T&` is a non-null machine reference with no arithmetic or casts. It is
  transparent: expressions operate on its target, not the reference itself
  ([reference §10](https://aardappel.github.io/goose/docs/reference.html#10-references-and-optionals)).
- `T[:]` is a reference plus count (a checked span); it accepts every array
  kind and subrange without copying
  ([tutorial §7](https://aardappel.github.io/goose/docs/tutorial.html#7-slices-that-cannot-dangle)).
- `T?` is a nullable reference with no extra storage; flow narrowing via
  `if`, `while`, `guard`, `assert`, or comparison with `null` is mandatory
  before use ([reference §10](https://aardappel.github.io/goose/docs/reference.html#10-references-and-optionals)).
- Relative references (`T&<u32>`, `T&<u32 in pool>`) store narrow offsets for
  compact, relocatable structures; widths may be `u8`, `u16`, `u32`, `u64`,
  or `varint` ([tutorial §10](https://aardappel.github.io/goose/docs/tutorial.html#10-linking-things-without-pointers)).
- Fixed-size values copy on assignment. Non-fixed values bind by reference
  implicitly and need an explicit `copy(x)` for an independent value
  ([reference §4](https://aardappel.github.io/goose/docs/reference.html#4-where-values-live)).

## Engine-specific type facts

- `vec` provides generic `vec2/3/4<T>`, with `float2/3/4`, `double2/3/4`,
  and `int2/3/4` aliases; arithmetic is elementwise and scalar broadcasting
  is built in ([stdlib: vec](https://aardappel.github.io/goose/docs/stdlib.html#vec)).
- `mat` provides square matrices as columns, including 2D homogeneous
  `float3x3` transforms and a four-argument `ortho` with near -1/far 1
  ([stdlib: mat](https://aardappel.github.io/goose/docs/stdlib.html#mat)).
- `physics` has its own `float3`, `Quat`, `Transform`, `Mat3`, `AABB`,
  `Plane`, and other types in the `physics` namespace; these are not
  necessarily interchangeable with `vec`/`quat` types
  ([stdlib: physics, Values](https://aardappel.github.io/goose/docs/stdlib.html#values)).

## UNKNOWN

- Exact layout/alignment guarantees for every aggregate combination under
  every C backend. The docs state packing and mention `pad`, but a full ABI
  table was not studied.
- Cross-package type identity and conversion between `vec` and physics
  geometry types was not documented in the inspected sections. Do not assume
  implicit conversion.
- The complete set of compile-time constant-expression rules beyond the
  array-size examples was not studied.