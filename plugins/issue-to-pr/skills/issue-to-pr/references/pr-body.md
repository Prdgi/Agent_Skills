# PR body (Stage 5)

Build the PR body from the PR template: fill in its sections (issue
links, tests written first, and so on).

Issue links: add "Closes #<n>" only for an issue whose acceptance
criteria were each met as written, met under a narrower interpretation
I accepted, or moved to another issue with my approval. For
any other issue in ISSUES, add "Refs #<n>" and one line saying what is
left. Never close an issue whose behaviour was dropped or only partly
done.

Include, in this order unless the template places
them:

1. Behaviours addressed: a table with one row per behaviour (or one row
   for a refactor or docs change):

   | Behaviour | From issue | Verified by | Main files |
   |-----------|------------|-------------|------------|

   "Verified by" names the tests (or docs build or manual check);
   "Main files" lists the files that carry the change. If there is an
   Approved scope statement, say above the table that the behaviours
   were combined by the user's decision at the scope check.
2. The explanation.
3. The reconciled acceptance-criteria table: each criterion labelled
   with its issue, what the verification establishes, and its verdict
   (met as written, met under a narrower interpretation, or not met).
   For each narrower interpretation, add one line stating it, what it
   leaves out, and my decision.
4. Other relevant details, only where they apply, one line each:
   - risk: fired triggers, the consequence note, their extra checks
     and each check's status, and any trigger added or removed during
     the run, with the reason
   - acceptance criteria moved to another issue, with the link and kind
     ("waiting on dependency" or "deferred defect")
   - plan amendments and plan gaps
   - follow-up issues I approved for opening, with links
   - known limitations, and every check whose status isn't "passed"
     (failed, unavailable, unsupported or pending CI)
5. The definition of done: replace `<!-- dod:insert -->` with it, copied
   word for word from BASE_SHA. If there's no placeholder, put it under
   the template's "Definition of done" heading, or add that heading at
   the end. Tick only the items you verified, each with a short evidence
   note; leave every other box unticked for me.

If there's no template, use these sections in plain Markdown.
