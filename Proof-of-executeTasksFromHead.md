_Under Construction: I have changed to code to fix a bug and to make the proof easier, and now I am working on revising the proof to match._

[executeTasksFromHead](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1042-L1113) is possibly the trickiest method in the whole class; it is certainly the longest, and with the most internal branching. Luckily it is also essentially single-threaded. All of the `prev` and `next` links are left unchanged, so the portion of the queue that we're manipulating is essentially constant. The only thing that can happen to any of these nodes concurrently is for a `WAITING` node to transition to `CANCELLED` if a waiting thread is interrupted or times out, which is accounted for when evaluating each guard and when executing any task.

These factors suggest that this is a good place to try some more formal reasoning, which is presented on this page. See [Inner Execution Methods](Inner-Execution-Methods) for the surrounding context.

Definitions:

* *H* ≡ `head`
* *R* ≡ `runningHead`
* *L* ≡ `last` (where `last` is implicit)
* *P* ≡ `priorLast`
* *S* ≡ `startingPoint`
* *C* ≡ `curr`
* *k* ≡ `skipped` (boolean)
* ∅ ≡ `null`
* w*X* ≡ *X* is in `WAITING` state
* c*X* ≡ *X* is in `CANCELLED` state
* e*X* ≡ *X* is in `EXECUTING` state
* r*X* ≡ *X* is in `RETURNED` state
* t*X* ≡ *X* is in `THREW` state
* s*X* ≡ *X*'s guard is returning true
* u*X* ≡ *X*'s guard is returning false
* x*X* ≡ *X*'s guard is throwing
* *X* < *Y* ≡ *Y* is reachable by following one or more `next` links starting from *X*
* [*X*,*Z*] ≡ the set of all nodes *Y* such that *X* ≤ *Y* ≤ *Z*
* [*X*,*Z*) ≡ the set of all nodes *Y* such that *X* ≤ *Y* < *Z*

Rules:

1. Exactly one of w*X*, c*X*, e*X*, r*X*, and t*X* is true for any node *X* at any moment.
2. Exactly one of s*X*, u*X*, and x*X* is true for any node *X* at any moment.
2. A concurrent thread may transition any node *X* from w*X* to c*X* at any moment.
3. The current thread may transition a node *X* from w*X* to e*X*, and from there to either r*X* or t*X*, only if x*X* ∨ (s*X* ∧ ¬∃*Y*∈[*H*,*X*): w*Y* ∧ s*Y*), and then must actually execute *X*'s task if and only if s*X*.
4. Any node *X* may transition between s*X*, u*X*, and x*X* whenever any task is executed.
5. The node ordering relation stays unchanged, with:
    * *H* ≠ ∅
    * *L* ≠ ∅
    * *H* ≤ *L*
    * ¬∃*X*: *X* < *H*
    * ¬∃*X*: *L* < *X*

Preconditions:

1. ∀*X*∈[*H*,*L*]: ¬e*X*
2. *P* ≠ ∅ ⇒ *H* ≤ *P* < *L* ∧ ∀*X*∈[*H*,*P*]: ¬e*X* ∧ ¬(w*X* ∧ s*X*)

Postcondition:

1. ∀*X*∈[*H*,*L*]: ¬e*X* ∧ ¬(w*X* ∧ s*X*) _unless an Error is thrown_

Invariants:

1. *H* ≤ *R*
2. ∀*X*∈[*H*,*R*): ¬e*X* ∧ ¬w*X*
3. *H* ≤ *S*
4. ∀*X*∈[*H*,*S*): ¬e*X* ∧ ¬(w*X* ∧ s*X*)
5. (∃*X*∈[*S*,*C*): w*X*) ⇒ *k*
6. ∀*X*∈[*S*,*C*): ¬e*X* ∧ ¬(w*X* ∧ s*X*)
7. *k* ⇒ *R* < *C*

Proof:

* If any node *X* transitions from w*X* to c*X* concurrently:
    * Invariants 1 and 3 are unaffected since they don't mention node statuses.
    * Invariant 2 is unaffected because none of the nodes in the set have w*X*.
    * Invariants 4 and 6 are preserved because c*X* still satisfies the condition.
    * Invariant 5 is preserved because the antecedent either stays true or becomes false, ensuring the truth of the implication.
* *R* is initialized to *H*, and therefore [*H*,*R*) is empty, satisfying invariants 1 and 2.
* To initialize *S* inside the `while` loop:
    * The first time through the `while` loop, if *P* ≠ ∅ then *S* is initialized to the next node after *P* and *P* is set to ∅ for all subsequent times through the loop.
        * By precondition 2, *H* ≤ *P* < *L* ∧ ∀*X*∈[*H*,*P*]: ¬e*X* ∧ ¬(w*X* ∧ s*X*).
        * Therefore now *H* ≤ *P* < *S* ≤ *L*, satisfying invariant 3.
        * And [*H*,*S*) = [*H*,*P*], so ∀*X*∈[*H*,*S*): ¬e*X* ∧ ¬(w*X* ∧ s*X*), satisfying invariant 4.
    * Every subsequent time through the `while` loop, or if *P* = ∅ initially, then *S* is initialized to *R*.
        * Invariants 1 and 2 then imply invariants 3 and 4, respectively.
* At the start of the `for` loop, *k* is initialized to false, satisfying invariant 7; and *C* is initialized to *S*, so [*S*,*C*) is empty, satisfying invariants 5 and 6.
* Inside the `for` loop, we check the status of node *C*:
    * If w*C*:
        * _See below, "Handling a waiting node"._
    * If ¬w*C*:
        * If *C* = *R*, then *R* is set to the next node after *C*.
        * If *C* = *L*, that next node is null, violating invariant 1, but then we end the `for` loop and break the `while` loop, returning from the method immediately. Invariants 4 and 6, together with the fact that *C* = *L* ∧ ¬w*C*, imply the postcondition. 
        * If *C* ≠ *L*, then we will continue with the `for` loop, advancing *C* to the next node as well.
            * Invariants 3 and 4 are unaffected because only *C* and *R* are changing.
            * If *C* = *R*, so that both are advancing to the same next node *N*:
                * Invariant 1 is preserved because *R* < *N*.
                * Invariant 2 is preserved because the condition is already true for all nodes up to *R*, and the only node being added to the range [*H*,*R*) is *C*. Precondition 1, together with the fact that we're not in one of the two `beginExecuting`/`endExecuting` regions of this method, guarantees that ¬e*C*, and the branch condition here guarantees that ¬w*C*.
            * Invariant 5 is preserved because there is no new node in the range with w*X*.
            * Invariant 6 is preserved because the condition is already true for all nodes up to *C*, and the only node being added to the range [*H*,*C*) is *C* itself, for which we know that ¬e*C* ∧ ¬w*C*.
            * Invariant 7 is preserved because either *k* remains false, or *k* was true and therefore *R* < *C* before this branch, and therefore *R* stays the same while *C* advances, preserving *R* < *C*.

Handling a waiting node:

* From this point until we call `beginExecuting`, the node *C* could transition from w*C* to c*C* at any moment. If the node is cancelled, then `guard` _might_ be `null`. Therefore the `satisfied` variable really indicates c*C* ∨ s*C* rather than just s*C*.
* First, if x*C* then we catch the throwable *t* and attempt to transition to e*C* and then t*C* by calling `beginExecuting` and then immediately `endExecuting`, satisfying rule 3.
    * If *t* is an `Error` then we propagate it to the caller, satisfying the postcondition.
    * Otherwise, at this point either we successfully transitioned to t*C* or the node concurrently transitioned to c*C*, so we have x*C* ∧ (t*C* ∨ c*C*), which implies ¬e*C* ∧ ¬w*C*.
    * If *C* = *R*, then *R* is set to the next node after *C*.
    * If *C* = *L*, that next node is null, violating invariant 1, but then we end the `for` loop and break the `while` loop, returning from the method immediately. Invariants 4 and 6, together with the fact that *C* = *L* ∧ ¬w*C*, imply the postcondition. 
    * If *C* ≠ *L*, then we will continue with the `for` loop, advancing *C* to the next node as well.
        * Invariants 3 and 4 are unaffected because only *C* and *R* are changing.
        * If *C* = *R*, so that both are advancing to the same next node *N*:
            * Invariant 1 is preserved because *R* < *N*.
            * Invariant 2 is preserved because the condition is already true for all nodes up to *R*, and the only node being added to the range [*H*,*R*) is *C*, for which we know that ¬e*C* ∧ ¬w*C*.
        * Invariant 5 is preserved because there is no new node in the range with w*X*.
        * Invariant 6 is preserved because the condition is already true for all nodes up to *C*, and the only node being added to the range [*H*,*C*) is *C* itself, for which we know that ¬e*C* ∧ ¬w*C*.
        * Invariant 7 is preserved because either *k* remains false, or *k* was true and therefore *R* < *C* before this branch, and therefore *R* stays the same while *C* advances, preserving *R* < *C*.
* Next, we check `!satisified`, which means ¬(c*C* ∨ s*C*), or equivalently, ¬c*C* ∧ ¬s*C*. We also know that ¬x*C*. However, the node could transition to c*C* concurrently, so that becomes ¬s*C* ∧ ¬x*C*, which is equivalent to u*C*. We also know that ¬e*C* based on precondition 1 plus not being inside a `beginExecuting`/`endExecuting` region.
    * In this case, we set *k* to true and continue to the next node.
    * If *C* = *L* then there is no next node, and we will exit the `for` loop and then break the `while` loop, returning from the method. Invariants 4 and 6, together with the fact that *C* = *L* ∧ ¬s*C*, imply the postcondition.
    * If *C* ≠ *L* then *C* is advanced to the next node *N*.
        * Invariants 1 through 4 are unaffected because only *C* and *k* have changed.
        * Invariant 5 is satisfied because the consequent *k* is true.
        * Invariant 6 is preserved because the condition is already true for all nodes up to *C*, and the only node being added to the range [*H*,*C*) is *C* itself, for which we know that ¬e*C* ∧ ¬s*C*.
        * Invariant 7 is satisfied because *R* stays the same while *C* advances, ensuring *R* < *C*.
* At this point, we know ¬e*C* ∧ (c*C* ∨ s*C*).
* Next, if *C* = *R* then *R* is advanced to the next node after *C*.
    * If there is no next node, this is null; but in that case we are definitely returning without repeating any of the loops, because *C* = *R* ⇒ ¬*k* by invariant 7, and therefore, whether or not the task is executed, we fall off the end of the `for` loop, break the `while` loop, and return immediately (postconditions argued later).
    * Otherwise, invariant 1 is preserved because *H* ≤ *R*<sub>old</sub> < *R*<sub>new</sub>.
    * Invariant 2 is preserved because the only new node in [*H*,*R*<sub>new</sub>) is *C*, which is about to be executed (resulting in r*C* or t*C*) unless it has been cancelled (c*C*).
    * Invariants 3 through 6 are preserved because *H*, *S*, *C*, and *k* are unchanged.
    * Invariant 7 is preserved because *C* = *R*<sub>old</sub> ⇒ ¬*k* and *k* stays false.
* Finally, we arrive at executing *C*'s task. At this point, we know that (w*C* ∨ c*C*) ∧ (c*C* ∨ s*C*), or equivalently c*C* ∨ (w*C* ∧ s*C*).
    * If c*C*:
        * The execution block is passed over, and the `for` loop is continued.
        * If *C* = *L* then there is no next node and we return immediately. Invariants 4 and 6, together with the facts that *C* = *L* ∧ c*C*, imply the postcondition.
        * If *C* ≠ *L* then *C* is advanced to the next node *N*.
            * Invariants 1 through 4 are unaffected because only *C* has changed.
            * Invariant 5 is preserved because the only node added to [*S*,*C*<sub>new</sub>) is *C*<sub>old</sub> itself, for which we know ¬w*C*<sub>old</sub>.
            * Invariant 6 is preserved because the condition is already true for all nodes up to *C*, and the only node being added to the range [*H*,*C*<sub>new</sub>) is *C*<sub>old</sub> itself, for which we know that ¬e*C*<sub>old</sub> ∧ ¬w*C*<sub>old</sub>.
            * Invariant 7 is preserved because *k* and *R* are unchanged, and if *R* < *C*<sub>old</sub> then *R* < *C*<sub>old</sub> < *C*<sub>new</sub>.
    * If w*C*:
        * The `beginExecuting` call succeeds in transitioning from w*C* to e*C*.
        * We know that s*C*. We must also demonstrate that ¬∃*Y*∈[*H*,*C*): w*Y* ∧ s*Y* in order to obey rule 3. Invariants 4 and 6 together show that ∀*X*∈[*H*,*C*): ¬e*X* ∧ ¬(w*X* ∧ s*X*). This implies ∀*X*∈[*H*,*C*): ¬(w*X* ∧ s*X*), which is equivalent to ¬∃*Y*∈[*H*,*C*): w*Y* ∧ s*Y*.
        * We then proceed to execute *C*'s task and call `endExecuting` with the result. If the task throws an Error, we propagate it to the caller, satisfying the postcondition. Otherwise, we now know that r*C* ∨ t*C*.
        * At this point, according to rule 4, all nodes' guard conditions may have changed, so we don't know whether any given node *X* has s*X*, u*X*, or x*X*.
        * Then there are three branches:
            * If *k*:
                * We restart the `while` loop.
                * Invariants 1 and 2 are unaffected because *H* and *R* and unchanged.
                * Invariants 4 through 7 are irrelevant because *S*, *C*, and *k* go out of scope and get reinitialized.
            * If ¬*k*:
                * By invariant 5, ∀*X*∈[*S*,*C*): ¬w*X*. Together with precondition 1, invariant 1, invariant 4, the fact that we're not in one of the `beginExecuting`/`endExecuting` regions, this implies that invariant 4 is preserved. _TODO: Not quite, need to have an invariant about [R,S). See [#4](https://github.com/jsampson/guarded-executor/issues/4)._
                * If *C* = *L*, we exit the `for` loop, break the `while` loop, and return to the caller immediately. Invariants 4 and 6, together with the fact that *C* = *L* ∧ (r*C* ∨ t*C*), imply the postcondition.
                * If *C* ≠ *L*, we continue the `for` loop, advancing *C* to the next node.
                    * Invariants 1 through 4 are preserved since only *C* is changing.
                    * Invariants 5 and 6 are preserved because the only new node in [*S*,*C*) is *C* itself, which has r*C* ∨ t*C*.
                    * Invariant 7 is preserved because *R* is unchanged and *C* is moving forward.

Loop termination conditions:

* The `for` loop always terminates, because it starts at *S* and cannot go beyond *L*.
* Termination of the `while` loop is proven by considering the number of waiting nodes in [*H*,*L*] to be a strictly decreasing loop variant. Since the loop ends with a `break`, the only way that it repeats is by the `continue` statement that appears immediately after executing a node's task. The node is definitely known to have been waiting before being executed, and no longer waiting at the point of the `continue`. There is no way for a node to have been added in the waiting state, so the number of waiting nodes always decreases, and can never go below zero.

<table>
<tr>
<td>

```
Node runningHead = head;
Node curr = priorLast != null ? priorLast.next : head;

while (true) {
  final Node next = curr.next;
  if (curr.status == WAITING) {
    final BooleanSupplier guard = curr.guard;
    final boolean satisfied;
    try {
      satisfied = (guard == null || guard.getAsBoolean());
    } catch (Throwable t) {
      if (beginExecuting(curr)) {
        endExecuting(curr, null, t);
      }
      if (t instanceof Error) {
        throw t;
      } else {
        if (next == null) {
          return;
        } else if (curr == runningHead) {
          curr = next;
          runningHead = next;
          continue;
        } else {
          curr = next;
          continue;
        }
      }
    }
    if (!satisfied) {
      if (next == null) {
        return;
      } else {
        curr = next;
        continue;
      }
    }
    if (beginExecuting(curr)) {
      Object returned = null;
      Throwable thrown = null;
      try {
        returned = curr.execute();
      } catch (Throwable t) {
        thrown = t;
        if (t instanceof Error) {
          throw t;
        }
      } finally {
        endExecuting(curr, returned, thrown);
      }
      if (curr != runningHead) {
        curr = runningHead;
        continue;
      }
    }
  }
  if (next == null) {
    return;
  } else if (curr == runningHead) {
    curr = next;
    runningHead = next;
    continue;
  } else {
    curr = next;
    continue;
  }
}
```

</td>
<td>

_TODO_

</td>
</tr>
</table>
