# Mk patterns that fail the gate

Fix a row when this diff introduced it. Leave a pre-existing line unless the task is to repair it. Language details live in the `mk-lang` skill; this list is only the rejection check.

## Behavior

| Pattern | Why it fails |
| --- | --- |
| `return F()` on a fallible `F` | The error is discarded. Write `return try F()`. |
| `_ =` on a result, or on a linear value | The failure or the resource is silenced. Handle it, propagate it, or consume it with the API that always consumes. |
| `.Must()` where absence is a normal input | `.Must()` panics. Use it only for an invariant the surrounding code already established. |
| A test that cannot fail if the behavior regresses | Assert the observed value, status, or diagnostic. A test that only calls the function does not count. |
| A test deleted or weakened so the suite goes green | Restore the assertion and fix the cause. |
| `requires` as the only guard for a release-build invariant | `requires` is off in `--release`. Enforce that invariant in ordinary code, and run `--profile checked` or a dev test for the contract. |

## Ownership and errors

| Pattern | Why it fails |
| --- | --- |
| A returned view of a local array, a local buffer, or an arena that is freed or reset on the way out | The view dangles. Allocate in the caller's arena, or copy into storage the caller owns. |
| A linear resource stored in an arena `List` or with `Arena.Put` | That is rejected. Own handles in a `HeapList` and release each one. |
| `onerr` releasing a by-value parameter the caller still owns after failure | The caller owns that value on the error path. Do the fallible work before the final transfer. |
| An error value holding a `str` borrowed from a parameter or buffer | The payload must live for the whole program, or the error should carry an offset and let the caller format the input. |
| A result overwritten or left live at the end of a scope | Handle it or propagate it on every path. |
| A loan still used after the same place is mutated, including `mut xs[i]` and `mut xs[j]` | End the loan, copy the value, or take disjoint references with `GetPair` or `SplitAt`. |
| An exported function, method, or `fn` type missing the `from` or `into` clause the signature requires | Write the clause. The compiler infers those only for a function private to its module. |
| `match` on another package's `open` error set with no `_` arm | Open sets grow. The wildcard arm is required. |
| `str` indexed with `s[i]`, `==` between error sets, or `==` between optionals | Use `Byte`, `AsBytes`, or `Scalars`; use `is err(...)`; use `is some` / `else`. |

## Shape

| Pattern | Why it fails |
| --- | --- |
| A new helper that repeats an operation `mk query` already finds | Call the existing operation. |
| A package name containing a hyphen | A package name is one identifier. |
| An interface or wrapper added for a single caller with no second use | Keep the direct call. |
| Names this diff introduced that break PascalCase for functions, types, constants, and methods, or snake_case for fields, locals, and parameters | Rename them to the language convention. |
| A comment this diff added that retells the code, or a `///` block written as a document | Keep the comment rules in the skill. A contract that the signature already states does not need a paragraph. |
