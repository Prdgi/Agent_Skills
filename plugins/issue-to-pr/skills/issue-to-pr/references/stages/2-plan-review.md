# Stage 2: Plan review

## Review
Re-rate risk from the plan (`references/risk.md`). A newly fired trigger
means: stop and hold the HIGH check-in before any reviewer runs.

If the approved budget has no Stage 2 reviewers (option C), skip to
step 5 of "After the reviews" with the draft as the refined plan, and
mark the reviewer items in the exit checklist N/A.

Classify the plan's files and spawn the approved Stage 2 reviewers in
parallel (`references/reviewers.md`). Every reviewer gets the setup
summary, the text of every issue, the Approved scope statement if any,
and the draft plan. The reviewer with Scope and Consistency also gets
the parent issues, sibling sub-issues and roadmap issues. Run the
backstop check around every reviewer run.

## After the reviews
1. Mark each finding accepted or rejected, with a one-line reason. Keep
   the rejected list in the ledger. If a finding changes what an
   acceptance criterion means or how far the evidence reaches, you
   can't accept it on your own: it goes to me as a decision under I8,
   with your recommendation.
2. Don't settle rejected blockers yourself: list them first in step 5,
   and I decide each one.
3. Hold candidate new issues for Stage 5.
4. Refine the plan with the accepted findings, then re-rate risk from
   the refined plan. If a new trigger fires, or a LOW run becomes HIGH,
   hold the HIGH check-in (both options, then wait). That ends the
   one-stop flow for this run. Once I approve the new budget:
   - the Stage 2 reviews already done stay valid
   - run the newly required Opus reviewer(s) on the refined plan, with
     the new trigger focus and Approach
   - mark their findings accepted or rejected and refine the plan again
   - count their runs against the new budget
   Only then go on to step 5.
5. Show me the refined plan, every finding with its disposition, and any
   proposed acceptance criteria. This is the first time I see the plan.
   LOW risk: include the one-line review plan; approving the plan also
   approves the budget.
   HIGH: interview me about it with /grill-with-docs (or /grilling, or
   ask directly if neither is installed). Give me evidence, not
   pre-selected answers. Record each decision I make in the interview in
   the decisions log, decided by "me in an interview", with the
   evidence, notes and alternatives we discussed.
6. Wait for my approval at any risk level. If I ask for changes, make
   them and show me the plan again; record each change I made as a
   decision, decided by "me at plan approval". Re-run a plan reviewer only if I ask
   for it, and count it against the budget.

## Exit checklist (print with evidence, copy into the ledger)
- [ ] Risk re-rated from the plan and from the refined plan: <result>
- [ ] Reviewer runs: <agent, model, goals> each; runs <used>/<budget>,
      Opus <used>/<budget>
- [ ] Backstop: HEAD and `git status --porcelain --ignored` unchanged
      across every run
- [ ] Every finding has a disposition and reason; rejected blockers
      decided by me (quoted) or none
- [ ] Proposed criteria approved by me (quoted) or none
- [ ] Findings that reinterpret a criterion: each decided by me
      (quoted), or none
- [ ] HIGH: interview held, or N/A (LOW)
- [ ] Plan approved by me (quoted); at LOW, budget approved with it
- [ ] Approved plan saved in the ledger
