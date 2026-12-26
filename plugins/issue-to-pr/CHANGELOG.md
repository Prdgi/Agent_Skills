# Changelog

Versions follow semantic versioning: a minor version changes how the
skill is invoked or what it asks of you; a patch version fixes or
clarifies without changing that.

## 0.9.1
- The high-risk plan interview is run by the skill itself instead of
  `/grilling` or `/grill-with-docs`: one question per decision, options
  in a neutral order with their evidence, no recommended option, and no
  option answering several questions at once. This overrides the
  question tool's own guidance to mark a recommended option.
- After loading any optional skill, the agent re-reads this skill's
  rules for the current step, so a fresher instruction can't override
  them.
- `/grilling` is used when the user asks to be grilled.
- Stage 2's exit checklist quotes each interview question with its
  answer.

## 0.9.0
- PR body: key points, decisions and candidate issues are collapsed
  items, each with its one-line claim (or proposed issue title) in bold
  as the summary. The "Key points" heading is gone.
- "What and why" is now "Why and what". A new "Tests written first"
  section, only when tests were added or changed, sits above
  "Decisions worth a look"; in other projects it follows their
  template's position.
- New order after the decisions: template checklist and definition of
  done (under "PR checklist" when there's no definition of done),
  "Calculated acceptance criteria" (renamed), "Behaviours addressed",
  Benchmark, then Candidate issues.
- Candidate issues list the concern and evidence only.
- Formatting rule for collapsed items: HTML inside `<summary>`,
  Markdown with backticks below it, with the blank lines and
  indentation GitHub needs.
- Section checkboxes regrouped to match; the comparison with an existing
  PR is part of the always-included existing-work note.
- Added `references/pr-body-example.md`.

## 0.8.0
- Optional workflow data folder, `~/.issue-to-pr/<owner>/<repo>/` by
  default, shared by every clone of a repository, for ledgers, PR-body
  defaults and review stats. Asked once, with "Not now", "Not this
  repo" and "Not any repo"; the last two are never asked again unless
  the user asks. Falls back to `.git/issue-to-pr/`.
- Review stats: each run appends per-goal results (runs, accepted and
  rejected findings by severity, overturned findings, findings that led
  to a user decision).
- Setup checks how earlier PRs fared (merge, change requests, CI,
  reverts) and records it against the review goal whose area it falls
  in. Collected only, for a future adaptive budget option.

## 0.7.0
- A third high-risk review option, C (small diff): no plan reviewers
  (the user reviews the plan) and one Sonnet plus one Opus reviewer at
  code review. Recommended for changes of about five files and 100 lines
  or fewer.
- Before drafting the PR body, the user chooses its sections from a
  checkbox list, pre-ticked from the run, and can save the choices as
  per-repository defaults. "Candidate issues" is a standard optional
  section.
- Decisions that are the user's (invariant I8) each need an explicit
  answer when they arise; a broader approval such as "Approve PR" never
  answers one. A finding that reinterprets an acceptance criterion
  stops the run at that stage.
- The PR body is checked against the ledger before the approval gate.
- The public API/ABI trigger no longer fires for inline or template body
  changes alone in header-only libraries.
- Reviewers end each report with the files and inputs they inspected.
- A candidate issue is recommended for dropping only when an open issue
  already covers it.
- Checklist items satisfied by equivalent means are ticked only with a
  note saying what was done.

## 0.6.0
- PR body rewritten for reviewers: Key points, What and why, Decisions
  worth a look (each with a closed block of evidence, notes and
  alternatives), an optional benchmark, then Behaviours addressed and
  Acceptance criteria in closed blocks. No risk ratings, pending-CI
  checks or workflow vocabulary in the PR.
- A decisions log in the ledger records who made each decision; the PR
  shows the user's decisions first, then any a reviewer could question.
- Stage 0 searches for existing PRs, claims and assignees on the issue,
  and recommends helping there; if the user proceeds anyway, the PR
  says so.
- Contributing upstream: fork detection, PRs against the upstream
  project, pushes only to the user's fork, and the project's
  contribution rules (sign-off, CLA, commit conventions, AI policy).
  Commits are signed off only after the user confirms.
- Every approved risk trigger is checked against the diff at each
  re-rate, and removal is proposed for any that no longer fire.

## 0.5.2
- The acceptance-criteria table states exactly what each verification
  establishes; criteria whose wording claims more get narrower wording
  proposed for approval.
- Plan and code reviewers check each criterion's wording against its
  evidence, including which interface the tests go through.
- At the approval gate, every criterion is reconciled as met as written,
  met under a narrower interpretation, or not met. A narrower
  interpretation is the user's decision, and decides whether the PR
  closes the issue.

## 0.5.1
- Reviewer agents declare their read-only tools in the form Claude Code
  reads (`tools: Read, Grep, Glob`).
- Author, homepage, repository and MIT license added. Published through
  the `prdgi` marketplace.

## 0.5.0
- The skill file is a short outline with ten invariants; each stage's
  rules are in their own file, read at the start of that stage.
- Every stage ends with an exit checklist printed with evidence.

## 0.4.0
- A seventh risk trigger, high consequence, and a worst-failure note on
  every rating.
- Read-only reviewer agents shipped with the plugin.
- Baseline and "fails without the change" checks in a separate worktree.
- Run-state ledger in `.git/issue-to-pr/`, and standard check statuses.

## 0.3.x
- Several issues per run, as one scope and one PR.
- Ask before splitting a scope; tidiness rules for the issue tracker.
- PR body lists each behaviour, its issue and how it's verified.

## 0.2.x
- Risk trigger table and a binding reviewer budget agreed at check-in.
- Opus only for reviewers carrying trigger focus.
- Reviewers refine the plan before you see it; risk can change at code
  review, with evidence.

## 0.1.x
- First release as a plugin, from the `prdgi-plan-issue` skill.
