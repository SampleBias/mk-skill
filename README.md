# Mk language skill

![Agent MK Skill](assets/agent-mk-skill.jpg)

Instructions for a coding agent that writes, builds, tests, and debugs programs in [Mk](https://github.com/zerodayokay/Mk-Lang).

This copy covers Mk 0.16.0, upstream commit [b8fe652](https://github.com/zerodayokay/Mk-Lang/tree/b8fe652fa9153a7ceb4bcf3c7c3aa1e8c32137cd) (tag `v0.16.0`). The worked example needs that compiler. An older `mk` rejects the current spelling.

## Install

Clone it where Grok loads user skills:

```sh
git clone https://github.com/SampleBias/mk-skill.git ~/.grok/skills/mk-lang
```

Grok reads `SKILL.md` from that directory and from nested skill directories. Run `/mk-lang`, or ask for Mk code and the language skill is selected from its description. Run `/ut-mode-mk` for one Mk change that must be implemented, checked, and independently reviewed.

To keep the checkout somewhere else, add its path to `skills.paths` in `~/.grok/config.toml`.

## Check the example

`assets/linepick` is a small search CLI. From this directory:

```sh
python3 scripts/check-example.py --mk /path/to/mk
```

The script copies the package to a temporary directory, then formats, checks, tests, and runs it. Both the dev build and the release build must pass.

## What is here

| Path | What it is |
| --- | --- |
| `SKILL.md` | The procedure the agent follows |
| `references/language.md` | Types, the 0.16 forms, errors, and tests |
| `references/ownership-io.md` | Moves, arenas, files, and tasks |
| `references/projects.md` | Packages, kits, and builds |
| `references/debugging.md` | Diagnostics and reducing a compiler bug |
| `assets/linepick/` | The example package |
| `scripts/check-example.py` | Runs that package against a chosen `mk` |
| `ut-mode-mk/SKILL.md` | Second skill: the Mk development gate |
| `ut-mode-mk/references/bad-patterns.md` | Patterns that fail that gate |

## License

MIT. See [LICENSE](LICENSE).
