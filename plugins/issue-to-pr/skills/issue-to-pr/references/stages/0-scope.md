# Stage 0: Scope check

Make no git changes in this stage.

## Read and rate
Read every issue in ISSUES, including its comments, its parent issue and
any sibling sub-issues. Skim the code they touch, but don't plan yet.
Rate risk as `references/risk.md` says. If issues in ISSUES conflict or
duplicate each other, say so before going on.

## Existing work
For every issue in ISSUES, look for someone already working on it, in
the upstream repo:
- open PRs that mention it: `gh pr list --repo <upstream> --state open
  --search "<n>"`
- PRs and branches cross-referenced on the issue:
  `gh api repos/<upstream>/issues/<n>/timeline`
- assignees, and recent comments claiming the work
If you find any, stop and show me what you found, with links. Recommend
the tidiest way to help, usually reviewing or commenting on the existing
PR rather than opening a second one, and wait. If I tell you to proceed
anyway, record my reason in the ledger (for example "deliberate
comparison with #<pr>"); the PR body states it.

## Is it one scope?
The issues, taken together, are in scope when they deliver ONE of:
- one observable behaviour (a feature or a bug fix). Several tests for
  one behaviour are fine; several independent behaviours are not.
- one coherent restructuring with no behaviour change (a refactor)
- one coherent docs change (the docs-only path; Stage 3 skips TDD)

Signs of more than one: parts could be merged on their own, acceptance
criteria don't depend on each other, it changes public interfaces for
unrelated reasons.

If they're in scope: say which kind in one line and go to the branch
check.

If they hold more than one behaviour: STOP. Create no branch.
1. List the behaviours you found, which issue each comes from, and why
   they're independent.
2. Ask me: create sub-issues, or proceed as a single scope? Recommend
   one, with a one-line reason. Wait for my answer.

If I choose to proceed as a single scope: record an "Approved scope"
statement listing each behaviour and the issue it comes from, in the
ledger and the next status block. Stage 2 reviewers get it and treat
those behaviours as one scope. Then go to the branch check.

If I choose sub-issues:
1. Search open issues (`gh issue list --search`) for ones that already
   cover a behaviour. Reuse an existing issue rather than drafting a
   duplicate.
2. Draft sub-issues as vertical slices, each a single behaviour, testable
   alone, leaving the build green. For each: title, behaviour, acceptance
   criteria, dependencies, suggested order, parent issue, labels and
   milestone (taken from the parent), and a link to the definition of
   done.
3. Recommend how to keep the tracker tidy, for example: link them as
   native GitHub sub-issues of the original (or a task list in the
   original if the repo doesn't use sub-issues); keep the original open
   as the parent and propose an edit to its body that points to them;
   close the original only once all its sub-issues are done.
4. Create, edit or link nothing until I approve each part.
5. Once they exist, tell me which to run next with /issue-to-pr. If
   several of them belong in one PR, say so and give the command with
   all their numbers. The run ends here; print the exit checklist with
   the remaining items marked N/A.

## Branch check (read-only)
If you're on a branch other than BASE, it must reference an issue in
ISSUES and contain BASE_SHA (`git merge-base --is-ancestor BASE_SHA
HEAD`). Every commit ahead of BASE_SHA must belong to these issues: don't
judge that yourself; show me `git log BASE_SHA..HEAD` and ask me to
confirm. If anything fails, ask me. Branch creation and the baseline
happen at the start of Stage 3, after the plan is approved.

## Review budget
Hold the budget check-in from `references/reviewers.md`.

## Exit checklist (print with evidence, copy into the ledger)
- [ ] Issues read, with comments, parents and siblings: <numbers>
- [ ] Existing work: none found (searches run), or what I decided
      (quoted) and my reason
- [ ] Scope: <kind>, or the Approved scope statement, or the split
      outcome (run ends)
- [ ] Risk: <triggers, each with file and reason, or LOW>; worst
      plausible failure: <note>
- [ ] Branch check: N/A (on BASE), or my confirmation quoted
- [ ] Budget: LOW one-line plan printed, or HIGH option approved (my
      reply quoted) with runs and Opus runs
- [ ] No git changes: HEAD is still <sha>
