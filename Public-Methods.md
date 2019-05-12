The sections of this page cover all of GuardedExecutor's public methods:

* [Main Public API](#main-public-api-code)
* [Convenience API](#convenience-api-code)
* [Monitoring API](#monitoring-api-code)

## Main Public API ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L288-L504))

The execution methods that throw InterruptedException provide every combination of the
following three choices:

* Guard or no guard.
* Timeout or no timeout.
* Void or value-returning.

The only uninterruptible methods are the two `execute` methods that don't support a timeout or a
guard (but still support both void and value-returning versions) and the four "immediate"
`tryExecute` and `tryExecuteIf` methods that have an implicit timeout of 0 but still offer the
choices of guard or no guard and void or value-returning.

These limited uninterruptible choices are somewhat opinionated, and consistent with other JDK
concurrency utilities, because we really want to encourage programmers to handle interrupts
correctly in their code. The methods with an implicit timeout of 0 are uninterruptible simply
because they never block. The plain execute methods are uninterruptible because they have to be
(one is inherited from Executor) but also because if the programmer is willing to execute a
task without a timeout then they must be expecting the executor not to be stuck executing any
long-running tasks.

The `tryExecute` methods all throw TimeoutException because the only alternative, returning a
boolean value, would not work with the versions that return a value anyway, and therefore would
be inconsistent and confusing for the void versions.

The end result is 8 interruptible and 6 uninterruptible `execute` methods. Every one of these 14 methods simply delegates to one of the 4 internal `doExecute` methods, so there is no logic to review, except that every reference parameter is checked with `requireNonNull`.

Methods without a `guard` parameter pass `null` for the guard value if needed, which is treated equivalently to `() -> true` without needing an actual object. Some of the internal code would be slightly simpler if we did pass `() -> true` instead of `null`, but it seemed like `null` could be a sensible optimization.

The internal `doExecute` methods all take both a `Runnable` and a `Supplier`, with the expectation that exactly one of the two is non-null. All of the public `execute` methods ensure this.

## Convenience API ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L506-L556))

The rationale and caveats for the 3 `proceed` methods are covered in the method javadocs. All three simply delegate to the corresponding public `execute` methods with a task of `() -> {}`. The only one that's slightly tricky is `proceed()` itself, which catches and swallows `TimeoutException`, indicating that the lock could not be immediately acquired. The only reason that the lock can't be acquired should be that another thread is already executing tasks, which is all that `proceed()` wants to accomplish anyway.

## Monitoring API ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L558-L680))

These monitoring methods are inspired directly by similar monitoring methods on ReentrantLock.
The names are all the same except that the notions of being "locked" or of "owning" or
"holding" the lock are replaced with "executing" in a thread. Methods for inspecting specific
condition queues are left out as well since this class has a single shared queue.

All of these methods are just for best-effort monitoring of the executor's state, so they need to be safe but not precisely synchronized. Those that traverse the queue all do so with a loop over its nodes starting at the tail:

```
for (Node node = tail; node != null; node = node.prev) {
  ...
}
```

The read of `tail` itself is volatile, so it safely sees the initial field values of the current tail node. It may be `null` only if there have never been any nodes in the queue at all, in which case the loop immediately terminates.

The read of `prev` is **not** volatile, so its correctness is more subtle. Every time a node is added to the queue, its `prev` field at that moment safely points to the prior tail node, which itself was already safely published to any thread later reading the `tail` field. The `prev` field may later be updated during cleanup operations (discussed further below), making the read of `prev` itself racy, but it is only ever updated to point to another node earlier in the queue, which is also known to already be safely published, and any intervening nodes are known to have been executed or cancelled already so they can be skipped by this queue traversal for monitoring purposes. If this queue traversal does not see such an update, then it simply sees an earlier value of the `prev` field, which still points to one of those intervening nodes, which themselves still point to the earlier nodes in the queue, and which will be ignored by the code inside the loop since they are already cancelled or executed.

Furthermore, since nodes are only added at the tail of the queue, and all of these traversals start from the tail and go backward, the traversal will always be bounded by the length of the queue at the moment that the traversal starts, regardless of concurrent updates.

### getExecutingThread ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L562-L577))

The `exclusiveOwnerThread` field of `AbstractOwnableSynchronizer` is not volatile, so this method first does a volatile read of the `state` field to make the outcome more well-defined. The three cases in the method javadoc work out as follows:

* If no thread is currently executing, then the `state` field will be `UNLOCKED` (i.e. 0), so this method will definitely return `null`.
* If the current thread is currently executing, then the `state` field will be `LOCKED` (i.e. 1) and this thread's own write of the owner field will certainly be visible to itself in this method, so it will definitely return the current thread.
* If some other thread is currently executing, then we are at the mercy of the racy read of the owner field, but with some constraints. The volatile read of `state` ensures that the nulling out of any _prior_ owner value is definitely visible at this point. We cannot be sure to see the current owner, but we are at least sure not to see any prior owner.

If, after the read of `state`, multiple other threads acquire and release the lock in succession, then any of those threads is as good as any other to be returned by this method.

### getQueuedThreads ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L579-L595))

This method traverses the queue, as described above. For each node, it first reads the `node.thread` field, which is non-volatile and racy. The original thread value would have been safely published when the node was added to the queue, and it is later nulled out only if the node has been executed or cancelled. Therefore, if we see `null` then we know that the thread is no longer actually waiting, and can be left out of the returned list, even though the read is racy.

If the `node.thread` value is non-null, then we go ahead and do a volatile read of the `node.status` field to be sure that the thread is still waiting at the moment.

The returned list happens to be ordered from tail to head, but the method javadoc says that "the returned collection is in no particular order" so that we don't have to explain or guarantee it.

### getQueueLength ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L597-L612))

This method traverses the queue, as described above. For each node, it simply does a volatile read of the `node.status` field to see whether the associated thread is still waiting at the moment (without bothering to read the `node.thread` field itself) in order to increment the count to be returned.

### hasQueuedThread ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L614-L629))

This method traverses the queue, as described above. For each node, it reads both `node.thread` (non-volatile) and `node.status` (volatile) in the same order and with the same reasoning as in `getQueuedThreads`, but compares against the expected thread value passed in as a parameter in order to short-circuit and return with `true` if the expected thread is found rather than adding to a list.

### hasQueuedThreads ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L631-L645))

This method traverses the queue, as described above. For each node, it simply does a volatile read of the `node.status` field to see whether the associated thread is still waiting at the moment in order to return with `true`.

This is logically equivalent to `getQueueLength() > 0`, but slightly preferable due to the early exit from the loop as soon as the first waiting node is found.

### isExecuting ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L647-L654))

This method simply reads the volatile `state` field.

### isExecutingInCurrentThread ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L656-L663))

The `exclusiveOwnerThread` field of `AbstractOwnableSynchronizer` is not volatile, so this is technically racy. However, if the owner is actually the current thread, then its own write of the field is obviously visible to itself, so this method will correctly return `true`. If the owner is not the current thread, then either the current thread was never the owner, or the current thread was the owner in the past but later nulled the field, so this method will definitely not see the current thread being the value of the owner field, and will correctly return `false`.

### toString ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L665-L680))

This method just delegates to `getExecutingThread` (see above) and formats a string based on the result. The `super.toString()` call is the default implementation from `Object`.