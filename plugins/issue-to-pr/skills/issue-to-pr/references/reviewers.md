# Reviewers and the review budget

Read before Stage 0. Stage 0 holds the budget check-in; Stages 2 and 4
spawn reviewers.

## Prompts
Reviewer prompts live in `references/prompts/`: `plan-review.md`
(Stage 2), `code-review.md` (Stage 4) and `trigger-focus.md` (fired
triggers and Approach). Give each reviewer the stage prompt's shared
rules, its goal sections and any focus sections it carries, copied
verbatim, plus the inputs the stage file lists. Reviewers don't see each
other's output.

## Agents and runs
- Agents: this plugin ships two read-only reviewer agents, whose tools
  are limited to Read, Grep and Glob: `issue-to-pr-reviewer` (Sonnet) and
  `issue-to-pr-reviewer-opus` (Opus). Their names may carry the plugin
  prefix. Use them for every reviewer. If they aren't available (for
  example, the skill was installed without its plugin), use a read-only
  agent type if your environment has one, and say so at the check-in.
- Reviewers have no shell, so give them everything they'd otherwise run
  a command for: issue texts, the diff, test evidence and check results.
- Backstop: record `git rev-parse HEAD` and
  `git status --porcelain --ignored` before spawning and compare
  afterwards (invariant I4).
- Models: a reviewer that carries trigger focus sections or the Approach
  goal runs on Opus with medium effort. Every other reviewer runs on
  Sonnet with medium effort. If you can't set the model or the effort,
  say so at the check-in. Never substitute silently.
- A reviewer run is one spawn or one resume of a reviewer. Count every
  run against the approved budget, including a run that failed or was
  interrupted. Retry a failed run only within the budget.
- Every reviewer gets the text of every issue in ISSUES, and the
  Approved scope statement if there is one.

## Goals by category
Approach and trigger focus come on top, at HIGH.

| Category         | Security | Correctness | Testability / Test quality |
|------------------|----------|-------------|----------------------------|
| docs only        | skip     | skip        | skip                       |
| comments only    | skip     | skip        | skip                       |
| tests only       | skip     | run         | run                        |
| build/CI/scripts | run      | run         | skip (*)                   |
| source code      | run      | run         | run                        |

Categories: docs only (Markdown and other files under the docs folder);
comments only (source files where only comments change; a comment change
in a public header, or one that changes a stated contract, counts as
source code); tests only; build/CI/scripts (build files, CMake, package
manifests, CI workflows, scripts, tool config); source code (anything
else). A goal is skipped only if the table allows it for EVERY category
the change touches. When unsure of a file's category, treat it as source
code. (*) Test quality runs if the change alters compiler flags,
sanitizer or test targets, or test discovery.

Always run: Scope and Consistency (Stage 2); Conformance and Standards
(Stage 4). Testability is a Stage 2 goal; Correctness and Test quality
are Stage 4 goals; Security runs at both.

Classify Stage 2 from the files the plan touches, and Stage 4 from
`git diff --stat BASE_SHA...HEAD`. Never reuse the Stage 2 result.

## Packages
- Base, Stage 2: one Sonnet reviewer with every selected goal.
- Base, Stage 4: (1) Conformance + Standards; (2) Correctness + Security
  + Test quality. Drop a reviewer whose goals are all skipped.
- HIGH, option A (focus sections): the base package plus, at each stage,
  one Opus reviewer carrying every fired trigger's focus and Approach.
- HIGH, option B (one per trigger): the base package plus, at each stage,
  one Opus reviewer per fired trigger and one Opus Approach reviewer.
- HIGH, option C (small diff): no Stage 2 reviewers (I review the plan
  myself, and the HIGH interview still happens); at Stage 4, one Sonnet
  reviewer with every selected base goal, plus one Opus reviewer
  carrying every fired trigger's focus and Approach.

## Budget check-in
Held once per run, at the end of Stage 0.

Count:
- now = Stage 2 reviewers + Stage 4 reviewers
- worst case = Stage 2 reviewers + 3 × Stage 4 reviewers (each Stage 4
  reviewer may be re-run up to twice)

LOW risk: print the one-line review plan and continue without waiting.
- If the change is expected to touch only docs, comments or tests, that
  is all.
- Otherwise, show the one-line plan again with the refined plan at
  Stage 2, and I approve both together. Only the single Sonnet plan
  reviewer runs before that approval. If I change the budget then,
  follow what I say.

```
Risk: LOW. Worst plausible failure: a wrong result only.
Review: Stage 2 1 Sonnet; Stage 4 2 Sonnet.
Runs: now 3 (0 Opus); worst case 7 (0 Opus).
```

HIGH risk: show all three options, mark one as recommended, and wait for
my answer before Stage 1. Recommend:
- option C when the change looks small: about five files or fewer and
  about 100 changed lines or fewer, from the issue and the code it
  touches. Give your estimate.
- option B only if the fired triggers sit in unrelated parts of the
  code, so one reviewer would have to split its attention; say why.
- option A otherwise.
If the change turns out larger than your estimate at Stage 2 or 4, say
so; the budget still binds. Example with two triggers:

```
Risk: HIGH. Triggers: concurrency (pool.cpp: new work queue), contract (Pool::submit precondition)
Worst plausible failure: a data race corrupting queued work; a crash
Checks: TSan; a test asserting the new precondition

Option A, focus sections (recommended):
  Stage 2: 1 Sonnet (all goals) + 1 Opus (concurrency, contract, approach)
  Stage 4: 2 Sonnet + 1 Opus (concurrency, contract, approach)
  Runs: now 5 (2 Opus); worst case 11 (4 Opus)

Option B, one reviewer per trigger:
  Stage 2: 1 Sonnet + 3 Opus (concurrency, contract, approach)
  Stage 4: 2 Sonnet + 3 Opus
  Runs: now 9 (6 Opus); worst case 19 (12 Opus)

Option C, small diff (estimate: 3 files, ~40 lines):
  Stage 2: none; you review the plan
  Stage 4: 1 Sonnet (all goals) + 1 Opus (concurrency, contract, approach)
  Runs: now 2 (1 Opus); worst case 6 (3 Opus)
```

Don't estimate tokens. I may pick an option, change the reviewers or
models, or lower the worst case. The plan I approve is binding: its
worst-case total runs and Opus runs are the budget (invariant I5).

Stop and ask me before going further if a new trigger fires at Stage 2
or Stage 4, if risk rises from LOW to HIGH, or if any reviewer run would
go over the approved budget.
