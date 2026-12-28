# Mk skills

![Agent MK Skill](assets/agent-mk-skill.jpg)

Two skills for a coding agent working in [Mk](https://github.com/zerodayokay/Mk-Lang).

| Skill | When to run it |
| --- | --- |
| [`mk-lang`](SKILL.md) | Write, build, test, and debug Mk. `/mk-lang`, or ask for Mk code. |
| [`ut-mode-mk`](ut-mode-mk/SKILL.md) | Take one Mk change through implementation, checks, and an independent review. `/ut-mode-mk`. |

This copy covers Mk 0.16.0, upstream commit [b8fe652](https://github.com/zerodayokay/Mk-Lang/tree/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd) (tag `v0.16.0`). The worked example needs that compiler. An older `mk` rejects the current spelling.

## Install

Clone it where Grok loads user skills:

```sh
git clone https://github.com/SampleBias/mk-skill.git ~/.grok/skills/mk-lang
```

Grok reads each directory that contains a `SKILL.md`, including nested ones. Both skills load from this clone.

To keep the checkout somewhere else, add its path to `skills.paths` in `~/.grok/config.toml`.

## mk-lang

`SKILL.md` is the language procedure: forms, ownership, packages, diagnostics, and reducing a compiler or library failure. The references next to it hold the detail.

`assets/linepick` is a small search CLI. From this directory:

```sh
python3 scripts/check-example.py --mk /path/to/mk
```

The script copies the package to a temporary directory, then formats, checks, tests, and runs it. Both the dev build and the release build must pass.

## ut-mode-mk

`ut-mode-mk/` is the development gate for a package, a standalone `.mk` file, or the Mk compiler checkout. It follows `mk-lang` for the language. The gate is the sequence:

1. Implement the smallest change, with a test that fails if the new behavior regresses.
2. Keep comments to lifetime, ownership, flow, and public contracts. The result stays in the reply.
3. Fix any pattern this change introduced from [bad-patterns.md](ut-mode-mk/references/bad-patterns.md).
4. Run the checks for that tree. A package runs `mk fmt --check`, `mk check`, and `mk test`, plus a bin run when `Main` changes. The compiler checkout uses the harness in the `mk-lang` debugging reference.
5. Spawn one review subagent that did not write the change. The decision waits on that review.

The decision is `ACCEPT`, `REJECT`, or `BLOCKED`, with the commands that ran. A missing compiler, or a host that cannot start the reviewer, stays `BLOCKED`.

## What is here

| Path | What it is |
| --- | --- |
| `SKILL.md` | The `mk-lang` procedure |
| `references/language.md` | Types, the 0.16 forms, errors, and tests |
| `references/ownership-io.md` | Moves, arenas, files, and tasks |
| `references/projects.md` | Packages, kits, and builds |
| `references/debugging.md` | Diagnostics and reducing a compiler bug |
| `assets/linepick/` | The example package |
| `scripts/check-example.py` | Runs that package against a chosen `mk` |
| `ut-mode-mk/SKILL.md` | The Mk development gate |
| `ut-mode-mk/references/bad-patterns.md` | Patterns that fail that gate |

## License

MIT. See [LICENSE](LICENSE).
