# Temporal logic, properties, and fairness

Properties are *what* you check; this file is how to state them correctly. The
single most useful classification is **safety vs. liveness**, because they are
counterexampled differently and only liveness needs fairness.

## Table of contents
1. Safety vs. liveness
2. LTL operators and idioms
3. CTL and the branching/linear distinction
4. Invariants — your primary workhorse
5. Liveness and why it needs fairness
6. Weak vs. strong fairness
7. Common property patterns
8. Pitfalls

---

## 1. Safety vs. liveness

- **Safety — "nothing bad ever happens."** A violation is witnessed by a *finite*
  prefix of a behavior: once the bad state is reached, no continuation saves it.
  Mutual exclusion, type-correctness, "the log never forks," "x never exceeds N."
  Checked by reachability — does any reachable state violate the invariant.

- **Liveness — "something good eventually happens."** A violation requires an
  *infinite* behavior: the good thing never occurs along an entire infinite run.
  Termination, eventual response, eventual leader. Checked by cycle detection —
  is there a reachable cycle on which the good thing is forever postponed.

Every property decomposes into a safety part and a liveness part
(Alpern–Schneider). Practically: state your invariants first (safety), get them
green, *then* add liveness. The bulk of real defects are safety violations, and
they're cheaper to check.

A counterexample's *shape* tells you which kind you broke: a finite trace to a
bad state = safety; a **lasso** (finite stem + repeating cycle) = liveness.

---

## 2. LTL operators and idioms

Linear Temporal Logic reasons over a single behavior (a sequence of states).
Core operators (text forms vary by tool):

- `X p` / `○p` — *next*: p holds in the next state.
- `G p` / `□p` / `[]p` — *globally / always*: p in every state from here on.
- `F p` / `◇p` / `<>p` — *eventually*: p in some state from here on.
- `p U q` — *until*: q eventually holds and p holds until then.
- `p W q` — *weak until*: p holds until q, but q need not ever happen.

Idioms you'll reuse constantly:

- **Invariant:** `[] good`.
- **Eventually settles:** `<> good`.
- **Response / request-eventually-served:** `[](request -> <> response)`.
- **Precedence ("no q before p"):** `(!q) W p`.
- **Stability ("once true, stays true"):** `[](p -> [] p)`.
- **Infinitely often:** `[] <> p`. **Eventually always:** `<> [] p`.

`[]<>p` (p happens infinitely often) and `<>[]p` (p eventually holds forever) are
the two canonical liveness shapes and also exactly how fairness is expressed.

---

## 3. CTL and the branching/linear distinction

LTL talks about *each* behavior; **CTL** (Computation Tree Logic) talks about the
*tree* of behaviors, quantifying over branches with `A` (all paths) / `E` (some
path) paired with a temporal operator:

- `AG p` — on all paths, always p (the CTL invariant).
- `EF p` — some path eventually reaches p ("p is reachable").
- `AF p` — on all paths, eventually p.
- `EG p` — some path where p holds forever.
- `AG (EF reset)` — "from every reachable state, it's always *possible* to get
  back to reset" — a reachability/recoverability property LTL cannot express.

LTL and CTL are incomparable: LTL can't say "p is reachable" (`EF`), CTL can't
express some fairness-conditioned liveness cleanly. NuSMV supports both; TLA+ and
SPIN are linear-time (LTL-style). Use CTL when you genuinely need the
branching/possibility flavor (e.g. "no deadlock = from every state some action is
possible," `AG EX true`); otherwise LTL/temporal-TLA is usually more natural for
protocols.

---

## 4. Invariants — your primary workhorse

An invariant is a state predicate that must hold in **every reachable state**.
They give the most value per line because they're cheap to check (pure
reachability, no fairness) and pinpoint bugs precisely. Write many.

Three tiers, write all three:

1. **Type invariant.** Every variable stays in its declared domain
   (`term ∈ Nat`, `pc[p] ∈ {idle, trying, crit}`). Catches modeling errors fast —
   if this fails, your model is malformed, not your system.
2. **Core safety invariants.** The actual correctness conditions (mutual
   exclusion, "no two leaders per term," "committed entries never change").
3. **Inductive invariants.** Stronger predicates that are *preserved by every
   action* and imply the core invariant. These are what symbolic tools (Apalache)
   and proofs need: TLC checks an invariant over reachable states; an inductive
   invariant `I` satisfies `Init ⇒ I` and `I ∧ Next ⇒ I'`, letting you prove
   correctness without enumerating states. Finding the inductive strengthening is
   the hard, valuable part of a real proof.

If a core invariant fails, the counterexample is a trace to the first bad state —
read it backward to find the action that broke it.

---

## 5. Liveness and why it needs fairness

A liveness property like `<> leaderElected` is violated by *any* behavior where
nothing useful ever happens — including the behavior "the system idles forever,"
which every model permits because doing nothing (stuttering) is always allowed.
So a naive liveness check **always** fails with the counterexample "no process
ever takes a step."

To make liveness meaningful you must *rule out* the unfair behaviors where an
enabled action is starved forever. That's fairness. Without it, liveness checking
is noise.

---

## 6. Weak vs. strong fairness

- **Weak fairness (WF) on action A:** if A is *continuously* enabled from some
  point on, A eventually fires. Equivalent to `<>[] enabled(A) -> []<> taken(A)`.
  Use for actions that, once ready, stay ready (a process that can always make
  progress will).
- **Strong fairness (SF) on action A:** if A is enabled *infinitely often* (even
  if it flickers off in between), A eventually fires. `[]<> enabled(A) -> []<>
  taken(A)`. Use when an action's enabledness comes and goes — e.g. a process
  that's only sometimes schedulable but is offered the chance repeatedly.

Choosing fairness is a *modeling claim about the real system*:

- Add the **weakest** fairness that the implementation actually guarantees.
  A real fair scheduler gives WF to every ready process; a lock that can be
  repeatedly contended may need SF to guarantee a waiter eventually wins.
- **Too little fairness** → spurious liveness counterexamples (the model starves
  something the real system wouldn't).
- **Too much fairness** → you assume away real starvation bugs the system has.
  If you're *hunting* starvation, add fairness sparingly and let the bug surface.

In TLA+ this is `WF_vars(A)` / `SF_vars(A)` conjoined to the spec. In SPIN,
weak fairness is a checker flag; strong fairness you encode. In NuSMV, fairness
constraints (`FAIRNESS`/`JUSTICE`) restrict the checked paths.

---

## 7. Common property patterns

| Intent | Pattern (LTL-ish) | Kind |
|---|---|---|
| Mutual exclusion | `[] (#inCrit ≤ 1)` | safety |
| No deadlock | every reachable state has an enabled action | safety |
| Type-correct | `[] TypeOK` | safety |
| Eventual response | `[](req -> <> resp)` | liveness |
| Eventual termination | `<> done` | liveness |
| No starvation | `[](waiting_p -> <> served_p)` | liveness |
| Stays decided | `[](decided -> [] decided)` | safety |
| Recoverable | `AG EF reset` (CTL) | branching |
| Ordering | `(!b) W a` (no b before a) | safety |

---

## 8. Pitfalls

- **Stating a liveness property and forgetting fairness** → guaranteed bogus
  counterexample. First reflex when liveness "fails immediately": did I add
  fairness?
- **A property that passes on the first try and can never fail.** Break the model
  deliberately; if the property stays green, it constrains nothing — it's
  mis-stated (often a vacuously-true implication: `[](false -> anything)`).
- **Confusing `[]<>p` with `<>[]p`.** "Infinitely often" ≠ "eventually forever."
  A blinking light satisfies the first, not the second.
- **Using `X` (next) in distributed/asynchronous models.** Asynchronous systems
  stutter; `X` is usually not stutter-invariant and gives brittle specs. Prefer
  `U`/`F`/`G`. TLA+ deliberately discourages `X` for this reason.
- **Over-strong invariants stated as core properties.** If you want an inductive
  invariant, label it as such and check induction; don't be surprised when an
  over-tight predicate fails on a perfectly correct reachable state.
