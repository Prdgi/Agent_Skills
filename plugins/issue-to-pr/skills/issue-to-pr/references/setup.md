# Setup (before Stage 0)

Read-only: change nothing in the repo yet. Creating the ledger is
allowed.

## Repo context
Work these out from the repo. Don't assume any of them.
- Own repo or contribution: if the repo is a fork (`gh repo view --json
  isFork,parent`) or has an `upstream` remote, this run contributes to
  the upstream project. Then UPSTREAM is that remote (add it as
  `upstream` only with my approval), issues and PRs live in the upstream
  repo, and the branch is pushed to my fork (`origin`). Otherwise
  UPSTREAM is `origin`. Pass `--repo <owner>/<repo>` to `gh` whenever it
  must act on the upstream repo.
- BASE: the upstream default branch. Try
  `git symbolic-ref --short refs/remotes/UPSTREAM/HEAD` (drop the remote
  name), then `gh repo view <upstream> --json defaultBranchRef`. If both
  fail, ask me.
- BASE_SHA: `git fetch UPSTREAM`, then `git rev-parse UPSTREAM/BASE`. It
  is fixed for the whole run: every diff, baseline and definition-of-done
  copy uses it. If UPSTREAM/BASE moves during the run, tell me at
  Stage 5; never rebase or merge without my approval.
- Contribution rules, from CONTRIBUTING, the PR template, CI workflows
  and the project's docs:
  - sign-off (DCO, a `Signed-off-by` line) or a CLA
  - commit message conventions
  - a policy on AI-assisted contributions, including any disclosure it
    asks for
  - anything else contributors must do (e.g. `make amalgamate`, a
    changelog entry)
  If sign-off is required, ask me once whether to sign off commits in
  this run as me, and record my answer. A `Signed-off-by` line is my
  personal certification, so never add one without my confirmation. If
  a CLA is required, tell me; signing it is mine to do.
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
/tdd and /cpp-coding-standards are optional: where one is missing, use
this skill's fallback and say so. If I ask you to grill me on something
outside the plan interview, use /grilling if it's installed. Where an
optional skill disagrees with this skill, this skill wins; see SKILL.md,
"How to run this skill", step 5.
Never quietly work around anything else that's missing or unclear; ask
me.

## Workflow data
Decide RUNDATA before creating the ledger.

The decision is kept in two small files that hold nothing else:
- `~/.config/issue-to-pr/config.json`: `{"data_dir": "<folder>"}` once I
  opt in, or `{"data_dir": null, "never_ask": true}` if I said "Not any
  repo"
- `$(git rev-parse --git-dir)/issue-to-pr/config.json`:
  `{"never_ask": true}` if I said "Not this repo"

Then:
1. If I opted in: RUNDATA is `<data_dir>/<owner>/<repo>/`, keyed by the
   UPSTREAM repository so every clone of it shares one folder. Create it
   if needed. If it can't be reached (e.g. an unmounted drive), use
   `$(git rev-parse --git-dir)/issue-to-pr/` for this run, say so, and
   at the end of the run offer to copy this run's files across.
2. If either file says never ask: RUNDATA is
   `$(git rev-parse --git-dir)/issue-to-pr/`. Don't mention the data
   folder.
3. Otherwise, ask me once, with the multiple-choice question tool:
   "Store workflow data (ledgers, PR-body defaults, review stats) in a
   folder outside your repos, shared by every clone of this repository?
   Ledgers include issue text and my quoted answers; a synced folder
   would copy them off this machine." Options:
   - "Yes, use ~/.issue-to-pr/" (I may give another folder instead).
     Write the global config, tell me how to stop Claude Code asking
     permission for the folder (`/add-dir <folder>`, or
     `additionalDirectories` in settings), and if this repo has files in
     `.git/issue-to-pr/`, offer to move them across (move only with my
     approval).
   - "Not now": use `.git/issue-to-pr/` for this run; ask again next
     run. Write nothing.
   - "Not this repo": write the repo config; use `.git/issue-to-pr/`.
   - "Not any repo": write the global config; use `.git/issue-to-pr/`.
   After "Not this repo" or "Not any repo", tell me: "I won't ask about
   this again for <this repo / any repo>. If you want it later, ask me
   for it while this skill is running."
4. Those two answers are binding until I ask for the data folder myself
   during a run. Never raise it again on your own, in any form.

## Ledger
Create the ledger in RUNDATA (see SKILL.md) and record ISSUES, BASE,
BASE_SHA and RUNDATA.

## Outcomes of earlier runs
If `RUNDATA/review-stats.md` exists, find its entries with a PR URL and
no outcome entry yet, or whose PR was still open when last checked. For
each, look up with read-only `gh` calls:
- the PR's state (open, merged, closed without merging)
- reviews requesting changes, and what they asked for
- the conclusion of CI checks on its last commit
- later issues or PRs that reference it as broken or revert it
Append one outcome entry per PR, naming which review goal's area each
problem falls in (e.g. Correctness, Test quality, a trigger focus) or
"none". Don't change anything else, and don't act on the results yet;
summarise them in one or two lines in the setup summary.

## Exit checklist (print with evidence, copy into the ledger)
- [ ] Setup summary printed
- [ ] Own repo or contribution: <which>; UPSTREAM, push remote
- [ ] BASE and BASE_SHA: <values>
- [ ] Contribution rules found: sign-off <required/not; my answer
      quoted>, CLA, commit conventions, AI policy, other steps; or none
- [ ] Working tree clean: <`git status` output>
- [ ] Required tools present; optional skills found or fallback noted
- [ ] Workflow data: RUNDATA <path>; opted in, declined (this repo / any
      repo, not asked), or asked with my answer quoted
- [ ] Outcomes of earlier runs: <n> PRs checked, summary; or none
- [ ] Ledger created at <path>
