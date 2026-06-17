---
name: model-checking
description: >
  Expert workflow for formal model checking: extracting a finite state machine
  from a system, formalizing correctness properties, encoding a model, running a
  checker, and interpreting counterexamples. Use this skill whenever the user
  wants to model-check, formally verify, or find concurrency/protocol/distributed
  bugs in a design — including any mention of TLA+, TLC, Apalache, SPIN/Promela,
  NuSMV, Alloy, code-level checkers (Concuerror, Java Pathfinder), temporal
  logic (LTL/CTL), safety/liveness
  properties, invariants, fairness, deadlock/livelock/race detection, state-space
  exploration, or "model the state machine of X and check it." Trigger this even
  when the user only describes a concurrent algorithm, cache-coherence protocol,
  consensus/leader-election logic, lock/queue, or state machine and asks whether
  it's correct — that is a model-checking task even if they don't name a tool.
---

# Model Checking

Model checking proves (or refutes) that a finite-state model of a system
satisfies a temporal-logic property by exhaustively exploring its reachable
states. Unlike testing, a passing check is a proof over *all* executions of the
model; unlike theorem proving, it is push-button and produces a concrete
counterexample trace when the property fails. The hard parts are never the tool:
they are (1) abstracting the real system into the *right* state machine, and
(2) stating the property precisely enough to be meaningful. This skill is built
around those two crafts.

## The core loop

Work through these phases in order. Most real failures come from doing phase 2
or 3 sloppily, so do not rush them.

1. **Frame the problem.** Decide whether model checking is even the right tool.
2. **Extract the state machine.** Identify state variables, initial states, and
   transitions. This is "trouver la machine à état."
3. **Formalize the properties.** Write safety, then liveness, then fairness.
4. **Choose the tool.** Match the problem shape to a checker.
5. **Encode the model.** Translate the state machine into the spec language.
6. **Run and diagnose.** Read counterexamples; decide spec-bug vs system-bug.
7. **Tame the state space.** Bound, abstract, and reduce until it's tractable.

Each phase below is a summary. Pull the matching reference file into context when
you reach the detailed work — they contain the patterns, idioms, and gotchas.

- `references/state-machines.md` — extracting and abstracting the state machine
- `references/temporal-logic.md` — LTL, CTL, safety/liveness, fairness, invariants
- `references/tools.md` — TLA+/TLC/Apalache, SPIN, NuSMV, Alloy, Concuerror, selection
- `references/counterexamples.md` — reading traces, state-space explosion, reductions

---

## Phase 1 — Frame the problem

Model checking earns its keep on **concurrent, reactive, or distributed** logic
where the bug lives in the *interleaving* of events: protocols, consensus,
leader election, cache coherence, locks, lock-free data structures, state
machines, schedulers, and message-passing designs. These are exactly the systems
where human reasoning and ordinary tests miss corner cases, because the number of
interleavings explodes far beyond what a test suite covers.

It is the **wrong** tool when:

- The system is essentially **sequential** with rich data and no concurrency —
  property-based testing (PropEr, QuickCheck, Hypothesis) gives more value per
  hour.
- Correctness depends on **unbounded data or arithmetic** that can't be abstracted
  to a small domain — reach for a theorem prover (Coq, Isabelle, Lean) or an SMT
  encoding (Apalache, which is symbolic, fares better here than explicit TLC).
- You only need to check a **single fixed execution** — that's a test, not a model.

Before going further, write one sentence: *"What property, over what behaviors,
am I trying to establish?"* If you can't, you're not ready for phase 2.

A useful sizing question: how big is the *reachable* state space likely to be?
Explicit-state checkers (TLC, SPIN) comfortably handle 10^6–10^9 states with
reduction. Beyond that you need symbolic methods (NuSMV's BDDs, Apalache's SMT)
or stronger abstraction. See `references/counterexamples.md` for the explosion
toolkit.

---

## Phase 2 — Extract the state machine

This is the highest-leverage phase and the one people skip. A model checker can
only verify the machine you give it; a wrong abstraction yields confident,
meaningless results. The goal is the **smallest** state machine that still
exhibits the behavior whose correctness is in question.

Work through four questions. Full guidance and worked examples are in
`references/state-machines.md`; the summary:

1. **State variables.** What is the minimal set of variables whose values fully
   determine "where" the system is? For a lock: who holds it, who's waiting. For
   consensus: each node's current term, vote, log index. Drop everything that
   doesn't affect the property — payload bytes, timestamps, anything decorative.

2. **Initial states.** What are the legal starting configurations? Often a single
   one, but sometimes a set (e.g. any initial leader).

3. **Transitions (actions).** Each is a guarded, atomic step: a precondition over
   the current state and an effect producing the next state. Enumerate them as
   *named actions* ("a node times out," "a message is delivered," "the writer
   commits"). The next-state relation is the disjunction of all actions.

4. **Atomicity / granularity.** This is where most modeling bugs hide. Decide what
   counts as one indivisible step. Too coarse and you hide the very race you're
   hunting; too fine and the state space explodes. The rule: a step boundary must
   sit at every point where *another process could interleave and observe or
   mutate shared state.* If two memory accesses can be reordered or interrupted
   by another thread, they are two steps, not one.

Model the **environment** as nondeterministic actions too: networks drop,
duplicate, and reorder messages; schedulers pick any ready process; clocks drift.
If you want to verify the system survives an adversarial environment, the
environment's misbehavior must appear as transitions, not as assumptions.

Output of this phase: a written list of state variables, the init predicate, and
a named set of transition actions with their guards and effects. Get this on
paper (or in a scratch file) before touching any tool.

---

## Phase 3 — Formalize the properties

Classify every property as **safety** or **liveness** first — they're checked,
counterexampled, and (crucially) affected by fairness very differently. Details
and the temporal-logic operators are in `references/temporal-logic.md`.

- **Safety — "nothing bad ever happens."** Violated by a *finite* prefix. The
  workhorse is the **invariant**: a predicate that must hold in every reachable
  state (mutual exclusion, type-correctness, "no two leaders in one term," "the
  log is never inconsistent"). Most of your value comes from invariants — write
  them first and write many. Some safety properties need history (e.g. "x only
  increases"), expressed as an action property or over `[Next]`.

- **Liveness — "something good eventually happens."** Violated only by an
  *infinite* behavior (a loop that starves progress). Termination, "every request
  eventually gets a response," "a leader is eventually elected." These require
  **fairness assumptions**, or every checker trivially refutes them with the
  behavior "the system does nothing forever."

- **Fairness.** *Weak fairness* on an action: if it stays continuously enabled,
  it eventually fires. *Strong fairness*: if it's enabled infinitely often, it
  eventually fires. Under-specifying fairness produces bogus liveness
  counterexamples; over-specifying it can hide real starvation bugs. Add the
  *weakest* fairness that reflects what the implementation actually guarantees.

Write properties incrementally and run after each: a property that passes
immediately on the first try is suspicious — confirm it can actually fail by
temporarily breaking the model. A property that can never be violated isn't
testing anything.

---

## Phase 4 — Choose the tool

Match the problem shape, not fashion. Full comparison in `references/tools.md`.

- **TLA+ with TLC** — the default for distributed systems and protocol *design*.
  Expressive (math + temporal logic), great for "is this algorithm correct,"
  explicit-state with good reductions. Apalache is the symbolic (SMT) backend for
  larger/parametric models and inductive-invariant proofs.
- **SPIN / Promela** — concurrent software with explicit processes and channels;
  fast, mature, strong partial-order reduction; LTL safety + liveness.
- **NuSMV / nuXmv** — synchronous/hardware-style finite-state machines; symbolic
  BDD and bounded SAT model checking; CTL and LTL.
- **Alloy** — structural/relational properties and bounded *configuration*
  checking ("does any instance up to size N violate this"); great for data
  models, less for temporal protocols (though Alloy 6 adds temporal).
- **Code-level concurrency checkers** — tools that explore the interleavings of
  *actual code* rather than an abstract model, to find deadlocks, races, and
  crashes with no separate spec to maintain. Examples: Concuerror (Erlang/Elixir),
  Java Pathfinder (JVM bytecode), CHESS / coyote (.NET), Loom (Rust), and Go's
  race detector for lighter checking. Pick one matching your implementation
  language when you want to verify the *code*, not the design.

Rule of thumb: **verify the *design* with a spec-level checker (TLA+, SPIN,
NuSMV), then verify the *implementation* with a code-level checker for your
language.** The two compose — a design check tells you the algorithm is correct;
a code check tells you the code faithfully implements it. They target different
bug classes and neither replaces the other.

---

## Phase 5 — Encode the model

Translate the phase-2 state machine literally into the chosen language. Keep the
model **as abstract as the property allows** — every extra variable multiplies
the state space. Concrete idioms per tool are in `references/tools.md`. General
discipline:

- One spec variable per phase-2 state variable; one spec action per phase-2
  action, with the guard as its enabling condition.
- Replace unbounded types with the smallest finite domain that preserves the
  behavior (e.g. 3 nodes often suffices to expose a race that "N nodes" has;
  IDs as a symmetric set).
- Make nondeterminism explicit (choose among enabled actions / among message
  deliveries). Don't accidentally serialize what should interleave.
- Add the invariants from phase 3 as checked properties, plus a **type
  invariant** (every variable stays in its declared domain) — this catches
  modeling errors fast.

Sanity-check the model *before* trusting a "no errors" result: confirm the
expected number of distinct states is in a plausible range, and that injecting a
known bug produces a counterexample. A model that finds nothing may simply be
dead (no enabled actions) — check that states are actually being generated.

---

## Phase 6 — Run and diagnose

When the checker reports a violation it hands you a **counterexample**: a
shortest trace of states/actions from an initial state to the bad state (safety)
or a lasso — a prefix plus a repeating cycle — that starves progress (liveness).
Reading these well is a core skill; see `references/counterexamples.md`.

The decisive question on every counterexample: **is this a real bug in the
system, or a bug in my model/property?** Both are common. Walk the trace action
by action and ask at the failing step whether that transition is something the
real system can actually do. If yes, you found a real defect — celebrate, that's
the point. If no, your model is too permissive (missing a guard, wrong
atomicity, missing fairness) — tighten it and rerun.

Iterate phases 2–6. Real verification is a loop of "check → counterexample →
refine model or fix system → recheck," converging when every stated property
holds and you've convinced yourself the model faithfully represents the system.

---

## Phase 7 — Tame the state space

When the check is too slow or runs out of memory, apply reductions before
weakening the property. Toolkit detailed in `references/counterexamples.md`:

- **Smaller finite instances** — 3 nodes instead of 7; the smallest size that can
  manifest the bug usually suffices ("small scope hypothesis").
- **Symmetry reduction** — treat interchangeable processes/values as a symmetric
  set so the checker collapses equivalent states (TLC `symmetry`, SPIN scalar
  sets).
- **Partial-order reduction** — skip redundant interleavings of independent
  actions (SPIN does this automatically; huge for message-passing models).
- **Abstraction** — replace a detailed component with a nondeterministic stub
  that over-approximates its behavior; if the abstract model is safe, so is the
  concrete one.
- **Symbolic methods** — switch from explicit enumeration (TLC, SPIN) to BDD
  (NuSMV) or SMT (Apalache) when the state space is large but structured.
- **Bounded model checking** — check all behaviors up to depth k; finds shallow
  bugs fast and is complete up to the diameter, but a clean BMC run is not a full
  proof.

---

## Anti-patterns to refuse or flag

- **Verifying a model that doesn't match the code.** A green check on a wrong
  abstraction is worse than no check — it manufactures false confidence. Always
  tie the model back to the system in phase 6.
- **Liveness without fairness.** Produces meaningless "it stalls forever"
  counterexamples. Add the right fairness, no more.
- **Trusting a property that has never failed.** If you can't make it fail by
  breaking the model, it isn't constraining anything.
- **Atomicity set to "whole function."** Hides the exact races you're hunting.
  Step boundaries go at every shared-state interaction point.

When you reach the detailed work of any phase, read the matching reference file
before writing the spec — they carry the idioms that make the difference between
a model that checks something and one that checks the right thing.
