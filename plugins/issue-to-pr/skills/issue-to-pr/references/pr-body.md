# PR body (Stage 5)

The PR body is for the reviewer, not a record of this run. The full
record (risk ratings, budgets, findings, checklists, check statuses)
stays in the ledger and at my approval gate.

## Rules
- Say each point once. Write in plain language: none of this skill's
  own vocabulary, such as "trigger", "risk rating", "narrower
  interpretation", "accepted this reading", "Approved scope", "ledger"
  or "stage". Describe the thing itself instead.
- No risk rating, review budget or reviewer findings.
- No checks that are pending CI or that CI reports itself. Mention a
  check only where a reviewer needs to know something about it (e.g.
  a file was edited by hand instead of generated).
- At most one table outside `<details>` blocks.
- Visible text (outside `<details>`) should be short: for a small diff,
  no longer than the diff itself. Anything long goes in `<details>`.
- Every `<details>` block starts closed.
- Follow the repository's own PR template: put these sections where its
  description goes, and keep its checklist. Tick only items you
  verified; leave the rest unticked for me, and mention at the gate any
  "if applicable" item that doesn't apply.

## Choosing the sections
Before drafting, ask me which sections to include. Pre-tick each from
what the run produced, and leave a section unticked when it would be
empty. Use the multiple-choice question tool with checkboxes
(multi-select), as two questions of four:

- Main sections: Key points · What and why · Decisions worth a look ·
  Benchmark
- Supporting sections, collapsed: Behaviours addressed · Acceptance
  criteria · Candidate issues · Comparison with existing PR

Under the questions, list the lines that are always included and can't
be unticked: the "Closes"/"Refs" lines; the repository's template
checklist; the note on proceeding despite existing work (when I
overrode that check); and an AI disclosure (when the project asks for
one or I did).

If `.git/issue-to-pr/pr-body-defaults.md` exists, pre-tick from it
instead, still leaving out sections that would be empty, and say you
did. After I answer, ask once whether to save my choices there as the
defaults for this repository. If the question tool isn't available,
show the same list numbered with its ticks, and let me reply with
changes (e.g. "drop 5, add 7").

Record my choices in the ledger. A section I asked for outside this
list (as with a candidate-issue note) is included where I said, and
recorded the same way.

## Issue links
Add "Closes #<n>" only for an issue whose acceptance criteria were each
met as written, met under a narrower interpretation I accepted, or moved
to another issue with my approval. For any other issue in ISSUES, add
"Refs #<n>" and one line saying what is left. Never close an issue whose
behaviour was dropped or only partly done.

## Structure, in this order (only the sections I chose, plus the lines that are always included)
1. **Key points** (heading): one to three bullets, each a bold one-line
   claim with one supporting sentence, covering the most important or
   impactful changes. Include the test that fails on the base branch
   when there is one. This section is the opening summary, so don't
   repeat it later.
2. The "Closes" and "Refs" lines.
3. Only if I told you to proceed despite existing work on the issue
   (Stage 0): one short paragraph saying the PR was opened deliberately
   alongside the existing PR, why, that you're happy for it to be
   closed in its favour, and who deserves credit. If a comparison with
   the existing PR helps the reviewer, put it in a `<details>` block
   right after.
4. If the work was done with an AI tool and the repository asks for
   disclosure, or I asked for it, say so in one sentence (it can share
   the paragraph above).
5. **What and why** (heading): "Why" first, the problem in plain terms;
   then "What", one bullet per file or area changed. Don't restate the
   key points.
6. **Decisions worth a look** (heading), only if there are any. Include
   a decision if either:
   - I made it: in an interview, by changing the plan at approval, or
     as one of my decisions under invariant I8 (for example accepting a
     narrower reading of a criterion), or
   - a reviewer could question it: it changes existing behaviour, adds
     an assumption that callers or custom types must meet, or rejects a
     reasonable alternative.
   My decisions come first, then the rest. Each decision is a numbered
   bold one-line statement of what was decided, followed by a closed
   `<details>` block with the summary "Evidence, notes and
   alternatives", holding: the evidence (test names, results,
   file:line), notes (assumptions, limits), and each alternative
   rejected with its reason. Take these from the decisions log in the
   ledger.
7. **Benchmark** (heading), only if performance is part of the change:
   one table of the main results with the setup in one line; controls
   and other runs in a closed `<details>` block.
8. **Candidate issues** (heading), only for candidates I chose to note
   in the PR instead of opening: for each, the concern in plain terms,
   the evidence, and why no issue was opened. Not collapsed, since I
   chose to raise it with the reviewer.
9. A closed `<details>` block, "Behaviours addressed": a table with one
   row per behaviour (or one row for a refactor or docs change):

   | Behaviour | From issue | Verified by | Main files |
   |-----------|------------|-------------|------------|

   If I combined behaviours at the scope check, say so in one plain
   line above the table.
10. A closed `<details>` block, "Acceptance criteria": the reconciled
   table:

   | # | Criterion | Verified by | What the verification establishes | Result |
   |---|-----------|-------------|-----------------------------------|--------|

   Write the result plainly and exactly as the ledger records it: "Met",
   "Not met: <what's missing>", or, for a narrower reading I explicitly
   accepted, the limit itself (for example "Met for
   the C++ wrapper; the C entry points are not exercised"). If a
   criterion was moved to another issue, say where and why.
11. The repository's PR template checklist, if it has one. For my own
    repositories, if the template has `<!-- dod:insert -->`, replace it
    with the definition of done copied word for word from BASE_SHA; if
    it has a "Definition of done" heading, put it there. Tick only
    verified items, each with a short evidence note. If an item was
    satisfied by equivalent means rather than exactly as worded (e.g.
    the amalgamation scripts run directly instead of `make
    amalgamate`), tick it only with a note on the same line saying
    what was done, or leave it unticked with that note.

If the repository has no template, use these sections in plain
Markdown.
