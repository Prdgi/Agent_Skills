# Stage 4: Code review

## Risk
Re-rate risk from the diff and handle any difference from the approved
triggers as `references/risk.md` ("Risk changes at code review") says,
before spawning reviewers. Then classify
`git diff --stat BASE_SHA...HEAD`.

## Test evidence
For each new test, attach its red-step output from the ledger. For any
test that never went red and isn't recorded as pre-existing behaviour,
check that it fails without the change, in the baseline worktree (at
BASE_SHA):
1. Copy in the test files from HEAD:
   `git -C <worktree> checkout HEAD -- <test files>`. If the tests need
   build-file changes to be registered (e.g. a CMake test list), copy
   only those lines in as well, and nothing from the source change.
2. Build the test target and run the test.
3. Record the result: a failing assertion, or failure to compile because
   the code it tests doesn't exist yet, both count as "fails without the
   change". A pass means the test can't detect the change.
4. Restore the worktree to BASE_SHA
   (`git -C <worktree> checkout BASE_SHA -- .` and
   `git -C <worktree> clean -fd`).

## Review
Spawn the approved Stage 4 reviewers in parallel
(`references/reviewers.md`). Each gets the setup summary, the text of
every issue, the approved plan with its acceptance-criteria table and
amendment log, `git diff BASE_SHA...HEAD`, the test evidence, and the
extra-check results so far. Run the backstop check around every reviewer
run.

## After the reviews
1. Mark each finding accepted or rejected, with a one-line reason. A
   rejected blocker, or any blocker marked "wrong approach": stop and ask
   me. A finding of any severity that changes what an acceptance
   criterion means, or shows the evidence covers less than its wording
   (for example, a limit that differs from what "as for built-in types"
   implies): stop and ask me now, with the evidence and your
   recommendation. Record my answer in the decisions log. Don't accept
   it "for PR wording" or carry it to the gate.
2. Fix accepted blockers and should-fixes, but only where the fix stays
   within the approved plan (a trivial amendment at most). A fix that
   adds behaviour, changes a public interface or acceptance criteria, or
   widens the scope is a plan change: stop and ask, whatever the
   finding's severity. A fix that belongs outside this scope becomes a
   candidate new issue. Commit, and re-run the build, the tests and the
   fired triggers' extra checks. Re-rate risk from the full diff and
   handle any difference before re-review.
3. Re-review: re-run each reviewer that raised a blocker you fixed, at
   most 2 rounds. Resume the same reviewer (continue the agent with its
   context) and give it its finding, the fix diff
   (`git diff <commit before the fix>..HEAD`) and any rejected findings
   with reasons; it may contest a rejection only with new evidence. If
   the environment can't resume it, spawn a fresh reviewer on the same
   model with the rules, its goal and focus sections, its finding and
   the fix diff. Say which you did. Each re-review counts as a run.
4. If a fix changed files outside what its finding concerned, ask me
   whether to re-run the reviewers that cover those files.
5. If blockers remain after 2 rounds, stop and ask me.

## Exit checklist (print with evidence, copy into the ledger)
- [ ] Risk re-rated at the start and after each fix round: <result>;
      trigger changes with my decisions (quoted), or none
- [ ] Test evidence for every new test: red output, or the worktree
      result; any test that can't fail flagged
- [ ] Reviewer runs: <agent, model, goals> each; runs <used>/<budget>,
      Opus <used>/<budget>; resumed or fresh noted
- [ ] Backstop: HEAD and `git status --porcelain --ignored` unchanged
      across every run
- [ ] Every finding has a disposition and reason; rejected and "wrong
      approach" blockers decided by me (quoted), or none
- [ ] Fixes within the plan: commits <shas>; plan changes approved by me
      (quoted), or none
- [ ] Build, tests and extra checks re-run after fixes: <status each>
- [ ] Findings that reinterpret a criterion: each decided by me
      (quoted), or none
- [ ] Open blockers: none
