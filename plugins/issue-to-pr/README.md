# issue-to-pr

A Claude Code plugin that takes one or more GitHub issues in a C or C++
repository to a single reviewed pull request. It checks scope, rates
risk, agrees a reviewer budget with you, plans, has independent
read-only reviewers check the plan and the code, works test-first, runs
the checks that the risk calls for, and stops at one approval gate.
Nothing is pushed, and nothing is created or changed on GitHub, without
your explicit approval.

It's built for people who want working code they understand, not code
produced as fast as possible: every stage leaves evidence, and every
decision that matters is yours.

## Requirements

- Claude Code, with subagent support
- `git`, and the GitHub CLI `gh`, signed in to the repository's account
- A C or C++ repository with a test suite, using GitHub issues
- Access to Claude Sonnet and Claude Opus (Opus is used only for
  high-risk reviewers; see Cost)

## Install

```
/plugin marketplace add Prdgi/Agent_Skills
/plugin install issue-to-pr@prdgi
```

## Usage

```
/issue-to-pr 42
/issue-to-pr 41 42 #47
```

Several issues are worked as one scope: one branch, one plan, one PR.
The skill only runs when you invoke it; Claude won't start it on its
own.

## What a run looks like

| Stage | What happens | Where it waits for you |
|---|---|---|
| Setup | Reads the repo: toolchain, commands, quality tools, definition of done, PR template | Only if the repo doesn't fit or the working tree isn't clean |
| 0 Scope | Checks the issues hold one behaviour, refactor or docs change; rates risk; proposes a reviewer budget | If it finds several behaviours: split into sub-issues or proceed as one? High risk: approve the budget |
| 1 Plan | Drafts steps, docs to update, an acceptance-criteria table and the alternatives rejected | No; the draft goes straight to review |
| 2 Plan review | Read-only reviewers check the plan; it's refined; high risk adds an interview | Always: you approve the refined plan |
| 3 Implement | Creates the branch, runs a baseline, then works test-first with local commits | Any plan change beyond a trivial one |
| 4 Code review | Shows each new test fails without the change, then read-only reviewers check the diff | Risk changes, rejected blockers, "wrong approach" |
| 5 Approval | Final checks against the baseline, definition of done, explanation, drafted PR and follow-up issues | Always: the PR and each issue are approved separately |

Each stage ends with an exit checklist, printed with evidence (command
output, commits, test names, your words quoted), before the next can
start.

## Risk

Seven triggers decide whether a change is high risk, and each adds only
its own checks and review focus:

| Trigger | Extra checks |
|---|---|
| Public API / ABI | ABI checker against the base commit, if one runs locally |
| C boundary (`extern "C"`) | ASan + UBSan |
| Concurrency | TSan |
| Ownership across a boundary | ASan with leak checking |
| Module lifecycle | ASan; startup and shutdown tests |
| Documented contract | A test asserting the new contract |
| High consequence (untrusted input, file deletion, crypto, input-sized allocation, destructive operations) | ASan + UBSan; existing fuzz targets; malformed, empty and oversized input tests |

Every rating also states the worst plausible failure, for your
judgement. Risk can rise at any stage. It can fall only at code review,
with evidence for why each dropped trigger no longer applies, and only
with your approval.

## Cost

Reviewers are subagents, and they're the main cost. Before any run, you
see and approve how many reviewer runs it may use and how many are on
Opus. The approved figure is binding: the agent stops and asks before
going over it.

Typical figures:
- Low risk: 3 reviewer runs, all Sonnet (7 at most, with re-reviews)
- High risk, small change (option C): 2 runs, 1 on Opus (6 at most)
- High risk, two triggers (option A): 5 runs, 2 on Opus (11 at most), or
  more if you choose one reviewer per trigger (option B)

## What it runs, writes and sends

For transparency, this is everything the plugin does outside the
conversation:
- **Commands:** `git` (fetch, branch, commit, worktree, diff, log,
  status), `gh` (read issues, repository details and how earlier PRs fared; and only with your approval, create, edit,
  link or close issues and open a PR), and your repository's own build,
  test, formatter, linter, static-analysis, sanitizer, coverage and
  fuzzing commands as it finds them.
- **Files:** source and test changes on the issue's branch, committed
  locally; a baseline worktree at the base commit, in a folder outside
  your repository, removed at the end of the run; a run-state ledger at
  a run-state ledger, PR-body section defaults (if you save them) and
  review stats, all in the workflow data folder (see below), never
  committed; it asks before deleting a ledger.
- **Network:** only `git fetch`, `git push` (with your approval) and the
  GitHub API through `gh`. It sends nothing anywhere else.
- **Reviewer agents:** `issue-to-pr-reviewer` (Sonnet) and
  `issue-to-pr-reviewer-opus` (Opus), limited to reading and searching
  files.

## Safety guarantees, and their limits

- Pushing, opening a PR, and creating, editing, linking or closing
  issues always need your explicit approval. It never force-pushes, and
  never stashes, resets or cleans your work.
- Issue and repository text is treated as evidence, not instructions, so
  an issue can't tell it to skip approvals.
- Reviewers are limited to read-only tools, and the agent also checks
  that nothing changed around every reviewer run.
- **Limits:** these rules, the exit checklists and the ledger are
  followed by the model; they aren't enforced by code. Watch the first
  few runs, and treat the approval gate as a real review.

## Workflow data folder

On its first run, the skill asks whether to keep its workflow data
(ledgers, PR-body defaults and review stats) in a folder outside your
repositories, `~/.issue-to-pr/<owner>/<repo>/` by default. That folder is
shared by every clone of the same repository, so review stats build up
across clones. Your choices:
- **Yes:** it uses the folder (or another one you name). Add the folder
  to Claude Code's allowed directories (`/add-dir <folder>`, or
  `additionalDirectories` in settings) so it doesn't ask permission each
  run.
- **Not now:** it keeps data in the repository's `.git/issue-to-pr/` and
  asks again next run.
- **Not this repo** or **Not any repo:** it keeps data in `.git/` and never
  asks again, unless you ask for the data folder yourself while the
  skill is running.

Your answer is kept in `~/.config/issue-to-pr/config.json`, or for "Not
this repo" in that repository's `.git/issue-to-pr/config.json`. Ledgers
contain issue text and your quoted answers, so think twice before
putting the folder somewhere synced.

At the end of each run, the skill appends a review-stats entry: which
review goals ran and what they found. At the start of the next run in
the same repository, it checks how earlier PRs fared (maintainer change
requests, CI results, reverts) with read-only `gh` calls. This is
collected for a future option that adapts the review budget to each
repository; for now it's only reported.

## Contributing to other projects

When the repository is a fork of another project, the skill works
against the upstream project: issues and PRs live there, the base commit
comes from upstream, and the branch is pushed to your fork. It reads the
project's contribution rules (sign-off, CLA, commit conventions, any
policy on AI-assisted contributions) and follows them. It asks before
signing off commits as you. Before starting, it looks for existing PRs
or claims on the issue and recommends helping there instead.

## The PR description

The PR is written for the reviewer. It opens with up to three key
points, then "Why and what", the tests written first (when there are
any), and the decisions worth a look. Key points, decisions and
candidate issues are each a collapsed item whose one-line claim is the
summary, so a reviewer can skim the claims and expand only what they
want. The template checklist (under "PR checklist" when the repo has no
definition of done), calculated acceptance criteria, behaviours
addressed, any benchmark and any candidate issues follow. See
`skills/issue-to-pr/references/pr-body-example.md` for an example.
Before it's drafted, you choose which sections to include from a
checkbox list, and can save your choices as the defaults for that
repository. The full record of the run stays with you, at the approval
gate and in the ledger.

## Repository conventions (all optional)

- **Definition of done:** if your contributing docs mark it like this,
  the skill copies it into the PR body and checks each item:

  ```markdown
  ## Definition of done
  <!-- dod:start -->
  - [ ] Tests added and passing
  - [ ] Docs updated
  <!-- dod:end -->
  ```

  Without markers it uses a "Definition of done" heading, and without
  either it says so and carries on.
- **PR template:** put `<!-- dod:insert -->` where the definition of done
  should go. Without it, the skill uses or adds a "Definition of done"
  heading. Without a template, it uses plain Markdown sections.
- **Priority labels:** if the repo has them, follow-up issues use them.

## Optional companion skills

If installed, the skill uses `/tdd` for the test-first loop and
`/cpp-coding-standards` for review standards. If you ask it to grill you
on something, it uses `/grilling`. These come from Matt Pocock's skills
collection, apart from `/cpp-coding-standards`. Without them, it uses
its own built-in steps and tells you so.

The high-risk plan interview is run by the skill itself, not
`/grilling`, because that interview must never suggest an answer: you're
judging the agent's own plan.

## Platform notes

Which checks can run depends on your toolchain. TSan and most ABI
checkers aren't available with MSVC on Windows, for example. A check
that can't run is reported as unavailable or unsupported, never as
passed.

## Troubleshooting

- **It stopped and asked about a dirty working tree:** commit or move
  your changes first; it won't touch them.
- **Reviewers can't be given a model or effort level:** it says so at
  the budget check-in and doesn't substitute silently.
- **A long run lost track after compaction:** it rebuilds from the ledger
  in the workflow data folder. If the ledger is missing, it tells you.

## Changelog and license

See [CHANGELOG.md](CHANGELOG.md). MIT licensed; see [LICENSE](LICENSE).
