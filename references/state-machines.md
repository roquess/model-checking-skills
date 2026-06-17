# Extracting and abstracting the state machine

The model checker verifies *exactly* the machine you hand it. This file is the
craft of building that machine: faithful enough to mean something, small enough
to check. The target is the **smallest state machine that still exhibits the
behavior whose correctness is in question** — everything else is noise that
multiplies the state space.

## Table of contents
1. The four questions
2. Choosing the right state variables
3. Getting atomicity right (the #1 modeling bug)
4. Modeling the environment as nondeterminism
5. Worked example: a simple lock
6. Worked example: leader election sketch
7. Common abstraction moves
8. Checklist before leaving this phase

---

## 1. The four questions

Every state machine is fully defined by:

- **State variables** `V` — what varies, and is observable by the property.
- **Initial predicate** `Init` — the legal starting configurations.
- **Next-state relation** `Next` — a disjunction of *named actions*, each an
  atomic, guarded step.
- **Granularity** — what counts as one indivisible transition.

Formally the machine is `(S, S0, →)` where `S` is the set of valuations of `V`,
`S0 ⊆ S` satisfies `Init`, and `→` is `Next`. A *behavior* is a (usually
infinite) sequence `s0 → s1 → s2 → …`. The checker explores all reachable states
and all behaviors.

---

## 2. Choosing the right state variables

The art is **subtractive**. Start from everything the system tracks, then delete
any variable that cannot affect whether your property holds.

Keep a variable if:
- the property mentions it, **or**
- some action's guard reads it, **or**
- it records history the property needs ("has committed before," "current term").

Drop a variable if it's:
- a payload the logic doesn't branch on (message *contents* vs. message
  *presence*),
- a performance counter, timestamp, or log line,
- derivable from other variables (don't store what you can compute).

Replace rich types with the smallest domain that preserves branching:
- a node identity → an element of a small symmetric set `{n1, n2, n3}`,
- an unbounded counter → a bounded one, or modular, if only its comparisons
  matter,
- a queue of arbitrary values → a queue over a 2–3 element value set.

**Heuristic — "3 is usually enough."** Many concurrency bugs that exist for N
processes already appear with 3 (sometimes 2). Two is often too few (it can hide
the "third party observes a partial update" race); start at 3 and only grow if a
property is parametric in N and you suspect an N-dependent bug.

---

## 3. Getting atomicity right (the #1 modeling bug)

A transition is **atomic**: it happens entirely or not at all, and no other
process acts "inside" it. The fundamental rule:

> A step boundary must exist at every point where another process could
> interleave and **observe or mutate shared state.**

Consequences:

- `x := x + 1` on a shared `x` is **not** one step if another process can run
  between the read and the write — model it as read-then-write (two steps) to
  expose lost-update races. If the hardware/primitive makes it atomic (a
  compare-and-swap, an atomic fetch-add, a single DB transaction), then it *is*
  one step — model the reality of the primitive you're actually using.
- A function that touches shared state at three points is at least three steps,
  even if it "looks atomic" in the source.
- Purely local computation between two shared accesses can be folded into the
  adjacent shared step — local state isn't observable, so collapsing it doesn't
  hide any interleaving and it shrinks the state space.

Getting this wrong fails in both directions:
- **Too coarse** → you hide the exact race you're hunting; the checker proudly
  reports "no error" on a model that can't even express the bug.
- **Too fine** → the state space explodes and nothing finishes.

When unsure, err slightly toward *finer* and use partial-order reduction
(`references/counterexamples.md`) to claw back the cost — a finer model that's
slow is recoverable; a too-coarse model that lies is not.

---

## 4. Modeling the environment as nondeterminism

A reactive/distributed system runs against an adversarial world. If you want the
verification to mean "correct under a hostile environment," the hostility must be
*in the model as transitions*, not assumed away.

Model these explicitly as nondeterministic actions:
- **Message loss / duplication / reordering** — delivery is an action that may
  fire for any in-flight message in any order; loss is "remove without
  delivering"; duplication is "deliver but keep."
- **Process crash / restart** — a `Crash(p)` action that resets `p`'s state (or
  freezes it), plus `Recover(p)`.
- **Scheduler choice** — don't bake in an order; every ready process is an
  enabled action and the checker tries all interleavings. That's the whole point.
- **Clock / timeout** — a `Timeout(p)` action enabled nondeterministically rather
  than tied to real time.

The discipline: *the checker only finds bugs reachable by the actions you wrote.*
If the network can reorder messages in reality but your model delivers them
FIFO, you will never find reordering bugs. Conversely, if you let the environment
do something the real deployment prevents (TCP gives you FIFO per connection),
modeling reordering produces false counterexamples — so model the *actual*
guarantees, no weaker, no stronger.

---

## 5. Worked example: a simple lock (mutual exclusion)

Property to establish: at most one process is in its critical section.

- **State variables:** `pc[p]` ∈ {`idle`, `trying`, `crit`} for each process
  `p`; `lock` ∈ {`free`} ∪ ProcessIds (who holds it).
- **Init:** all `pc[p] = idle`, `lock = free`.
- **Actions** (each guarded, atomic):
  - `Request(p)`: guard `pc[p] = idle` → `pc[p] := trying`.
  - `Acquire(p)`: guard `pc[p] = trying ∧ lock = free` → `lock := p`,
    `pc[p] := crit`.
  - `Release(p)`: guard `pc[p] = crit` → `lock := free`, `pc[p] := idle`.
- **Atomicity check:** is "test `lock = free` and set `lock := p`" one step? Only
  if the real lock is a CAS / test-and-set. If it's a naive "read then write,"
  split it — and the checker will find the race where two processes both read
  `free`. Modeling it as one atomic `Acquire` *assumes* the primitive is correct;
  that's the right abstraction only if it actually is.
- **Properties:** invariant `Cardinality({p : pc[p] = crit}) ≤ 1` (safety);
  `∀p: pc[p] = trying ⇒ ◇(pc[p] = crit)` (liveness, needs weak fairness on
  `Acquire`).

Three processes is plenty to expose contention; symmetry over the process set
collapses the equivalent states.

---

## 6. Worked example: leader election sketch

The same recipe scales to a full distributed protocol:

- **State variables:** per node `term[n]`, `votedFor[n]`, `state[n]` ∈
  {`follower`, `candidate`, `leader`}; plus a message bag `msgs` (set of in-flight
  requests/votes).
- **Init:** all followers, term 0, no votes, empty `msgs`.
- **Actions:** `Timeout(n)` (become candidate, bump term, broadcast),
  `HandleVoteReq(n, m)`, `HandleVoteResp(n, m)` (become leader on majority),
  `Drop(m)`, `Duplicate(m)`. Message delivery is nondeterministic over `msgs`.
- **Atomicity:** receiving a message and updating term+vote is one step *iff* the
  handler runs to completion without another process observing an intermediate
  state (e.g. a single transaction or an uninterruptible message handler);
  otherwise split it.
- **Key safety invariant:** no two leaders in the same term —
  `∀ n1, n2: state[n1]=leader ∧ state[n2]=leader ∧ term[n1]=term[n2] ⇒ n1=n2`.
- **Liveness:** eventually some node is leader — needs fairness on `Timeout` and
  message delivery, *and* an assumption that not all messages are dropped forever
  (otherwise it's correctly impossible).

The "no two leaders per term" invariant is the canonical thing a spec-level
checker like TLA+ shines at; the implementation-level "does my actual code uphold
this under all interleavings" is what a code-level concurrency checker verifies on
the real source. Design and implementation checks are complementary, not
substitutes.

---

## 7. Common abstraction moves

- **Collapse data, keep control.** Replace a value with "present/absent" or a tag
  if the logic only branches on its category.
- **Symmetric sets.** Make interchangeable IDs a symmetry set so the checker
  quotients equivalent states automatically.
- **Bound the queue/buffer.** Cap channel depth; an overflow either can't happen
  (prove it) or is itself a property to check.
- **Over-approximate a subsystem.** Replace a complex component with a
  nondeterministic stub that can do *at least* everything the real one does. If
  the over-approximation is safe, the concrete system is safe. (If it reports a
  counterexample, check it's not a spurious one introduced by the stub.)
- **Stutter-invariance.** Allow steps that don't change observable state; needed
  so refinement and composition behave. TLA+ bakes this in via `[Next]_vars`.

---

## 8. Checklist before leaving this phase

- [ ] Listed every state variable and justified why each is needed.
- [ ] Deleted every variable the property and guards don't touch.
- [ ] Replaced unbounded/rich types with smallest finite domains.
- [ ] Written `Init` explicitly.
- [ ] Enumerated named actions with guard + effect each.
- [ ] Decided atomicity at every shared-state interaction and can defend it.
- [ ] Modeled environment misbehavior (loss/reorder/crash/timeout) as actions, to
      the exact strength the real deployment allows.
- [ ] Can state, in one sentence, why this model is faithful to the system.

Only then move to encoding (`references/tools.md`).
