# Risk

Read before Stage 0. Stages 0, 2 and 4 rate risk; Stage 4 may also
change it.

## Triggers
A change is HIGH RISK if any trigger below fires for the plan or the
diff; otherwise it is LOW RISK. Each fired trigger adds only its own
extra checks and its own review focus (in
`references/prompts/trigger-focus.md`).

| Trigger | Fires when the plan or diff… | Extra checks | Doesn't fire for |
|---|---|---|---|
| Public API / ABI | changes a declaration in a public header, an exported symbol, or the layout, virtual functions, inline bodies or templates of a public type | ABI checker against BASE_SHA, if one runs locally | a `.cpp` change behind an unchanged header; private headers; in a header-only library, a change to an inline or template body alone, with no declaration, signature, layout or template-parameter change |
| C boundary | touches `extern "C"` functions or C headers, or adds a throw path reachable from them | ASan + UBSan | C++ internals whose throw behaviour is unchanged |
| Concurrency | touches threads, atomics, mutexes, condition variables, thread pools, async callbacks, or state shared between threads | TSan | code documented as single-threaded |
| Ownership across a boundary | changes who owns or frees a resource across a function or module boundary, custom deleters, or destruction order | ASan with leak checking | RAII or smart pointers used inside one function or class |
| Module lifecycle | changes initialisation, shutdown, static init order, or registration | ASan; startup and shutdown tests, including init → shutdown → init | code that runs only after init |
| Documented contract | changes a precondition, postcondition or invariant, including by editing the doc comment that states it | a test that asserts the new contract | wording changes that keep the meaning |
| High consequence | changes code that processes untrusted input (network, files, user-supplied data); writes, moves or deletes files; does authentication, authorisation or cryptography; allocates or queues in amounts sized by input; or performs destructive or irreversible operations | ASan + UBSan; existing fuzz targets for the touched code, if any; tests for malformed, empty and oversized input | code that only handles trusted data generated inside the program |

## Rating
Rate risk at Stage 0 (issue and code), Stage 2 (plan, and again after
refining it) and Stage 4 (diff, and again after each round of fixes).
Each time, print every fired trigger with the file and a one-line
reason, and a consequence note: "Worst plausible failure: <...>", for
example memory corruption, data loss, a security compromise, a crash, an
ABI break, resource exhaustion, or "a wrong result only". The note is
for my judgement; it doesn't change the rating by itself.

Before Stage 4, triggers can only be added. A trigger that newly fires
at Stage 2 means: stop and hold the HIGH check-in (see
`references/reviewers.md`).

HIGH also means: I'm interviewed on the plan at Stage 2, and an Approach
goal joins both review stages.

## Extra checks
After Stage 3, run each fired trigger's checks on the affected tests; at
Stage 5, on the full suite. Report each with its status (see Check
statuses in SKILL.md).

## Risk changes at code review (Stage 4)
The diff is the evidence; the plan was a prediction. Re-rate at the
start of Stage 4 and after each round of fixes, from the full diff. For
any difference from the approved triggers, stop and show me:

- A trigger fires that wasn't approved. Show the file:line that fires
  it, and say which case you believe it is, with evidence:
  - Plan gap: the issue genuinely needs it. Option: accept it as a plan
    gap, add the trigger's checks and focus, and extend the budget by
    the extra runs (say how many, and how many are Opus).
  - Beyond the plan: the code does something the approved plan didn't
    call for. Option: undo that part so the diff stays within the plan.
  Give both options with their cost, recommend one, and wait.
- An approved trigger no longer fires. Check every approved trigger
  against the diff, one by one, every time you re-rate: don't wait to be
  asked. Propose removing each that no longer fires. For each
  such trigger, quote its "Fires when" condition and show why the diff
  doesn't meet it, with evidence (file:line, the diff stat, or the
  absence of the relevant code), and say why that trigger's concern no
  longer applies. "Probably fine" is not a reason. Say what removal
  drops: its extra checks, its focus section, and the Opus runs saved.
  Wait for my approval; a trigger stays until I approve its removal.

If I approve removing every trigger, the run is LOW from then on: the
Approach goal and trigger reviewers drop out. Recalculate the budget:
new budget = runs already used + the runs still possible under the LOW
package (its remaining Stage 4 reviewers and their re-review rounds).
Opus runs already used are spent and stay in both counts; the budget
never drops below what has been used. Show me the old and new figures.
Extra checks already run stay in the record.

Record every trigger change, with when, the evidence and my decision, in
the ledger.
