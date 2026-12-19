# Changelog

Versions follow semantic versioning: a minor version changes how the
skill is invoked or what it asks of you; a patch version fixes or
clarifies without changing that.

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
