*Under Construction: This has been refactored into three methods, so it is no longer the longest or trickiest method in the class. Updated documentation coming soon.*

[executeTasksFromHead](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1042-L1103) is possibly the trickiest method in the whole class; it is certainly the longest, and with the most internal branching. Luckily it is also essentially single-threaded. All of the `prev` and `next` links are left unchanged, so the portion of the queue that we're manipulating is essentially constant. The only thing that can happen to any of these nodes concurrently is for a `WAITING` node to transition to `CANCELLED` if a waiting thread is interrupted or times out, which is accounted for when evaluating each guard and when executing any task.

These factors suggest that this is a good place to try some more formal reasoning, which is presented on this page. See [Inner Execution Methods](Inner-Execution-Methods) for the surrounding context.

Definitions:

* *H* ≡ `head`
* *R* ≡ `runningHead`
* *L* ≡ `last` (where `last` is implicit&mdash;it is determined in the caller but not actually passed in)
* *P* ≡ `priorLast`
* *C* ≡ `curr`
* *N* ≡ `next`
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
2. *P* ≠ ∅ ⇒ *H* ≤ *P* < *L*
3. *P* ≠ ∅ ⇒ ∀*X*∈[*H*,*P*]: ¬(w*X* ∧ s*X*)

Postconditions:

1. ∀*X*∈[*H*,*L*]: ¬e*X*
2. ∀*X*∈[*H*,*L*]: ¬(w*X* ∧ s*X*) _unless an Error is thrown_

Invariants:

1. *H* ≤ *R* ≤ *C* ≤ *L*
2. ∀*X*∈[*H*,*R*): ¬w*X*
3. ∀*X*∈[*H*,*C*): ¬(w*X* ∧ s*X*) _except immediately after executing a task_
4. ∀*X*∈[*H*,*L*]: ¬e*X* _on entry to the loop and every `continue`_

Proof:

<table><tr><td>

```java
Node runningHead = head;
Node curr = priorLast != null
    ? priorLast.next : head;
```

</td><td>

Invariant 2 is satisfied because [*H*,*R*) is empty.

Invariant 4 is implied by precondition 1.

If P = ∅:

* Invariant 1 is satisfied because H = R = C ≤ L by rule 5.
* Invariant 3 is satisfied because [*H*,*C*) is empty.

If P ≠ ∅:

* Invariant 1 is satisfied because H = R ≤ C < L by precondition 2.
* Invariant 3 is satisfied because [*H*,*C*) = [*H*,*P*] and therefore invariant 3 is equivalent to precondition 3.

Thereafter, if any node *X* transitions from w*X* to c*X* concurrently at any time:

* Invariant 1 is unaffected since it doesn't mention node statuses.
* Invariants 2, 3, and 4 are preserved because c*X* still satisfies the universally quantified condition.

</td></tr><tr><td>

```java
while (true) {
```

</td><td>

This is not an infinite loop, because every branch has an explicit `return` or `continue`. Loop termination is proven by considering the pair ⟨*W*,*D*⟩ to be strictly decreasing, where *W* is the number of waiting nodes in [*H*,*L*] and *D* is the distance, following `next` links, from *C* to *L*. Any count of nodes is necessarily non-negative, so *W* ≥ 0, and we know that *C* ≤ *L* by invariant 1, so *D* ≥ 0 as well. Every `continue` must guarantee either that *W* has decreased or that *D* has decreased while *W* has stayed the same.

</td></tr><tr><td>

```java
  final Node next = curr.next;
```

</td><td>

If *C* = *L*, then *N* = ∅ by rule 5. Otherwise, *C* < *L* by invariant 1, and therefore *C* < *N* ≤ *L*.

</td></tr><tr><td>

```java
  if (curr.status == WAITING) {
```

</td><td>

For the rest of this branch, until `beginExecuting` is called, we know that w*C* ∨ c*C* due to the possibility of concurrent cancellation by rule 3.

</td></tr><tr><td>

```java
    final BooleanSupplier guard = curr.guard;
    final boolean satisfied;
    try {
      satisfied = (guard == null
          || guard.getAsBoolean());
```

</td><td>

The read of `guard` here is racy; it could see `null` if this node actually has no guard **or** if it gets cancelled right now. Therefore `satisfied` actually means s*C* ∨ c*C*.

</td></tr><tr><td>

```java
    } catch (Throwable t) {
      if (beginExecuting(curr)) {
        endExecuting(curr, null, t);
      }
```

</td><td>

Here we catch anything that was thrown by `guard.getAsBoolean()`, indicating x*C*.

If `beginExecuting` returns `true`, then we know that we have transitioned from w*C* to e*C*, in which case we then immediately transition to t*C* by calling `endExecuting`, satisfying rule 4.

If `beginExecuting` returns `false`, then we know that c*C* (as allowed by rule 3).

Therefore, at this point we definitely know that x*C* ∧ (t*C* ∨ c*C*).

</td></tr><tr><td>

```java
      if (t instanceof Error) {
        throw t;
```

</td><td>

Errors should always be propagated to the caller (whereas for exceptions we're satisfied that they have been communicated to the thread that owns the guard that threw). This trivially satisfies postcondition 2. Postcondition 1 is satisfied because invariant 1 still holds for all nodes other than *C*, and we know that t*C* ∨ c*C* and therefore ¬e*C*.

</td></tr><tr><td>

```java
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
```

</td><td>

We're not propagating the throwable to the caller, so we need to continue with the next node.

If *N* = ∅, such that *C* = *L*, we return immediately:

* Postcondition 1 is satisfied because invariant 1 still holds for all nodes other than *C*, and we know that t*C* ∨ c*C* and therefore ¬e*C*. 
* Postcondition 2 is satisfied because invariant 3 establishes the same condition for all nodes in [*H*,*C*); the condition holds for *C* because t*C* ∨ c*C*, which implies ¬w*C*; and therefore the condition holds for all nodes in [*H*,*C*], which is the same as [*H*,*L*].

If *N* ≠ ∅ ∧ *C* = *R*, then we know that *H* ≤ *R*<sub>old</sub> = *C*<sub>old</sub> < *N* ≤ *L* by invariant 1. We then advance both *C* and *R* together:

* Invariant 1 is preserved because now *H* < *R*<sub>new</sub> = *C*<sub>new</sub> = *N* ≤ *L*.
* Invariants 2 and 3 are preserved because the condition was true for all nodes in [*H*,*R*<sub>old</sub>), which is equivalent to [*H*,*C*<sub>old</sub>); the only additional node in [*H*,*R*<sub>new</sub>) and [*H*,*C*<sub>new</sub>) is *C*<sub>old</sub> itself, and we know that t*C*<sub>old</sub> ∨ c*C*<sub>old</sub>, which implies ¬w*C*<sub>old</sub>.
* Invariant 4 is preserved because it still applies to all nodes other than *C*<sub>old</sub>, and we know that t*C*<sub>old</sub> ∨ c*C*<sub>old</sub>, which implies ¬e*C*<sub>old</sub>.

Finally, if *N* ≠ ∅ ∧ *C* ≠ *R* then we know that *H* ≤ *R* < *C*<sub>old</sub> < *N* ≤ *L* by invariant 1. We then advance *C* by itself:

* Invariant 1 is preserved because now *H* ≤ *R* < *C*<sub>new</sub> = *N* ≤ *L*.
* Invariant 2 is preserved because *R* has not changed and *C*<sub>old</sub> ∉ [*H*,*R*).
* Invariant 3 is preserved because the condition was true for all nodes in [*H*,*C*<sub>old</sub>); the only additional node in [*H*,*C*<sub>new</sub>) is *C*<sub>old</sub> itself, and we know that t*C*<sub>old</sub> ∨ c*C*<sub>old</sub>, which implies ¬w*C*<sub>old</sub>.
* Invariant 4 is preserved because it still applies to all nodes other than *C*<sub>old</sub>, and we know that t*C*<sub>old</sub> ∨ c*C*<sub>old</sub>, which implies ¬e*C*<sub>old</sub>.

</td></tr><tr><td>

```java
    if (!satisfied) {
      if (next == null) {
        return;
      } else {
        curr = next;
        continue;
      }
    }
```

</td><td>

Recall that `satisfied` means that c*C* ∨ s*C*, so `!satisfied` means ¬c*C* ∧ ¬s*C*. However, c*C* could become true at any moment by rule 3, so at this point we really know c*C* ∨ ¬s*C*. If ¬c*C*, then we must still have w*C* according to the enclosing `if`, so we have c*C* ∨ (w*C* ∧ ¬s*C*).

Now, if *N* = ∅, such that *C* = *L*, we return immediately:

* Postcondition 1 is satisfied because invariant 1 still holds for all nodes other than *C*, and we know that c*C* ∨ (w*C* ∧ ¬s*C*) and therefore ¬e*C*. 
* Postcondition 2 is satisfied because invariant 3 establishes the same condition for all nodes in [*H*,*C*); the condition holds for *C* because c*C* ∨ (w*C* ∧ ¬s*C*), which implies ¬(w*C* ∧ s*C*); and therefore the condition holds for all nodes in [*H*,*C*], which is the same as [*H*,*L*].

Otherwise, if *N* ≠ ∅ then we know that *H* ≤ *R* ≤ *C*<sub>old</sub> < *N* ≤ *L* by invariant 1. We then advance *C* by itself:

* Invariant 1 is preserved because now *H* ≤ *R* < *C*<sub>new</sub> = *N* ≤ *L*.
* Invariant 2 is preserved because *R* has not changed and *C*<sub>old</sub> ∉ [*H*,*R*).
* Invariant 3 is preserved because the condition was true for all nodes in [*H*,*C*<sub>old</sub>); the only additional node in [*H*,*C*<sub>new</sub>) is *C*<sub>old</sub> itself, and we know that c*C*<sub>old</sub> ∨ (w*C*<sub>old</sub> ∧ ¬s*C*<sub>old</sub>), which implies ¬(w*C*<sub>old</sub> ∧ s*C*<sub>old</sub>)</sub>.
* Invariant 4 is preserved because it still applies to all nodes other than *C*<sub>old</sub>, and we know that c*C*<sub>old</sub> ∨ (w*C*<sub>old</sub> ∧ ¬s*C*<sub>old</sub>), which implies ¬e*C*<sub>old</sub>.

</td></tr><tr><td>

```java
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
```

</td><td>

Now, we know that `satisfied` is true, and therefore c*C* ∨ s*C*. If ¬c*C*, then we must still have w*C* according to the enclosing `if`, so we have c*C* ∨ (w*C* ∧ s*C*). If c*C*, then `beginExecuting(curr)` returns `false` and we skip this block. Otherwise, we transition from w*C* to e*C* and proceed to execute the task. We include `endExecuting` in a `finally` block to ensure that the transition to r*C* or t*C* is guaranteed once we have e*C*.

As distinct from the read of `guard` above, the read of `taskOrResult` in `curr.execute()` cannot see `null` because it can only get cleared concurrently by cancelling the node, but `beginExecuting` prevents that.

Rule 4 requires that s*C* ∧ ¬∃*Y*∈[*H*,*C*): w*Y* ∧ s*Y*. Since `beginExecuting` returned `true`, we know that ¬c*C* and therefore w*C* ∧ s*C*. Invariant 3 is equivalent the second part of the condition.

If the task throws an Error then we propagate it to the caller, trivially satisfying postcondition 2. Postcondition 1 is satisfied because invariant 1 still holds for all nodes other than *C*, and we know that the `finally` will ensure t*C* and therefore ¬e*C*.

Having executed *C*'s task, if *C* ≠ *R*, and therefore *H* ≤ *R* < *C* ≤ *L* by invariant 1, then there may be some earlier node that is still waiting, and was unsatisfied before, but may be satisfied now that this task has been run, so we have to go back and reevaluate it; otherwise invariant 3 would be violated. By setting *C* = *R*, invariant 3 is restored by invariant 2 because [*H*,*C*<sub>new</sub>) = [*H*,*R*) and ¬w*X* implies ¬(w*X* ∧ s*X*), and invariant 1 is satisfied because now *H* ≤ *R* = *C* ≤ *L*.

If *C* = *R* already, then invariant 3 is preserved by the same reason, and invariant 1 is unaffected.

In either case, invariant 2 is unaffected and invariant 4 is preserved because r*C* ∨ t*C* and therefore ¬e*C*.

</td></tr><tr><td>

```java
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

</td><td>

Finally, having fully contemplated the current node, we continue to the next. In the following, *C*<sub>old</sub> is the node from the loop just completed, and *C*<sub>new</sub> is the node for the next loop. We know that ¬w*C*<sub>old</sub> ∧ ¬e*C*<sub>old</sub> because one of the following must have happened:

* The original check at the start of the loop directly determined that ¬w*C*<sub>old</sub>;
* The task was successfully executed, so we know that r*C*<sub>old</sub> ∨ t*C*<sub>old</sub>; or
* The node was concurrently cancelled, such that c*C*<sub>old</sub>.

If *N* = ∅, then we know that *C*<sub>old</sub> = *L* and return:

* Postcondition 1 is satisfied because it is equivalent to invariant 4, which still applies to all nodes other than *C*<sub>old</sub>, and we know that ¬e*C*<sub>old</sub>.
* Postcondition 2 is satisfied because it is equivalent to invariant 3 for all nodes except *C*<sub>old</sub> itself, and we know that ¬w*C*<sub>old</sub>.

If *N* ≠ ∅ ∧ *C* = *R*, then we know that *H* ≤ *R*<sub>old</sub> = *C*<sub>old</sub> < *N* ≤ *L* by invariant 1. We then advance both *C* and *R* together:

* Invariant 1 is preserved because now *H* < *R*<sub>new</sub> = *C*<sub>new</sub> = *N* ≤ *L*.
* Invariants 2 and 3 are preserved because the condition was true for all nodes in [*H*,*R*<sub>old</sub>), which is equivalent to [*H*,*C*<sub>old</sub>); the only additional node in [*H*,*R*<sub>new</sub>) and [*H*,*C*<sub>new</sub>) is *C*<sub>old</sub> itself, and we know that ¬w*C*<sub>old</sub>.
* Invariant 4 is preserved because it still applies to all nodes other than *C*<sub>old</sub>, and we know that ¬e*C*<sub>old</sub>.

Finally, if *N* ≠ ∅ ∧ *C* ≠ *R* then we know that *H* ≤ *R* < *C*<sub>old</sub> < *N* ≤ *L* by invariant 1. We then advance *C* by itself:

* Invariant 1 is preserved because now *H* ≤ *R* < *C*<sub>new</sub> = *N* ≤ *L*.
* Invariant 2 is preserved because *R* has not changed and *C*<sub>old</sub> ∉ [*H*,*R*).
* Invariant 3 is preserved because the condition was true for all nodes in [*H*,*C*<sub>old</sub>); the only additional node in [*H*,*C*<sub>new</sub>) is *C*<sub>old</sub> itself, and we know that ¬w*C*<sub>old</sub>.
* Invariant 4 is preserved because it still applies to all nodes other than *C*<sub>old</sub>, and we know that ¬e*C*<sub>old</sub>.

</td></tr></table>
