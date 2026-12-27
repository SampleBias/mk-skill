# Writing Mk source

Write the forms below. On a package whose `mk` field is `"0.16"`, `mk fmt` rewrites layout and the short forms, and `mk fix --canonical` rewrites what needs types. Both leave a form alone when the manifest's version does not have it.

## Declarations and types

| Intent | Mk spelling and behavior |
| --- | --- |
| Declare a function | `Twice(n: int): int { return n * 2 }`. Omit the result for `void`. A value-returning function needs an explicit return on each reachable path. Ordinary call arguments are positional. `return F()` does not pass an error on. Write `return try F()`. |
| Bind a local | `limit := 10` is fixed. Use `var total := 0` to reassign or borrow the local for writing. `limit: i32 = 10` gives a type. A declared local needs an assignment on every path to its first read. |
| Name declarations | Use PascalCase for functions, types, constants and methods. Use snake_case for fields, locals and parameters. Shadowing is E0206. An unused local or import is E0208. A parameter may go unused. Write `_ = expr` to discard a value that is not linear and not a result. A fallible expression still needs `try`, `else` or `match`. |
| Carry structured data | Construct a struct by field name, and use a bare name when it matches: `Hit(number, line)` or `Hit(number: 1, line: "ok")`. `Config(host: "127.0.0.1", ..zero)` fills the remaining zero-valid fields. Prefix a declaration and each externally visible field or method with `export`. An exported struct whose private fields decide its kind must say so, such as `export plain view struct Window` (E0410). `mk fix` writes the words the diagnostic's `needs` line names. A record such as `(total: 4, used: 2)` can also serve as a function result. There are no tuples. |
| Define a method | Write `Counter.Add(mut self, n: int) { self.total += n }` in the type's module. `&self` reads, `mut self` writes, and `self` takes a value. A call such as `counter.Add(1)` borrows the receiver automatically. |
| Choose a number type | `int` is pointer-sized and is used for indexes and lengths. `u8` is a byte. Integer overflow and bounds checks run in release too. `*%`, `+%` and `-%` request wrapping. Use `T(x)` for a lossless conversion, `Cast[T](x)` for a checked conversion, and `Trunc[T](x)` when discarding high bits is intended. `requires` contracts are off in `--release` and on in the dev profile and in `--profile checked`. |
| Choose an enum value | Where the expected type is that enum, write `.High` or `.Circle(r: 2)`. `x := .High` is E0711. A statement cannot start with a dot, so a value alone on its line keeps the type name. |
| Access text | `str` is a shared UTF-8 view. `s.Len()` and slice offsets count bytes. `s[i]` is E0308. Use `s.Byte(i)` or `s.AsBytes()` for a byte, and `s.Scalars()` for Unicode scalar values. Slice text at UTF-8 boundaries. `'a'` is a `char`, `b'a'` a `u8`, and `b"abc"` a byte slice. |
| Format output | `try sys.Print("{count} arguments\n", (count: sys.args.Len() - 1))`. A hole in a format literal names a local, a field (`{hit.line}`), or a field of the record. The record is for expressions. For literal output pass only the string. Use `PrintErr` for stderr. |

A newline ends a statement when the grammar permits. Use braces for control flow, `//` for comments and `///` directly above a declaration for generated API docs. A top-level `const` can evaluate Mk code at compile time. Three or more consecutive lines that are only a fallible call, or an assignment from one, go in one `try` block. It has no handler, opens no scope and binds no names. A fallible call among a line's other arguments still needs its own `try`. `mk fmt` writes the block, and turns a block of one or two lines back into separate `try` lines.

```mk
try {
    out.Push("GET ")
    out.Push(path)
    out.Push(" HTTP/1.1\r\n")
    out.Flush(io)
}
```

## Loops, arrays and collections

- `[4]int` is an inline array. `var a: [4]int = [0; 4]` initializes it. `a[lo..hi]` is a half-open shared slice, `a[..]` views the whole array, and `mut a[..]` gives a writable slice of a mutable array. Where a `[]T` or `mut []T` is expected, `&a` and `mut a` coerce. Indexing checks bounds. Use `Get` for a lookup that can miss.
- Use `[left, right] := pair` to unpack a fixed two-element array. Each binding takes ownership of its element if it is linear. The pattern needs one name for every element and a length known where it is checked. `_` skips a plain or droppable element. `..` skips the remaining plain and droppable fields of a struct. Skipping a linear field is E0408.
- `for i in 0..n` counts up to the exclusive upper bound, `for x in xs` visits elements by value, and `for i, x in xs` includes the index for arrays, slices and lists. For an iterator such as `s.Lines()`, use `for line in s.Lines()` and keep an explicit counter if needed.
- Use `for x in &xs` to borrow elements and `for x in mut xs` to mutate through each reference. `for condition { ... }` and `for { ... }` cover conditional and indefinite loops. A value-producing `if` or `match` can also be an operand, as in `xs[if reverse { 1 } else { 0 }]`.
- Join conditions with `&&` when none of them bind a name. When a later condition or the body uses a bound name, separate the conditions with commas: `if n := Port(s), n > 0 { ... }`. One `else` serves the whole chain. `expr else return`, `else fail`, `else break` and `else continue` need no braces.
- `var xs := List[int].New(a)` makes an arena-backed growable list. `try xs.Push(value)` can exhaust the arena. For a counter table, `var counts := Map[str, int].New(a)`, then `entry := try counts.Ensure(word, 0)` and `*entry += 1`. Retaining a text key retains its source. When output order matters, explicitly order the keys or entries.

## Optionals and generics

Use `?T` for absence. Bind with `if value := lookup { ... }`, choose a default with `lookup else { fallback }`, or test with `lookup.IsNone()`, `lookup.IsSome()` or `lookup is some(value)`. `lookup == none` and `lookup == some(1)` are E0308. In a `match`, write `some(_)` or `some(value)`. A bare `some` arm is E0101. This unit runs with `mk test last.mk`.

```mk
Last[T: Plain](items: []T): ?T {
    if items.Len() == 0 { return none }
    return some(items[items.Len() - 1])
}

test "last element or caller default" {
    items := [4, 9]
    Assert((Last(items[..]) else { 0 }) == 9)
    Assert((Last(items[..0]) else { 0 }) == 0)
}
```

The `Plain` bound lets `Last` copy an element out of a shared slice. To compare generic values, bound `T: Ord` or `T: Eq` and call `a.Less(&b)` or `a.Eq(&b)`. `a < b` and `a == b` are E0703. A by-value `T` may be linear, so a function that does not move it onward also needs `T: Plain` (E0402). Define `interface` and `impl Interface for Type` for shared behavior. A type with the methods does not meet the bound until the `impl` is written. Function types use `fn(...): T`. A `fn` value captures nothing. A literal passed to a `const fn` parameter may read the caller's locals. The callee may only call that parameter or pass it on.

## Domain errors and exhaustive decisions

Use `error` for failures the caller can distinguish. An error can carry an offset, a rejected number, or a direct `str` field whose text lives for the whole program. For example, `error Unsupported(feature: str)` can carry a string literal. Supplying a borrowed parameter as its text yields E0605. For input-specific messages, carry the offset and let the caller format the original input.

Combine errors with `|`. `E!T` is a result, `fail` constructs its error path, and `try` propagates that path. A caller can recover with `operation() else e { ... }` or inspect both branches with `match`. To keep a result for later, declare its type explicitly, as in `r: Outside!Band = Classify(n)`. Handle it or pass it on along every path before overwriting it or leaving scope (E0802). Reserve `.Must()` for an established invariant, since a missing or failed value panics.

`x is P` is a `bool`, including `Decode(bytes) is err(Short(need: 2))`. A test that binds a part goes in an `if`, and later conditions join it with commas. `==` between error sets is E0308.

```mk
enum Band {
    Low
    High
}

error Outside(value: int)

Classify(value: int): Outside!Band {
    if value < 0 || value > 100 { fail Outside(value) }
    return if value < 50 { .Low } else { .High }
}

Label(band: Band): str {
    return match band {
        .Low { "low" }
        .High { "high" }
    }
}

test "boundary and rejected input" {
    Assert(Label(try Classify(50)) == "high")
    Assert(Classify(101) is err(Outside(value: 101)))
}
```

In a `match`, `Outside(value)` binds the payload field and `Outside(value: _)` ignores it. A failed `Assert(got == want)` prints the condition and both sides in dev, test and checked builds. A release build prints the place only. The test fails when the invalid input succeeds. In a `match`, a named integer, boolean, character or string constant compares by value. Use `.Name` for enum variants, `module.Name` for another module's constant, and `snake_case` for a new binding.

A test can use `try`. An error that escapes it fails the test. An error that escapes hosted `Main` prints a diagnostic and gives status 1. Return `int` or `E!int` when the command has an exit-status contract. A module can export its own `type Error` union for its public API. Mark a set `open` only when a later release of the same package may add members. An `open` set cannot hold another package's error, including `OutOfMemory` or `Canceled` (E0706). Matching an open error set from another package needs a `_` arm (E0306).

For remaining syntax, consult the matching checkout's [language reference](https://github.com/zerodayokay/Mk-Lang/blob/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd/doc/reference.md) and [grammar](https://github.com/zerodayokay/Mk-Lang/blob/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd/doc/grammar.md).
