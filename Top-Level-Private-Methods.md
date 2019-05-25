## doExecuteWithTimeout ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L686-L768))

This is the most general and complicated of the four methods in this section, since it handles waiting for a guard, enforcing a timeout, and servicing interrupts. There's not much remaining opportunity for factoring it into smaller methods, given the number of local variables and return paths.

The first thing this method does is to check for interrupts. In general, interruptible methods are expected to throw InterruptedException if there is any pending interrupt on entry.

Next, we attempt to acquire the lock and execute the given task immediately if possible without blocking. The `initialAcquireAndExecute` method handles both acquiring and releasing the lock, and executing any tasks with satisfied guards up to and including the current one, when the current thread does not yet have its own node on the queue. The last parameter determines whether to add the given task to the queue if it is not executed yet. By passing `time > 0`, this method behaves exactly like `doExecuteImmediately` if given a zero or negative timeout (except that this method also checks for interrupts at the beginning).

There are multiple possible return paths from `initialAcquireAndExecute`:

1. It can return the `NOT_EXECUTED_YET` sentinel value, if the lock could not be acquired _or_ if the guard was not yet satisfied, but a new node has not been added to the queue. At this point, this can only happen if `time <= 0`, so we simply throw TimeoutException right away.
2. It can return a new Node instance that has just been added to the queue, in which case we continue on with the rest of this method.
3. It can return whatever the given task returned when executed, possibly `null` or any other object, but **not** possibly a Node instance or `NOT_EXECUTED_YET` since those are private to GuardedExcecutor's internals. This method then simply returns that value.
4. It can throw whatever the given guard or task threw, which is automatically propagated from this method.
5. It can throw RejectedExecutionException if it detects reentrancy, which is likewise propagated from this method.

At this point, if this method has not yet returned or thrown anything, then we are sure to have a new Node instance on the queue and we know that `time > 0` (because otherwise we would have thrown TimeoutException already).

The rest of this method is a loop that alternates between attempting to acquire the lock and parking. Even though we just tried to acquire the lock at the top of the method, the loop has to start with attempting to acquire the lock again (rather than parking first) because this thread was not yet on the queue during the initial attempt. It is possible that another thread will have just released the lock, but didn't know to unpark this thread because it wasn't on the queue.

`subsequentAcquireAndExecute` has a similar contract to `initialAcquireAndExecute` except that it is tied to an existing node rather than possibly adding one. Therefore it has fewer return paths&mdash;either returning `NOT_EXECUTED_YET`, indicating we should continue with the loop, or throwing or returning whatever the guard or task did, which gets propagated or returned from this method.

At this point, we know that we want to park until another thread executes the given task or releases the lock and selects this thread to signal. First we need to figure out how long to park based on the desired timeout. The `startedTiming` variable allows us to avoid the expense of calling `System.nanoTime()` unless absolutely necessary. This behavior is described [in the class javadoc](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L104-L106). We know that `time > 0`, so `remainingNanos` is guaranteed to start out positive as well. On each subsequent trip through the loop, the `elapsedNanos` are calculated and accounted for based on just the time since the last trip through the loop. Checking that `elapsedNanos > 0` is probably unnecessary, but some platforms have been known to have non-monotonic `nanoTime()` clocks.

Once `remainingNanos <= 0`, we are almost ready to throw TimeoutException. However, [the class javadoc promises](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L249-L251) that a thrown TimeoutException guarantees that the task has not been, and never will be, executed. Therefore we have to attempt to atomically cancel the node by calling `consumeResult(currentNode, true)`, and if that returns a value we have to return it instead of throwing TimeoutException.

Now, since `remainingNanos > 0`, it's time to park (unless the time is so small that it's not worth parking). Once `parkNanos()` returns, we don't know anything in particular about _why_ it returned&mdash;it could be spurious, or could be an interrupt, or could be a signal from another thread, so we have a few things to check. `consumeResultOrInterrupt` takes care of interrupts as well as having been signaled by another thread that executed this thread's task, in which case this method returns the result and we're done. Otherwise, the loop continues and attempts to acquire the lock again.

## doExecuteImmediately ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L770-L794))

This is the simplest of the four methods in this section, since it only attempts to acquire the lock once and never blocks. It simply delegates to `initialAcquireAndExecute` with `addToQueue = false`. That call either returns `NOT_EXECUTED_YET` to indicate that the lock could not be acquired or the guard was not satisfied; or it returns or throws whatever the guard or task did. If the task was not executed, this method throws TimeoutException because there's no other way to communicate that fact to the caller.

## doExecuteInterruptibly ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L796-L844))

This method handles guards and interrupts but not timeouts. This method's implementation is exactly like that for `doExecuteWithTimeout` if you imagine `time` to be &infin;:

* The call to `initialAcquireAndExecute` will never return `NOT_EXECUTED_YET` because `time > 0` is always true.
* The three timing-related variables are unnecessary.
* If it existed, `remainingNanos` would always be &infin; and therefore `remainingNanos <= 0` would always be false the `remainingNanos > SPIN_FOR_TIMEOUT_THRESHOLD` would always be true.

## doExecuteUninterruptibly ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L846-L896))

This method does not handle guards, interrupts, or timeouts. It only submits a task for execution and waits uninterruptibly for it to be executed. Its code is nearly the same as that for `doExecuteInterruptibly` with the following differences:

* It does not check the interrupt status on entry.
* It passes `null` wherever a guard is expected.
* It tracks the interrupt status in a variable and restores it in a `finally` block so that no interrupts are lost.
* It checks and clears the interrupt status before parking.
* It calls `consumeResult` instead of `consumeResultOrInterrupt`.
