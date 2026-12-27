---
name: mk-lang
description: Write, build, test, and debug programs in the Mk systems programming language from zerodayokay/Mk-Lang (0.16). Use for Mk source, pkg.mk packages, first-party kits, the Mk standard library, ownership and flow diagnostics, or reducing a suspected Mk compiler regression.
---

# Programming in Mk

Start with the project's `pkg.mk`, nearby `.mk` files, and `mk version`. The version line names the Mk compiler and its LLVM tools. Follow the project's declared `mk` minimum. `mk fmt` and `mk fix --canonical` write a short form only when that minimum has it. This skill covers Mk 0.16.0 at [upstream commit b8fe652](https://github.com/zerodayokay/Mk-Lang/tree/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd) (tag `v0.16.0`). The syntax of that release is the last planned syntax change. The longer spellings still compile, and the next release rejects them with an automatic fix.

## Start a program

`mk new NAME` writes `mk: "0.16"`, a manifest and a bin root. A name must be one identifier. A hyphen is a usage error. A standalone file can be this argument-counting CLI. The record supplies an expression. A hole in the format literal can instead name a local or a field, such as `{hit.line}`.

```mk
export Main(sys: &System): WriteError!void {
    try sys.Print("{count} arguments\n", (count: sys.args.Len() - 1))
}
```

Run `mk run main.mk -- red green` and expect `2 arguments`. Open the [complete linepick package](assets/linepick/pkg.mk) for a working boundary between a [CLI with file I/O](assets/linepick/src/main.mk) and a [search module with tests](assets/linepick/src/search/search.mk). It uses only the embedded standard library and is written for Mk 0.16. To exercise it, run `python3 scripts/check-example.py --mk /path/to/mk` from this skill's directory.

## Work from compiler evidence

1. Give each function the capabilities it needs. Parameter order is receiver, then arena or allocator, then `Io`, then the rest. A parser can take `str`, a collector can take `&Arena`, and a file operation takes `Io`. Decide which input backs each returned view and which failures the caller should handle.
2. Look up an unfamiliar operation before writing around it. From the package root, use `mk query find append`, `mk query members List`, `mk query import ReadText`, or `mk doc std.fs`. Read the signature for the receiver, allocator, error set and result sources. When a diagnostic is a habit from another language, open the checkout's [doc/agents.md](https://github.com/zerodayokay/Mk-Lang/blob/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd/doc/agents.md) before writing a helper.
3. Run `mk check` after connecting modules. For a diagnostic, use `mk explain CODE` and follow the reported source location and facts. `mk fix` applies `proven` edits only. `mk fix --canonical` rewrites current forms and checks each one. To raise a package to this release, run `mk fix --canonical --mk 0.16`. Keep a regression case when a real input exposes a defect.
4. Format the edited Mk source with `mk fmt`. On 0.16 it also writes the short forms, so `mk fmt --check` fails until those are committed. Run the relevant `mk test` blocks, build the actual bin, then exercise it with representative input and an expected failure. Check output and exit status. Use the requested profile and target when validating a deliverable.

## References

- [Language and data](references/language.md) covers bindings, the 0.16 forms, data types, functions, generics, branching, optionals, errors and tests.
- [Ownership, allocation and I/O](references/ownership-io.md) covers moves, result and storage flows, fallible cleanup, files and structured tasks.
- [Packages and native builds](references/projects.md) covers obtaining a compiler, modules, kits, dependency resolution, profiles, library discovery and running a full application.
- [Diagnostics and regression testing](references/debugging.md) covers diagnostic roots, fixing borrow errors, reducing a failing package and finding the corresponding upstream tests.
