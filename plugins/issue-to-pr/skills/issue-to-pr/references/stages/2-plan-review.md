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
   HIGH: interview me about it, following "Plan interview" below. Don't
   use /grilling or /grill-with-docs for this step: they ask for a
   recommended answer to each question, which this interview forbids.
   Record each decision I make in the interview in the decisions log,
   decided by "me in an interview", with the evidence, notes and
   alternatives we discussed.
6. Wait for my approval at any risk level. If I ask for changes, make
   them and show me the plan again; record each change I made as a
   decision, decided by "me at plan approval". Re-run a plan reviewer only if I ask
   for it, and count it against the budget.

## Plan interview (HIGH risk)
The aim is for me to judge your plan, so nothing in a question may steer
my answer. Re-read this section immediately before asking the first
question.
- Find the decisions in the refined plan that most deserve my judgement:
  your decisions under invariant I8, choices with a reasonable
  alternative, assumptions other code must meet, and any weak spots the
  reviewers raised. Ask about the most consequential first.
- One question per decision, and one decision per question. Ask them one
  at a time, or a few at once with the multiple-choice question tool,
  but each answered on its own.
- For each, give the evidence and the trade-off of every option in a
  neutral order and neutral words.
- Never mark an option as recommended, put a preferred option first, or
  argue for one in the question. This overrides the question tool's own
  guidance to mark a recommended option.
- Never offer an option that answers several questions at once, such as
  "Accept all" or "Approve the rest".
- If my answer is thin, or it opens a weak spot, ask a follow-up. If I
  ask what you would choose, say so plainly, with your reason, as a
  reply to that question, and then let me answer.
- If an answer changes the plan, update it, and say what changed before
  asking me to approve the plan.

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
- [ ] HIGH: interview held per "Plan interview": each question quoted
      with my answer; no option marked or ordered as recommended; no
      option answering several questions; or N/A (LOW)
- [ ] Plan approved by me (quoted); at LOW, budget approved with it
- [ ] Approved plan saved in the ledger
