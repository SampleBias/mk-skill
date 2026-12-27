# Packages and native builds

## Select the compiler

Run `mk version` first. Record the Mk release, build ID, host and selected LLVM directory when investigating behavior across machines. The signed release bundle includes Mk, its tested clang and lld, the first-party kits and documentation. A source build requires Go 1.27 or newer and LLVM 21 or newer. Check `go.mod` and the README for the revision being built. [Upstream installation](https://github.com/zerodayokay/Mk-Lang/blob/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd/README.md#install)

From a checkout of `zerodayokay/Mk-Lang` on a Unix-like host:

```sh
go build -o mk ./cmd/mk
./mk version
```

On Windows build `mk.exe`. Use the resulting executable by absolute path or put its directory on `PATH`. `--llvm DIR` on a compiling command, or `MK_LLVM`, points at the directory containing clang and the target's linker. A source-built Mk embeds its matching standard library. Set `MK_STD` only when deliberately testing another std tree. If cache writes fail in a restricted environment, point `MK_CACHE` at a writable directory.

## Grow a package

`mk new ledger` creates `ledger/pkg.mk` and `ledger/src/main.mk`, with `mk` set to the running compiler's minor version (`"0.16"` for this release). `mk new --lib NAME` writes a library with no bin. Choose one identifier for the package name, for example `daily_ledger`. A hyphen in a new package name is a usage error. For an existing application, preserve the declared minimum or upgrade it with `mk fix --canonical --mk 0.16`. The [linepick manifest](../assets/linepick/pkg.mk) is a complete single-bin example.

- The `root` of each `pkg.Bin` names a module directory. An executable needs an `export Main` there. Hosted `Main(sys: &System)` can return `void`, `int`, `E!void` or `E!int`. Keep argument validation and user-facing messages here. `sys.args[0]` is the executable and user arguments begin at index 1.
- Each directory of source files is one module. Files in the same directory can call private declarations across files. Imports apply to the individual file. For `src/search/search.mk`, write `import src.search` and call `search.Find(...)`. Two modules with the same final segment can be disambiguated with `import alias = path`.
- Import the module and qualify its exports. A directory segment named `internal` restricts use to the package. Keep dependencies acyclic. Multiple executables can have distinct bin roots and share a domain module. A library for other Mk code can export functions without a `Main`. Native static/dynamic library outputs use the manifest's bin `kind` and C ABI exports.
- Inside the `deps` array, `pkg.Dep(name: "ledgerlib", path: "../ledgerlib")` selects a local package. Import its root as `ledgerlib` or its submodule by a qualified path. For a tagged remote use the `source` and `version` fields. The selected versions follow the reachable minimum requirements. Commit the generated `pkg.sum` for fetched dependencies. It records integrity hashes. `mk tree` and `mk why NAME` explain selection. A directory shared by several projects is a collection: `pkg.Dep(name: "units", collection: "team")`, selected with `--collection team=../libs` or `MK_COLLECTIONS`.
- A first-party kit is an offline package matched to the compiler. The release bundle lists them with `mk kits`. A source-built `mk` finds none until `MK_KITS` points at the checkout's `kits/` directory. `mk install --kit sqlite` writes `pkg.Dep(name: "sqlite", kit: "sqlite")`, which adds no `pkg.sum` line. The kits are `archive`, `config`, `ecmaregex`, `font`, `geometry`, `httpkit`, `image`, `intl`, `mssql`, `pg`, `redis`, `sandbox`, `sql`, `sqlite`, `sqlitenative` and `telemetry`. There is no `web` kit.
- In a workspace, list member directories in the root manifest's `members`. From the workspace root, `mk check ./...`, `mk test ./...` and `mk build ./...` address all members. Use `--locked` for existing sums and `--offline` when dependencies are already cached or vendored.

For native APIs, `mk sdk views` lists the declarations bundled for each target. On x86-64 and AArch64 Linux, a reachable versioned function from `import c.posix` links glibc automatically. On `x86_64-windows`, use `pkg.Link(kind: "lazy", ...)` for an optional DLL and `dl.Present(io, f)` before calling an optional symbol. For a library that ships its own headers, put its package-relative include directories in `pkg.CImport.include_dirs` so the binding, shim and C sources find the same headers. See the upstream [system views and C imports](https://github.com/zerodayokay/Mk-Lang/blob/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd/doc/reference.md#system-views).

## Verify an application through its entry point

From the [linepick package](../assets/linepick/pkg.mk), a POSIX shell session can exercise the complete program:

```sh
mk fmt --check
mk check
mk test
printf 'pear\napple\npear tart\n' > sample.txt
mk run -- pear sample.txt
mk build --release -o linepick-release
./linepick-release pear sample.txt
```

Both executions should print `1: pear` and `3: pear tart` on separate lines and return 0. A search for `plum` should produce empty stdout and status 1. Running without arguments prints usage on stderr and returns 2. To run these checks without writing into the package, use the [example checker](../scripts/check-example.py), which copies the package to a temporary directory.

`mk check` stops before native code generation. `mk test` executes named test blocks in their own processes. `mk run -- ARGS` builds and invokes the bin and returns its exit status. Use `mk build --bin NAME` for a particular bin, and `-o PATH` to control the output. When investigating optimized behavior use `--release` and, for optimized code with runtime contracts enabled, `--profile checked`. A successful cross-target check establishes front-end acceptance for that target. A native artifact and a run on the target establish different facts.

## Find implementations with the right dependencies

Start from the installed compiler. `mk query modules` lists the modules, `mk query sig Name` shows flows and errors, and `mk doc std.MOD` prints a module's public surface. Use `mk query sig --member NAME --json` for signatures and doc comments across a workspace member, including generated items. Queries accept `--root DIR`. For larger tasks the following paths in the checked-out repository give complete call sites and their tests.

| Application need | Starting point |
| --- | --- |
| CLI flags and usage | `std.cli`. `gen cli.Args(T)` writes `T.Parse` and `T.Usage`. `gen cli.Options` adds aliases, defaults and subcommands. See `Dogfoods/mgrep`. Pass `sys.args[1..]` to a generated parser. |
| Parsing and serialization | `std.text`, `std.csv` and `std.json`. `gen json.Codec(T)` writes `T.ParseJson` and `T.FormatJson`. `json.ParseDom` builds a tree. The “Parse JSON into a struct” recipe in `doc/cookbook.md` is the walkthrough. |
| Network and services | `std.http` is the stable client, server and router. `Dogfoods/fetch` and `Dogfoods/relay` exercise HTTP/2 and HTTP/3. `Dogfoods/chat` shows WebSocket, task and channel lifetimes. `kits/httpkit` covers negotiation, cookies, ranges and multipart forms. `std.quic`, `std.tls` and `std.x509` are Experimental. HTTPS imports `std.tls` itself. |
| Databases | `kits/sqlite` embeds SQLite. Add `kits/sqlitenative` when other processes must see the locks. `kits/pg`, `kits/mssql` and `kits/redis` are the network clients. `kits/sql` generates typed row decoders and checks migrations. `Dogfoods/notes` is an application on that SQLite API. |
| Windows, GPU and image files | `shader compute`, `shader vertex` and `shader fragment` share Mk types with CPU code. `std.gpu` and `std.window` are Experimental. `Dogfoods/genesis`, `Dogfoods/scene` and `Dogfoods/sketch` are the worked programs. `mk build --emit-gpu DIR` writes the shader artifacts. Provisional `std.image` is PNG. `kits/image` decodes JPEG, GIF and WebP. `kits/font` and `kits/geometry` cover text and placement. |
| Storage and crash recovery | `std.fs`, provisional `std.sim`, and `Dogfoods/kvd` for file operations, fault injection and replay. |
| Larger parsers and interpreters | `Dogfoods/lox` has a parser, arena-backed syntax tree and bytecode VM with executable cases. `std.regex` is linear time. `kits/ecmaregex` is the ECMA-262 engine. |

Use the nearest example's manifest, import lines and tests together when adapting it. Upstream's [package guide](https://github.com/zerodayokay/Mk-Lang/blob/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd/doc/packages.md), [kits](https://github.com/zerodayokay/Mk-Lang/blob/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd/doc/kits.md), [standard-library index](https://github.com/zerodayokay/Mk-Lang/blob/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd/doc/std/README.md) and [complete applications](https://github.com/zerodayokay/Mk-Lang/tree/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd/Dogfoods) cover the surrounding APIs and platform requirements. The stability table in that index is the list of Provisional and Experimental modules.
