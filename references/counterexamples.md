# Counterexamples and the state-space explosion

Two skills separate someone who *runs* a checker from someone who *gets value*
from one: reading counterexamples correctly, and keeping the state space
tractable. This file covers both.

## Table of contents
1. The decisive question on every counterexample
2. Reading a safety counterexample
3. Reading a liveness counterexample (the lasso)
4. Spec-bug vs. system-bug: how to tell
5. The state-space explosion toolkit
6. When the checker finds nothing

---

## 1. The decisive question

When a checker reports a violation, it hands you a **counterexample**: the
shortest behavior reaching the bad state (safety) or a looping behavior that
starves progress (liveness). Before anything else, ask:

> Is this a real bug in the system, or a bug in my model or my property?

Both are common, and the entire value of the loop depends on answering this
honestly. The procedure: replay the trace step by step against the *real* system
and find the first step that the real system *cannot* actually take. If there is
no such step, the bug is real. If there is, your model is too permissive — fix it
and rerun.

---

## 2. Reading a safety counterexample

A safety counterexample is a finite sequence of states `s0 → s1 → … → sk` where
`sk` violates an invariant. To diagnose:

1. **Confirm the violation.** Look at `sk` and check which conjunct of the
   invariant is false. (If it's the *type* invariant, you have a modeling error,
   not a system bug — fix the model.)
2. **Find the breaking action.** The transition `s_{k-1} → sk` is the action that
   broke it. Identify which named action fired and read its guard/effect.
3. **Walk backward for the root cause.** The breaking action is often a symptom;
   the real cause is an earlier state that *enabled* it. Trace back: how did we
   reach an `s_{k-1}` where this action was both enabled and harmful?
4. **Classify.** Could the real system reach `s_{k-1}` and take that action? If
   yes → real bug. If no → which guard is missing in your model that the real
   system enforces?

Tips:
- TLC/SPIN give the *shortest* counterexample (use BFS in SPIN with `-bfs`);
  shortest traces are easiest to read — prefer them.
- Print/inspect the full state at each step, not just the variables you suspect;
  the cause is often in a variable you weren't watching.
- If the trace is long and repetitive, a reduction (symmetry/POR) or a smaller
  instance usually yields a shorter, clearer trace for the same bug.

---

## 3. Reading a liveness counterexample (the lasso)

A liveness counterexample is a **lasso**: a finite *stem* `s0 → … → si` followed
by a *cycle* `si → … → si` that repeats forever, along which the "good thing"
never happens. The system is stuck in a loop that postpones progress indefinitely.

To diagnose:
1. **Identify the cycle.** Which states repeat, and what action(s) fire on the
   loop?
2. **Find the starved action.** Which action *would* make progress but never
   fires on the cycle? That's the one being starved.
3. **Fairness check first.** The most common cause is *missing fairness*: the
   cycle starves an action that, in reality, a fair scheduler would eventually
   run. If so, the counterexample is spurious — add the appropriate `WF`/`SF`
   (see `references/temporal-logic.md`) and rerun.
4. **If fairness is already correct**, this is a real liveness bug: a genuine
   livelock/starvation the system can exhibit. The cycle shows you exactly how.

The discipline: on *every* liveness counterexample your first reflex is "did I add
the right fairness?" Only after fairness is correct is a liveness counterexample
trustworthy.

---

## 4. Spec-bug vs. system-bug: how to tell

| Signal | Likely a model/spec bug | Likely a real system bug |
|---|---|---|
| Type invariant violated | ✓ (malformed model) | |
| Trace does something the real system prevents | ✓ (missing guard) | |
| Liveness fails instantly, trivially | ✓ (missing fairness) | |
| Property green and *cannot* be made to fail | ✓ (vacuous/mis-stated) | |
| Trace is a plausible real execution | | ✓ |
| Bug reproduces in a quick targeted test | | ✓ |
| Counterexample matches a known incident | | ✓ |

When in doubt, try to **reproduce the counterexample in the real system** (or a
small test). A reproducible counterexample is a real bug; one that can't be
reproduced because the real system blocks an intermediate step reveals a missing
constraint in your model.

---

## 5. The state-space explosion toolkit

The reachable state count grows combinatorially in processes, variables, and
domain sizes — the central difficulty of model checking. Apply these *before*
weakening the property, roughly in order of effort/payoff:

1. **Smaller finite instances.** Drop from N processes to 3 (often 2). The
   *small-scope hypothesis* says most bugs surface at small sizes. Start small,
   grow only to chase a suspected N-dependent bug.
2. **Symmetry reduction.** Declare interchangeable processes/values as a symmetric
   set; the checker quotients equivalent states (TLC `SYMMETRY Perms(Procs)`,
   SPIN scalar sets). Can shrink the space by orders of magnitude for free.
3. **Partial-order reduction (POR).** Skip redundant interleavings of independent
   actions — if two actions commute and don't touch shared state, exploring one
   order suffices. SPIN does this automatically; Concuerror uses dynamic POR.
   Enormous wins on message-passing models.
4. **Abstraction.** Replace a detailed subsystem with a nondeterministic stub that
   over-approximates it. If the abstract model is safe, the concrete one is
   (modulo checking that any counterexample isn't an artifact of the stub).
   Predicate abstraction and data abstraction (collapse a domain to its relevant
   equivalence classes) are the standard moves.
5. **Constraints / views.** Bound counters (`CONSTRAINT x < 5`) and project away
   irrelevant variables (`VIEW`) so distinct-but-equivalent states merge.
6. **Symbolic methods.** Switch from explicit enumeration (TLC, SPIN) to BDDs
   (NuSMV) or SMT (Apalache). When the space is large but structured, symbolic
   representations compress it dramatically and can prove unbounded properties via
   induction.
7. **Bounded model checking (BMC).** Check all behaviors up to depth *k* via SAT.
   Finds shallow bugs fast and is complete up to the system's diameter — but a
   clean BMC run at depth *k* is **not** a full proof unless *k* exceeds the
   diameter (or you use k-induction).

Order of reach: try smaller instance + symmetry + POR first (cheap, lossless),
then abstraction and symbolic methods (more work, sometimes approximate).

---

## 6. When the checker finds nothing

A "no errors" result is only as trustworthy as the model. Before believing it:

- **Confirm the model is alive.** Check that the reported number of distinct
  states is plausibly large — a model with very few states may be *dead* (an
  action's guard is wrong and nothing fires). If the count is suspiciously tiny,
  the model isn't exploring anything.
- **Inject a known bug.** Temporarily break the system (remove a guard, weaken the
  lock) and confirm the checker *catches* it. A check that can't find a planted
  bug isn't checking what you think.
- **Confirm properties can fail.** A property that's vacuously true (`[](false ->
  …)`) passes while testing nothing. Make each property fail at least once during
  development.
- **Check coverage of actions.** TLC can report which actions never fired
  ("action enablement"); SPIN reports unreached states. Unfired actions mean part
  of your model is dead code.
- **Remember the scope.** Explicit/bounded checks prove the property *for the
  instance and depth checked*, not for all N or all depths. State that scope when
  reporting results — "verified for 3 nodes, message buffer ≤ 2" is honest;
  "proven correct" usually isn't unless you used an inductive/symbolic proof.

A green check means: *under this abstraction, at this scope, with these fairness
assumptions, the stated properties hold.* Report it with those qualifiers, and
the model checking will have earned its trust.
