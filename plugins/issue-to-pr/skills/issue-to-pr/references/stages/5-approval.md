# Stage 5: Final checks and approval

## Final checks
Compare with the baseline in the ledger:
- full build and full test suite: no new failures
- formatter check, linters and static analysis: no new warnings
- coverage, if the definition of done requires it
- each fired trigger's extra checks on the full suite
- every check reported with its status (see Check statuses in SKILL.md)
- `git status` clean; `git diff --stat BASE_SHA...HEAD` shows only files
  that belong to this change
- whether UPSTREAM/BASE has moved past BASE_SHA (report it; don't rebase)

## Definition of done
Check each item and record the evidence for each one you verified (e.g.
"clang-tidy: 0 new warnings vs baseline"). Mark anything that runs only
in CI as "pending CI", never as passed. Where you used a workaround,
describe it and leave the judgment to me.

## Reconcile every acceptance criterion
Go through the approved acceptance-criteria table against the final
diff and tests, one criterion at a time. Give each exactly one verdict:
- met as written: the evidence establishes everything the criterion's
  wording says, through the interface it names
- met under a narrower interpretation: state the interpretation, and
  what the wording covers that the evidence doesn't (for example: "C++
  wrapper covered; the `extern "C"` entry points are not exercised")
- not met: say what's missing
Quote the evidence for each verdict (test names, file:line). Don't round
a narrower interpretation up to "met as written". Every narrower
interpretation is my decision (invariant I8): recommend one of accept
it, close the gap now (a plan change if it needs new behaviour), or move
the gap to a follow-up issue.

## Explanation
Sized to the change: why it's needed, how it works, the alternatives
rejected (from the plan; say if that changed), what it assumes, how it
behaves when things fail, and what else it affects. Back every claim
about behaviour with a test name or a file:line.

## Before the gate
1. Pending decisions: if any decision of mine under I8 is still open
   (for example a narrower reading of a criterion), ask me for each one
   now, on its own, with evidence and your recommendation. Don't go on
   until every one is answered.
2. Read `references/pr-body.md` and ask me which sections to include, as
   it says. Draft the body only after I answer.
3. Consistency check: compare the drafted PR body with the ledger, line
   by line, for every criterion result, decision, test result and check
   status. Any mismatch is fixed in the body before the gate. Note
   "PR body matches ledger" in the exit checklist.

## Approval gate
Show me, in one message:
- the status block (with reviewer runs used against the budget) and the
  explanation
- fixes made, findings rejected and why, plan gaps, plan amendments
- trigger changes during the run: each added or removed trigger, when,
  the evidence, and my decision
- the reconciled acceptance-criteria table: each criterion with its
  verdict and evidence, narrower interpretations listed first with your
  recommendation
- final checks and definition-of-done status
- candidate new issues from Stages 2 and 4, merged with duplicates
  removed and checked against open issues (`gh issue list --search`),
  each with a recommendation to open, drop, note in the PR, or add to an
  existing issue. Recommend dropping only when a linked open issue
  already covers the candidate (cite it); a related or closed issue is
  not a duplicate. When two candidates merge, keep the higher priority
  and combine the evidence from both.
- the drafted PR title and body, built as `references/pr-body.md` says

Then wait. Approvals are separate:
- "Approve PR": push the branch (to my fork when contributing
  upstream) and open the PR against UPSTREAM/BASE with the body shown,
  as a draft unless I say ready. Never force-push. Before pushing,
  check that every commit follows the contribution rules found at setup
  (sign-off if I confirmed it, commit conventions) and that the
  project's required steps (e.g. regenerated files, changelog entry)
  were done or are listed for me.
- Each candidate issue is approved, or not, on its own.

If I decline the PR, recommend what to do with the branch (keep it for
later, or delete the local branch) and do it only with my approval.
Never delete a remote branch without my explicit approval.

## Ending the run
1. Append one entry to `RUNDATA/review-stats.md` (create it with a
   one-line heading if needed). Never rewrite earlier entries. The entry
   holds: date, ISSUES, the PR URL (or "declined"), risk and triggers,
   the budget option, runs used and Opus runs used, re-review rounds,
   and for each review goal and trigger focus that ran: runs, accepted
   blockers, accepted should-fixes, accepted nits, rejected findings,
   findings I overturned (rejected by you, accepted by me, or the
   reverse), and findings that led to one of my decisions.
2. If this run fell back to `.git/issue-to-pr/` because the data folder
   couldn't be reached, offer to copy this run's files there.
3. Remove the baseline worktree (`git worktree remove <path>`) and ask
   whether to delete the ledger. The review stats are kept either
   way.

## Exit checklist (print with evidence, copy into the ledger)
- [ ] Final checks vs baseline: <each check with status>
- [ ] Definition of done: <each item with evidence or status>
- [ ] Every acceptance criterion reconciled with a verdict and
      evidence; each narrower interpretation decided by me (quoted), or
      none
- [ ] Every I8 decision answered explicitly by me (quoted), none
      bundled into another approval
- [ ] Explanation: every behaviour claim backed by a test or file:line
- [ ] `references/pr-body.md` read; "Closes" or "Refs" decided per issue
      with reason
- [ ] Candidate issues deduplicated against open issues; any "drop"
      cites the open issue that covers it
- [ ] PR body sections chosen by me (quoted); PR body matches ledger
- [ ] Approvals: PR <approved/declined/pending>, each issue <decision>;
      nothing pushed or created without my approval
- [ ] Review stats entry appended to <path>
- [ ] Baseline worktree removed; ledger deletion asked
