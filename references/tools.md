# Tools: selection and encoding idioms

This file maps problem shapes to checkers and gives the minimal encoding idiom
for each, with extra depth on the two most broadly useful approaches: a
**spec-level** checker (TLA+) for verifying a *design*, and a **code-level**
concurrency checker for verifying an *implementation*. Read the section for the
tool you've chosen; skim the selection table first.

## Table of contents
1. Selection table
2. TLA+ / TLC / Apalache
3. SPIN / Promela
4. NuSMV / nuXmv
5. Alloy
6. Code-level concurrency checkers (Concuerror and peers)
7. The design-then-implementation pairing

---

## 1. Selection table

| Tool | Sweet spot | Logic | Method | When to pick |
|---|---|---|---|---|
| **TLA+ / TLC** | Distributed algorithms, protocol *design* | TLA (math + temporal) | explicit-state | Default for "is this algorithm correct." |
| **Apalache** | Same, but larger / parametric / inductive proofs | TLA subset | symbolic (SMT) | TLC too slow, or you want inductive-invariant checking. |
| **SPIN / Promela** | Concurrent software, channels, processes | LTL | explicit, POR | Process+channel model, need fast safety+liveness. |
| **NuSMV / nuXmv** | Synchronous / hardware-style FSMs | CTL + LTL | symbolic (BDD/SAT) | Finite control logic; want CTL reachability/possibility. |
| **Alloy** | Structural / relational, bounded configs | relational + (Alloy 6) temporal | SAT (bounded) | Data-model invariants, "any instance ≤ N violating this?" |
| **Code-level checkers** | *Actual* code concurrency (Concuerror, JPF, Loom…) | — (runs the code) | stateless, DPOR | Find races/deadlocks in real code, no separate model. |

Rule of thumb: **spec-level checker for the design, code-level checker for the
implementation.** Use NuSMV when the problem is naturally a synchronous
circuit/controller, SPIN when it's naturally processes-and-messages, Alloy when
it's "find a bad configuration" rather than "find a bad execution."

---

## 2. TLA+ / TLC / Apalache

TLA+ describes a system as `Init ∧ [][Next]_vars ∧ Fairness`. You write a
high-level math spec; **TLC** explicitly enumerates reachable states; **Apalache**
checks symbolically via SMT (better for large/parametric models and inductive
invariants). Author specs in the VS Code TLA+ extension or the Toolbox.

**Skeleton:**
```tla
---- MODULE Lock ----
EXTENDS Naturals, FiniteSets
CONSTANTS Procs
VARIABLES pc, lock
vars == <<pc, lock>>

TypeOK == /\ pc \in [Procs -> {"idle","trying","crit"}]
          /\ lock \in (Procs \cup {"free"})

Init == /\ pc = [p \in Procs |-> "idle"]
        /\ lock = "free"

Request(p) == /\ pc[p] = "idle"
              /\ pc' = [pc EXCEPT ![p] = "trying"]
              /\ UNCHANGED lock

Acquire(p) == /\ pc[p] = "trying" /\ lock = "free"
              /\ lock' = p
              /\ pc' = [pc EXCEPT ![p] = "crit"]

Release(p) == /\ pc[p] = "crit"
              /\ lock' = "free"
              /\ pc' = [pc EXCEPT ![p] = "idle"]

Next == \E p \in Procs : Request(p) \/ Acquire(p) \/ Release(p)

Spec == Init /\ [][Next]_vars /\ \A p \in Procs : WF_vars(Acquire(p))

MutualExclusion == Cardinality({p \in Procs : pc[p] = "crit"}) <= 1
Liveness == \A p \in Procs : (pc[p] = "trying") ~> (pc[p] = "crit")
====
```

**Running:** In the model/`.cfg`, set `CONSTANTS Procs = {n1, n2, n3}`, declare
`INVARIANT TypeOK`, `INVARIANT MutualExclusion`, `PROPERTY Liveness`, and a
`SYMMETRY` set over `Procs` (`Perms(Procs)`) to collapse equivalent states.

**Idioms:**
- State a `TypeOK` invariant always; it catches malformed models instantly.
- `[Next]_vars` allows stuttering — essential for refinement and async modeling.
- `~>` (leads-to) is the response pattern `[](p -> <>q)`.
- Model messages as a set/bag; deliver via `\E m \in msgs`.
- `WF_vars`/`SF_vars` add fairness; conjoin to `Spec`, never to `Next`.
- For large models, switch to **Apalache** and supply an **inductive invariant**
  (`Init => Inv`, `Inv /\ Next => Inv'`) for an unbounded proof rather than a
  bounded enumeration.

**State-space control:** `SYMMETRY`, `VIEW` (project away irrelevant detail),
`CONSTRAINT` (bound counters), and small `CONSTANTS`. TLC parallelizes across
cores.

---

## 3. SPIN / Promela

Promela models asynchronous processes (`proctype`) communicating over channels
(`chan`); SPIN checks LTL safety and liveness with strong **partial-order
reduction**, which is why it scales so well on message-passing models.

**Skeleton:**
```promela
mtype = { req, ack };
chan c = [1] of { mtype };
bool inCrit[3];

active [3] proctype P() {
  do
  :: c!req ->
     c?ack;
     inCrit[_pid] = true;
     /* critical section */
     inCrit[_pid] = false
  od
}

ltl mutex { [] (inCrit[0] + inCrit[1] + inCrit[2] <= 1) }
```

**Idioms:**
- `atomic { ... }` / `d_step { ... }` set granularity — use deliberately; over-use
  hides interleavings (see atomicity in `state-machines.md`).
- Channel `[0]` = rendezvous (synchronous); `[n]` = buffered (asynchronous).
- `assert(cond)` for inline safety; `ltl` blocks for temporal properties.
- `-DSAFETY` for safety-only (faster); run with weak-fairness flag for liveness.
- `never` claims encode the negated property (SPIN generates these from LTL).
- Use `-bfs` for shortest counterexamples; default DFS for depth.

SPIN's POR is automatic and is the main reason to choose it over hand-rolled
interleaving in TLA+ for software-flavored models.

---

## 4. NuSMV / nuXmv

For synchronous, finite-state control logic (think hardware or a tight
controller). Symbolic (BDD) and bounded (SAT) engines; checks **both CTL and
LTL**, so it's the tool when you need branching-time `EF`/`AG EF` (reachability,
recoverability).

**Skeleton:**
```smv
MODULE main
VAR
  state : {idle, busy, done};
ASSIGN
  init(state) := idle;
  next(state) := case
    state = idle : {idle, busy};
    state = busy : done;
    state = done : idle;
  esac;

CTLSPEC AG (state = busy -> AF state = done)
CTLSPEC AG EF state = idle      -- always able to return to idle
LTLSPEC G (state = busy -> F state = done)
FAIRNESS running
```

**Idioms:**
- Synchronous by default (all variables update together); model asynchrony with
  an explicit scheduler variable.
- `FAIRNESS`/`JUSTICE` constraints restrict checked paths for liveness.
- nuXmv adds infinite-state (SMT-based IC3/k-induction) for unbounded domains.
- BDD engine for thorough proofs; bounded (`-bmc`) for fast shallow-bug hunting.

---

## 5. Alloy

Alloy finds **structural** counterexamples by SAT-solving over bounded universes:
"is there any instance, with up to N atoms per type, violating this constraint?"
Excellent for data models, schemas, and invariants on relations; Alloy 6 adds
temporal operators for dynamic/behavioral checks.

**Skeleton:**
```alloy
sig Node { succ : one Node }
// every node can reach every node (ring/connectedness)
assert Connected { all a, b : Node | b in a.^succ }
check Connected for 5
```

**Idioms:**
- `check` looks for a counterexample up to a scope; `run` looks for an example.
- `^` transitive closure, `*` reflexive-transitive — relational reasoning is
  Alloy's superpower.
- The **small-scope hypothesis**: most bugs show up in small instances, so a
  clean `check ... for 5` is strong evidence (not a proof).
- For temporal behavior use Alloy 6's `always`/`eventually`/`after` over a
  `var`-marked state.

Pick Alloy when the question is "does any *configuration* break this," not "does
any *execution* break this" — though Alloy 6 narrows that gap.

---

## 6. Code-level concurrency checkers (Concuerror and peers)

A distinct and high-value class: tools that **run your actual code** and
systematically explore its process/thread interleavings to find deadlocks, races,
crashes, and assertion failures — *no separate model to write or keep in sync*.
Most use dynamic partial-order reduction (DPOR) to prune redundant schedules.
They verify the **implementation**, catching bugs a design-level model assumes
away (atomicity violations, missed-signal deadlocks, lock-ordering races).

Representative tools by ecosystem:
- **Concuerror** — Erlang/Elixir (BEAM processes and message passing).
- **Java Pathfinder (JPF)** — JVM bytecode; explores thread schedules.
- **CHESS / Coyote** — .NET concurrency.
- **Loom**, **shuttle** — Rust concurrency testing.
- **rr** + stress tooling, or **tsan** (lighter, dynamic) — C/C++ and Go.

**General workflow (Concuerror shown as a concrete example):**
1. Write a small test entry point that starts the processes/threads and exercises
   the scenario. Keep it tiny — a few processes, a few messages; the tool explores
   *all* their interleavings, so cost grows fast.
2. Add assertions for the safety property inside the test.
3. Run the checker, e.g.:
```bash
concuerror -m my_test_module -t my_test \
  --after_timeout 1000 \
  --treat_as_normal shutdown \
  --print_depth 50
```
4. On a violation the tool prints the **interleaving** — the exact schedule of
   steps that triggers it — a concrete, replayable counterexample.

**Idioms / gotchas (general, with Concuerror specifics noted):**
- Keep the scenario tiny: exhaustiveness is per-interleaving, so 3 processes and a
  couple of messages is the right size; large tests blow up combinatorially.
- Make timeouts deterministic so the tool knows they can fire (Concuerror:
  `--after_timeout N`).
- Whitelist expected exit/termination reasons so they aren't flagged as crashes
  (Concuerror: `--treat_as_normal`).
- These tools explore *scheduling* nondeterminism (which process runs next,
  message/delivery order) — exactly the dimension where real concurrency bugs
  hide — but do **not** answer design-level questions about an abstract protocol.
  Use them with, not instead of, a spec-level checker.

---

## 7. The design-then-implementation pairing

For a concurrent or distributed system, the strongest practical pipeline combines
two levels of checking:

1. **Spec-level checker (e.g. TLA+/TLC, SPIN)** on the *design* — prove the
   algorithm's safety and liveness over an adversarial environment with crashes
   and message reordering. This catches conceptual flaws (split-brain, lost
   commits, two leaders) before any code exists.
2. **Code-level checker (e.g. Concuerror, Java Pathfinder, Loom)** on the
   *implementation* — run the real modules under all interleavings to catch
   coding-level races the abstract model assumed away (atomicity violations,
   missed-signal deadlocks, lock-ordering bugs, supervisor/restart races).

The design check tells you the algorithm is right; the implementation check tells
you the code faithfully implements it. **Property-based testing** (QuickCheck,
PropEr, Hypothesis) sits alongside for the sequential, data-rich logic that
neither model checker targets well. Together they cover design, concurrency, and
data — a realistic, language-agnostic verification story for any nontrivial
concurrent system.
