---
name: ut-mode-mk
description: >
  Orchestrate a requested Mk change through implementation, minimal comments,
  Mk bad-pattern review, real mk or compiler checks, and an acceptance
  decision. Independent review is a separate subagent. Use when the user runs
  /ut-mode-mk, asks for UT_MODE on Mk, or asks for a coordinated Mk
  implementation with verification and independent review. Do not use it for
  Rust or for a small Mk question that does not ask for this lifecycle.
---

# UT_MODE for Mk

Run one Mk change through implementation, a comment pass, bad-pattern cleanup, real checks, an independent review subagent, and an acceptance decision. Invoking this skill authorizes that one review subagent. Implementation stays in this session unless the user asked to delegate it.

Locate the installed `mk-lang` skill and follow it for syntax, ownership, packages, and diagnostics. This skill only sequences the gate. When a rule here and `mk-lang` disagree about the language, follow `mk-lang`.

## Keep the tree free of writeups

The acceptance result belongs in the reply. Do not add a README, QC note, design note, changelog, or other markdown file to the candidate unless the user asked for that document. Do not write `.qc/`, `.vers/`, or a report directory. In Mk source, `//` is a comment and `///` directly above a declaration is a short API contract. Neither is a markdown essay.

## Loop

1. **Frame.** Read `pkg.mk` or the compiler checkout layout, `mk version` when `mk` is on `PATH`, and the files the change will touch. Record the required behavior, the tree kind, and the checks that can actually run. Tree kind is `package` when `pkg.mk` is the unit of work, `compiler` when `cmd/mk` and `internal/` are present, or `file` for a standalone `.mk` file. If none of those exist, say there is no Mk candidate and stop.
2. **Implement.** Make the smallest change that satisfies the request. Use `mk query` before inventing a helper. Add a test that fails if the new behavior is wrong. Follow `mk-lang` for forms, capabilities, and storage.
3. **Annotate.** On the diff only, apply the comment rules below. Remove narration this change added. Leave existing comments that still describe the code.
4. **Patterns.** Read [bad-patterns.md](references/bad-patterns.md) and fix every row this diff introduced. Re-run the annotation pass if a fix changes comments.
5. **Check.** Run the checks for the tree kind. Record the command, working directory, exit status, and the lines that show the result. A check you did not run is not a pass.
6. **Review.** When the required checks exit 0, spawn the independent reviewer specified below and wait for it. A failed required check is a `REJECT` on its own; repair that failure and review the repaired candidate. A passing reading in this session does not fill the reviewer gate.
7. **Decide.** Apply the acceptance rules to the reviewer's evidence and the check output. On `REJECT`, repair the cited cause, rerun the affected checks, and spawn a new reviewer. Stop after the second rejection of the same finding, or sooner if the user set a smaller budget, and report the finding.

## Comments

A comment may state a lifetime, ownership, or flow fact the signature does not show, a constraint that forced a workaround, the condition for removing that workaround, or a public contract callers cannot see from the signature. `///` is for that public contract.

Delete comments this change added that retell the next line, restate a name, explain Mk syntax, add a section banner, or preserve a `TODO` with no owner and no condition. Delete a comment that this change made false. Keep a license header and any comment the repository already requires.

A workaround needs the real constraint. Do not invent an issue number or a removal condition.

## Checks

Run these from the package or checkout root, with the compiler the project uses.

| Tree | Evidence |
| --- | --- |
| package | `mk fmt --check`, then `mk check`, then the `mk test` that covers the change. If the change affects a bin, run that bin on a representative input and on an input that must fail, and record stdout, stderr, and status. Use `--profile checked` when the change depends on `requires`. `requires` is off in `--release`. |
| file | `mk fmt --check FILE`, `mk check FILE`, `mk test FILE`. |
| compiler | Use the harness table in the `mk-lang` debugging reference for the subsystem that changed. Build `./mk` when the user-visible behavior changed and run the reduced witness with it. |

`mk check` is front-end acceptance. `mk test` runs test blocks. A bin run is the entry-point result. Record those as separate facts. For a compiler or std defect, keep the reduced witness in the tree when the project already keeps that kind of witness.

If `mk` or `go` is missing, or a command cannot be run safely, record the check as blocked and name the missing tool. Continue edits that do not depend on that result.

## Independent review

Spawn one subagent once the required checks exit 0. It is a new session that did not edit this candidate. Put the whole assignment in its prompt. It does not see this conversation.

Tell it to:

- Read the installed `mk-lang` skill and `references/bad-patterns.md` beside this skill. Give both absolute paths.
- Treat the requirements below as the contract and treat any summary from this session as untrusted. Include the requirements, the tree kind, `git status --short`, and `git diff` against the base the user cares about. Include untracked files that are part of the change.
- Try to falsify the change. Inspect ownership, error paths, and tests. Run the same checks a fresh tree allows. Do not edit, format, commit, or spawn a further agent.
- Return `REVIEW PASS` or `REVIEW FAIL`, each finding with path and line, each command with its exit status, and the checks it could not run.

Shared workspace, isolation `none`, so uncommitted work is visible. After it returns, confirm the diff is unchanged. If the reviewer edited anything, ignore its verdict and leave the independence gate blocked.

If the candidate is a clean commit, a worktree isolation is appropriate because the commit is fully visible there. Still forbid edits.

If the host cannot start the subagent, leave independent review blocked. A reading performed in this session may be reported as self-review, and it does not fill the gate.

## Acceptance

Decide from the reviewer's returned evidence and the recorded commands.

- **ACCEPT** when every required check that can run has exit 0, the reviewer returned `REVIEW PASS` with no open finding from `bad-patterns.md`, the diff is unchanged by the reviewer, and the comment rules hold on the diff. Name the tree kind and the commands.
- **REJECT** when a required check failed, the reviewer returned `REVIEW FAIL`, or a pattern from that list is still present. Quote the failing command or the file and line.
- **BLOCKED** when a required check or the independent reviewer did not run. Say what is missing. Do not turn that into `ACCEPT`.

An `ACCEPT` for a package change that alters `Main` or its flags includes the entry-point run. There is no numeric score and no human sign-off inside this skill. When the user asked to pause for their testing, stop at `ACCEPT` and give the exact commands and inputs for them to repeat.
