# Setup (before Stage 0)

Read-only: change nothing in the repo yet. Creating the ledger is
allowed.

## Repo context
Work these out from the repo. Don't assume any of them.
- BASE: the default branch. Try
  `git symbolic-ref --short refs/remotes/origin/HEAD` (drop "origin/"),
  then `gh repo view --json defaultBranchRef`. If both fail, ask me.
- BASE_SHA: `git fetch origin`, then `git rev-parse origin/BASE`. It is
  fixed for the whole run: every diff, baseline and definition-of-done
  copy uses it. If origin/BASE moves during the run, tell me at Stage 5;
  never rebase or merge without my approval.
- Toolchain: C++ standard, build system and presets, build-directory
  convention, supported compilers and platforms.
- Commands: full build, single-target build, full test suite, one test,
  docs build. Take them from build files, CI workflows, README or
  contributing docs.
- `compile_commands.json`: how it is generated (clang-tidy needs it).
- Quality tools: formatter, linters and static analysis, sanitizer
  presets (ASan, UBSan, TSan, leak checking), fuzz targets, coverage.
  Note which run locally and which run only in CI.
- Public surface: which headers are public (installed headers,
  `include/`, export macros), and whether an ABI checker (libabigail
  `abidiff`, abi-compliance-checker) runs locally.
- C boundary: any `extern "C"` API or C headers.
- Standards sources: CLAUDE.md, AGENTS.md, CONTRIBUTING, style guides,
  tool config, and /cpp-coding-standards if installed.
- Architecture and direction docs: CONTEXT.md, ARCHITECTURE.md, ADRs,
  README, roadmap or milestone issues, whichever exist.
- Doc-comment system (e.g. Doxygen).
- Definition of done: the text between `<!-- dod:start -->` and
  `<!-- dod:end -->`, else the section under a "Definition of done"
  heading. Note its file and whether that heading exists. If the repo
  has none, say so.
- PR template (usually `.github/pull_request_template.md`) and priority
  labels.

Print a short summary (the "setup summary"; reviewers get it). Stop and
ask me if the repo isn't C or C++, has no test setup, or doesn't use
GitHub issues.

## Working tree
Run `git status`. If it isn't clean, list the changed files and stop.
Never stash, reset, check out over, or clean my work.

## Definition of done
The repo holds the only copy. In any issue you draft, link to it, never
copy it:
  `[Definition of done](../blob/BASE/<file>#definition-of-done)`
Drop the `#definition-of-done` anchor if that heading doesn't exist. The
one place it is copied is the PR body, from BASE_SHA.

## Tools
`git`, `gh` and subagents are required; if any is missing, stop.
/tdd, /grill-with-docs, /grilling and /cpp-coding-standards are
optional: where one is missing, use this skill's fallback and say so.
Where an optional skill disagrees with this skill, this skill wins.
Never quietly work around anything else that's missing or unclear; ask
me.

## Ledger
Create the ledger (see SKILL.md) and record ISSUES, BASE and BASE_SHA.

## Exit checklist (print with evidence, copy into the ledger)
- [ ] Setup summary printed
- [ ] BASE and BASE_SHA: <values>
- [ ] Working tree clean: <`git status` output>
- [ ] Required tools present; optional skills found or fallback noted
- [ ] Ledger created at <path>
