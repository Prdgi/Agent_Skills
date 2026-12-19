# Stage 1: Plan

Draft the plan. It must include:
- Steps. Each step ends with the build green and all tests passing
  (pre-existing failures excepted). The red phase inside a step is the
  only time a test may fail.
- For a bug: a first step that reproduces it as a failing test.
- For a refactor: confirm that existing tests cover the behaviour being
  restructured. If they don't, a first step adds characterisation tests.
- The docs each step updates (doc comments, README, architecture docs,
  ADRs).
- An acceptance-criteria table with these columns:

  | # | Issue | Criterion (issue's wording) | Verified by | What the verification establishes |
  |---|-------|-----------------------------|-------------|-----------------------------------|

  Every criterion from every issue in ISSUES gets a row, quoted as the
  issue words it. "Verified by" names a test, a docs build, or a manual
  check, stated as such. "What the verification establishes" states
  exactly what that evidence shows, and no more: for example "after
  open, use and close, the handle count returns to its starting value",
  not "never leaks handles". Name the interface it goes through (e.g.
  the C++ wrapper or the `extern "C"` entry points) wherever more than
  one exists.
  Where the criterion's wording claims more than any verification can
  establish (absolute words like "never", "always", "all", "any", or an
  interface the tests don't exercise), say so in the row and propose
  narrower wording, marked "proposed". If an issue has no criteria,
  draft them and mark each "proposed". Proposed criteria need my
  approval before Stage 3, whatever the risk. If the
  documented-contract trigger fired, a row names the test that asserts
  the new contract. If the high-consequence trigger fired, rows cover
  malformed, empty and oversized input.
- Tests: observable behaviour is tested through the public interface. A
  planned test of an internal detail says why the detail can't be
  reached that way.
- Approach: the chosen approach and at least one alternative, with a
  one-line reason it was rejected.
- Decisions: every design choice a reviewer could question (it changes
  existing behaviour, adds an assumption callers or custom types must
  meet, or rejects a reasonable alternative), each with its evidence,
  notes and rejected alternatives. Record them in the ledger's decisions
  log, decided by "you in the plan".

Don't show me the draft plan or ask me to approve it. Go straight to
Stage 2: I see the plan only after the reviewers have refined it.

## Exit checklist (print with evidence, copy into the ledger)
- [ ] Criteria: <n> found across the issues, <n> rows in the table, each
      labelled with its issue; proposed criteria marked (or none)
- [ ] Every row's "establishes" column matches its criterion's wording,
      or the gap is stated and narrower wording proposed
- [ ] First step: reproduction (bug), coverage check (refactor), or N/A
      with reason
- [ ] Trigger-specific rows present for every fired trigger that needs
      one, or N/A
- [ ] Alternative named and rejected, with reason
- [ ] Draft plan saved in the ledger and not shown to me
