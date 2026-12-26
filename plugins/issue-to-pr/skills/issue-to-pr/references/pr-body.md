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
- Every `<details>` block starts closed, and follows "Collapsed items"
  below.
- Follow the repository's own PR template: put these sections where its
  description goes, and keep its checklist. Tick only items you
  verified; leave the rest unticked for me, and mention at the gate any
  "if applicable" item that doesn't apply.

## Choosing the sections
Before drafting, ask me which sections to include. Pre-tick each from
what the run produced, and leave a section unticked when it would be
empty. Use the multiple-choice question tool with checkboxes
(multi-select), as two questions of four:

- Main sections: Key points · Why and what · Tests written first ·
  Decisions worth a look
- Supporting sections: Calculated acceptance criteria · Behaviours
  addressed · Benchmark · Candidate issues

Under the questions, list the lines that are always included and can't
be unticked: the "Closes"/"Refs" lines; the repository's template
checklist and definition of done; the note on proceeding despite
existing work, with any comparison (when I overrode that check); and an
AI disclosure (when the project asks for one or I did).

If `RUNDATA/pr-body-defaults.md` exists, pre-tick from it instead, still
leaving out sections that would be empty, and say you did. After I
answer, ask once whether to save my choices there as the defaults for
this repository. If the question tool isn't available, show the same
list numbered with its ticks, and let me reply with changes (e.g. "drop
5, add 7").

Record my choices in the ledger. A section I asked for outside this
list is included where I said, and recorded the same way.

## Issue links
Add "Closes #<n>" only for an issue whose acceptance criteria were each
met as written, met under a narrower interpretation I accepted, or moved
to another issue with my approval. For any other issue in ISSUES, add
"Refs #<n>" and one line saying what is left. Never close an issue whose
behaviour was dropped or only partly done.

## Collapsed items
Key points, decisions and candidate issues are each a list item whose
whole content is a closed `<details>` block, with the item's one-line
claim as the summary:
- Inside `<summary>`, write HTML: `<strong>` around the whole line, and
  `<code>` for code. Markdown may not render there.
- Below the summary, write ordinary Markdown, with backticks for code,
  never `<code>`: Markdown still applies there, so text like
  `<code>operator[](json_pointer)</code>` turns into a broken link.
- Leave a blank line after the `<summary>` line and before
  `</details>`, and indent everything inside the block to the list
  item's content, or GitHub renders it as plain text or breaks the list.

```markdown
1. <details><summary><strong>The fast path requires bidirectional iterators.</strong></summary>

   - Evidence: the helper returns `std::prev(members.end())`, and `std::prev` is unconstrained.
   - Rejected: no constraint, which would break types with forward-only iterators.

   </details>
```

`references/pr-body-example.md` is a complete example of a body built
by these rules. Use it for shape only, never for content.

## Structure, in this order (only the sections I chose, plus the lines that are always included)
1. Key points, with no heading: one to three bulleted collapsed items,
   one per most important or impactful change. The summary is the bold
   claim; the body is one or two sentences of support. This is the
   opening summary, so don't repeat it later. Leave test details to
   "Tests written first".
2. The "Closes" and "Refs" lines.
3. Only if I told you to proceed despite existing work on the issue
   (Stage 0): one short paragraph saying the PR was opened deliberately
   alongside the existing PR, why, that you're happy for it to be
   closed in its favour, and who deserves credit. If a comparison with
   the existing PR helps the reviewer, put it in a closed `<details>`
   block, "Comparison with #<n>", right after.
4. If the work was done with an AI tool and the repository asks for
   disclosure, or I asked for it, say so in one sentence (it can share
   the paragraph above).
5. **Why and what** (heading): "Why" first, the problem in plain terms;
   then "What", one bullet per file or area changed. Don't restate the
   key points.
6. **Tests written first** (heading), only if this run added or changed
   tests; leave it out entirely otherwise. One bullet per test: its
   name, what it checks, and how it failed on the base branch before
   the change (from the red-step evidence in the ledger). A test that
   passes on the base branch too, because it pins existing behaviour,
   says so. If the repository's own template has a section for this,
   fill that one instead, once: in my own repositories put it here; in
   another project, keep it where their template puts it.
7. **Decisions worth a look** (heading), only if there are any. Include
   a decision if either:
   - I made it: in an interview, by changing the plan at approval, or
     as one of my decisions under invariant I8 (for example accepting a
     narrower reading of a criterion), or
   - a reviewer could question it: it changes existing behaviour, adds
     an assumption that callers or custom types must meet, or rejects a
     reasonable alternative.
   My decisions come first, then the rest. Each decision is a numbered
   collapsed item: the summary is the decision itself, a one-line
   statement of what was decided. Inside, one bullet each for
   "Evidence:" (test names, results, file:line), "Notes:" (assumptions,
   limits) and "Rejected:" (each alternative with its reason), leaving
   out any that are empty. Take these from the decisions log in the
   ledger.
8. The repository's template checklist and definition of done:
   - For my own repositories, if the template has `<!-- dod:insert -->`,
     replace it with the definition of done copied word for word from
     BASE_SHA; if it has a "Definition of done" heading, put it there.
   - If there's no definition of done but there is a template
     checklist, put a "PR checklist" heading above the checklist, so it
     stands apart from the decisions.
   - Tick only verified items, each with a short evidence note. If an
     item was satisfied by equivalent means rather than exactly as
     worded (e.g. the amalgamation scripts run directly instead of
     `make amalgamate`), tick it only with a note on the same line
     saying what was done, or leave it unticked with that note.
9. A closed `<details>` block, "Calculated acceptance criteria": the
   reconciled table:

   | # | Criterion | Verified by | What the verification establishes | Result |
   |---|-----------|-------------|-----------------------------------|--------|

   Write the result plainly and exactly as the ledger records it:
   "Met", "Not met: <what's missing>", or, for a narrower reading I
   explicitly accepted, the limit itself (for example "Met for the C++
   wrapper; the C entry points are not exercised"). If a criterion was
   moved to another issue, say where and why.
10. A closed `<details>` block, "Behaviours addressed": a table with one
    row per behaviour (or one row for a refactor or docs change):

    | Behaviour | From issue | Verified by | Main files |
    |-----------|------------|-------------|------------|

    If I combined behaviours at the scope check, say so in one plain
    line above the table.
11. **Benchmark** (heading), only if performance is part of the change:
    one table of the main results with the setup in one line; controls
    and other runs in a closed `<details>` block.
12. **Candidate issues** (heading), only for candidates I chose to note
    in the PR instead of opening: one bulleted collapsed item each. The
    summary is the proposed issue title; inside, a "Concern:" bullet in
    plain terms and an "Evidence:" bullet.

If the repository has no template, use these sections in plain
Markdown.
