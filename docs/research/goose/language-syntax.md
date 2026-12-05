# Syntax, declarations, functions, and control flow

Primary sources: [tutorial §§3–13, 18](https://aardappel.github.io/goose/docs/tutorial.html)
and [reference §§2, 16–20](https://aardappel.github.io/goose/docs/reference.html).
Unless a subsection is named, claims here are from the tutorial's "Familiar
syntax", "Errors", "Generics", and "Limitations" sections.

## Declarations and scoping

- `let` creates an immutable *binding*; `var` allows reassignment. Neither
  makes contents read-only; `const` describes writability of data.
  Types follow names and are inferred where possible
  ([tutorial §3](https://aardappel.github.io/goose/docs/tutorial.html#3-familiar-syntax)).
- Globals use the same syntax. A typed `var` global without an initializer
  gets its type's defaults; struct fields may declare defaults
  ([tutorial §3](https://aardappel.github.io/goose/docs/tutorial.html#3-familiar-syntax)).
- Nested functions can read and write enclosing locals and do not escape
  ([reference §17](https://aardappel.github.io/goose/docs/reference.html#17-functions)).
- Only the root file's global `fn main` is the entry point; imported files'
  `main` functions are ignored
  ([reference §21](https://aardappel.github.io/goose/docs/reference.html#21-program-structure)).

## Functions

- Free functions only: there are no methods or `impl` blocks. `x.f(a)` is
  function-call syntax for `f(x, a)` (UFCS)
  ([tutorial §3](https://aardappel.github.io/goose/docs/tutorial.html#3-familiar-syntax);
  [reference §17](https://aardappel.github.io/goose/docs/reference.html#17-functions)).
- Parameters are immutable bindings unless declared `var`; trailing
  parameters may have call-site defaults. Defaults cannot refer to caller
  locals ([reference §17](https://aardappel.github.io/goose/docs/reference.html#17-functions)).
- Multiple results use `-> A, B`; this is a calling convention, not a tuple
  type. A trailing `bool` or error value is a documented convention for
  success/failure ([tutorial §3](https://aardappel.github.io/goose/docs/tutorial.html#3-familiar-syntax)).
- Function values and trailing blocks are compile-time entities. A trailing
  block uses `it` or explicit parameters, e.g.
  `xs.filter() { it % 2 == 0 }`; closures do not escape
  ([tutorial §13](https://aardappel.github.io/goose/docs/tutorial.html#13-generics-and-blocks-that-disappear);
  [reference §18](https://aardappel.github.io/goose/docs/reference.html#18-generics-and-function-values)).
- Overloading resolves on argument types, and untyped parameters are generic.
  Generics are monomorphized; there are no runtime generic objects
  ([tutorial §13](https://aardappel.github.io/goose/docs/tutorial.html#13-generics-and-blocks-that-disappear)).

## Control flow

- `if`, `match`, `block`, and `{}` are expressions. A block's value is its
  trailing expression, so no ternary is needed
  ([tutorial §3](https://aardappel.github.io/goose/docs/tutorial.html#3-familiar-syntax)).
- `guard cond;` continues only when true; `guard cond else { … }` runs the
  else block. `block { ... break value; }` gives `break` a non-loop target
  ([tutorial §3](https://aardappel.github.io/goose/docs/tutorial.html#3-familiar-syntax)).
- Loops are `for x in ...`, `while`, and `loop`. `for &x in xs` binds by
  reference for mutation; `for x, i in xs` also gives the index
  ([tutorial §3](https://aardappel.github.io/goose/docs/tutorial.html#3-familiar-syntax)).
- `defer` runs at block exit by fallthrough, `break`, `continue`, `return`,
  or a passing `return … from`; the defers entered so far run latest first,
  and a defer body may not jump out
  ([tutorial §3](https://aardappel.github.io/goose/docs/tutorial.html#3-familiar-syntax)).
- Recursion is opt-in: the entry of a cycle is `recursive fn`, every member
  has an explicit signature, and a member cannot hold growable data across a
  recursive call ([tutorial §§13, 18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).

## Errors and failure

- There is no built-in exception mechanism or `Result` type, and no mandated
  error convention. Documented idioms are a trailing `bool`, a nullable
  reference (`T?`), or `return E from f` ([tutorial §12](https://aardappel.github.io/goose/docs/tutorial.html#12-errors-and-return--from)).
- `return E from f` returns `E` from the innermost active call to `f`,
  unwinding intervening frames. Its validity is checked statically, and it
  uses a hidden discriminant rather than an unwinder
  ([tutorial §12](https://aardappel.github.io/goose/docs/tutorial.html#12-errors-and-return--from)).
- `assert`, `abort(msg)`, and `exit(code)` stop execution; the checker knows
  `abort` and `exit` never return
  ([tutorial §12](https://aardappel.github.io/goose/docs/tutorial.html#12-errors-and-return--from)).
- The `exception` module packages `return … from` as `try<E>(body) { error
  => … }`, `try<E>(body)` and `try<E>(body, catch, finally)`, plus `throw`.
  Only `throw` calls are caught; runtime failures, `abort`, and `exit` are
  not catchable, and there is no stack-trace facility
  ([stdlib: exception](https://aardappel.github.io/goose/docs/stdlib.html#exception)).

## Syntax limits worth designing around

- No closures that escape, no runtime function pointers, and no dynamic
  dispatch beyond ADT tags/case functions
  ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
- No labeled break is listed among v1 omissions; `block` covers some early
  exits ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).
- Whole-program compilation and monomorphization affect plugin and hot-reload
  designs; there is no separate compilation or shared library of Goose code
  ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).