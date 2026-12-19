# Trigger focus sections (Stages 2 and 4)

Orchestrator: give the reviewer that carries a fired trigger its section
below, copied verbatim, together with the stage file's shared rules. At
Stage 2 the reviewer applies it to the plan; at Stage 4, to the diff.
Every finding names the input, call sequence, caller or interleaving
that triggers it.

## Focus: Public API / ABI
Assess: Every public declaration added or changed. Will callers break,
at source level or binary level (layout, virtual functions, inline
bodies, templates, default arguments, exported symbols)? Any
one-definition-rule risk? How much does the header change force to
recompile? Are the modules deep (simple interface, much behind it) or
shallow? Does the change's stance on versioning and compatibility
(version numbers, stability promises, deprecations, changelog) match
what the issue asks and the repo's versioning rules?
Check: List each public signature added or changed and mark any that
breaks existing callers. Use the ABI checker result if one was run; if
not, say that ABI was judged by reading only.

## Focus: C boundary
Assess: Can any exception escape an `extern "C"` function (that is
undefined behaviour)? Is memory freed by the side that allocated it?
Are error codes and out-parameters reported consistently, including on
failure paths? Are C-visible types still C-compatible?
Check: Unsoundness at the C boundary in the plan or changed code is a
blocker.

## Focus: Concurrency
Assess: Data races on shared state; lock order and possible deadlock;
memory ordering on atomics; callbacks that re-enter or run on another
thread; exceptions escaping a thread's entry function or a callback run
on a worker thread (that calls `std::terminate`); shutdown while work is
in flight.
Check: Name the interleaving (thread A does X while thread B does Y) for
each finding. Use the TSan result if one was run.

## Focus: Ownership across a boundary
Assess: Who owns each resource after the change, and is that clear from
the interface? Dangling references or pointers, double free, use after
move, leaks, and cleanup when an exception is thrown midway. Does
destruction order still hold?
Check: Name the call sequence that leaves a resource dangling, leaked or
freed twice. Use the ASan and leak-check results if they were run.

## Focus: Module lifecycle
Assess: Initialisation and shutdown order, static initialisation order,
registration and deregistration, a second init after shutdown, and what
is left behind when init fails halfway.
Check: Name the startup or shutdown sequence that fails. Check that a
test covers init → shutdown → init where the module supports it.

## Focus: High consequence
Assess: Where untrusted input enters, and whether it's validated before
use (sizes, lengths, counts, encodings, nesting depth). What happens with
malformed, empty, truncated and oversized input. Integer overflow in size
calculations. Allocation or queue growth driven by input, and what
happens when allocation fails. For file operations: paths built from
input, overwrite or deletion of the wrong file, partial writes left
behind on failure. For authentication or cryptography: use of the
repo's existing vetted primitives rather than new ones, and secrets kept
out of logs and errors. For destructive operations: confirmation, and
what's recoverable.
Check: Name the exact input or sequence that produces the failure, and
the worst outcome. Use the ASan, UBSan and fuzzing results if they were
run.

## Focus: Documented contract
Assess: What exactly changed in the precondition, postcondition or
invariant? Which callers rely on the old contract (search for them)? Is
the doc comment updated to match the behaviour?
Check: List callers that would now misbehave. Check that a test asserts
the new contract.

## Goal: Approach (HIGH risk only)
Assess: Is this the right approach at all? Weigh the trade-offs across
the other goals and the alternative the plan names (or a better one).
At Stage 4: now that the code exists, is the approach still right?
Check: Say plainly if you would take a different approach, and why. At
Stage 4, mark it a blocker "wrong approach" only if the approach is
unsafe, breaks a documented rule or invariant, or creates serious
maintenance debt you can name. A different approach you prefer, where
the current one satisfies the issue and its invariants, is a nit at
most.
