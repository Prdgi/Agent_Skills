# Stage 3: Implement

## Branch and baseline (before your first change)
- On BASE: create a branch from BASE_SHA, following the repo's branch
  naming if it has one. With several issues, use the first issue's
  number in the name. An existing branch already passed the branch check
  at Stage 0.
- Baseline, in its own worktree so it never disturbs my working tree or
  the implementation branch:
  `git worktree add --detach <path outside the repo> BASE_SHA`, with its
  own build directory. Run every check that Stage 5 compares: the build,
  the full test suite, the formatter check, the linters, static analysis,
  and coverage if the definition of done requires it. Record each
  check's status, failing tests and warning counts per tool in the
  ledger. These are pre-existing: never fix them, weaken them, or count
  them against this change. Keep the worktree for Stage 4 test evidence.
  If a local baseline would take very long, tell me the estimate and ask
  whether to use CI results for BASE_SHA instead.

## Test-first, one behaviour at a time
Use /tdd if installed; this skill wins where they differ.
1. Red: write a test of the observable behaviour through the public
   interface. A test of an internal detail is allowed only when the
   detail can't be reached that way; say why in the plan or the test. If
   it doesn't compile only because the symbol doesn't exist yet, add the
   minimal declaration or stub so it compiles and fails on an assertion.
   Record the failure output in the ledger; Stage 4 uses it as evidence.
2. Green: write the minimum code to pass.
3. Refactor: tidy the code you just wrote, with tests passing. Cleanup of
   code outside the plan goes to candidate new issues, not this diff.
4. Commit locally, with a message referencing the issue(s) it serves
   and following the repo's commit conventions. If I confirmed sign-off
   at setup, commit with `git commit -s`; otherwise never add a
   `Signed-off-by` line. Never push.
If the behaviour already exists and the test passes straight away, don't
fake a red step. Record it.

Refactor issues: characterisation tests first (they pass immediately;
record that), then restructure in small commits that keep everything
green.

Docs-only path: skip TDD, make the change, run the docs build if there
is one, and fix warnings your change causes.

After the last behaviour, run each fired trigger's extra checks on the
affected tests.

## Plan changes
- Trivial amendment: adds no behaviour, public symbol or acceptance
  criterion, and stays within files the plan already touches (an
  include, a test-helper tweak, a local rename). Make it, and log it
  under "Plan amendments" in the ledger with a one-line reason.
- Anything else: STOP, propose the change, wait for my approval.
- Moving a criterion to another issue: give a one-line reason, links to
  both issues, and its kind ("waiting on dependency" or "deferred
  defect").
- An unexpected discovery (a wrong existing test, an abstraction that
  must change, a dependency upgrade): if this scope needs it, it's a
  plan change; if not, it's a candidate new issue.

## Exit checklist (print with evidence, copy into the ledger)
- [ ] Branch: <name>, created from BASE_SHA (or existing, confirmed at
      Stage 0)
- [ ] Baseline worktree at <path>; each check with its status, failing
      tests and warning counts
- [ ] Per behaviour: red output (or "already existed"), commit <sha>
- [ ] Internal-detail tests: each with its reason, or none
- [ ] Plan amendments logged; plan changes approved by me (quoted), or
      none
- [ ] Extra checks for each fired trigger on affected tests: <status
      each>, or N/A (LOW)
- [ ] Full build and test suite pass (baseline failures excepted):
      <summary>
- [ ] Working tree clean, everything committed: <`git status` output>
