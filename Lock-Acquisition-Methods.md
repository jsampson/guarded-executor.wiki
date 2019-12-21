## initialAcquireAndExecute ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L902-L968))

This method contains the entire scope in which the lock might be held, when the current thread does not yet have a node on the queue. It is split into four outermost branches:

* If we are able to acquire the lock without blocking, we proceed to execute tasks up to and including this thread's own task, as described after these bullets.
* If the lock is unavailable but it is currently held by this thread itself, we throw RejectedExecutionException to indicate reentrant execution.
* Otherwise, the lock is held by another thread, so we add a node to the queue and return it if desired.
* Finally, if we don't want to add a node to the queue, then return `NOT_EXECUTED_YET` to indicate failure to execute the task immediately without blocking.

In the first case, immediately after acquiring the lock we must enter a `try`/`finally` block to ensure that the lock will be released no matter what happens in the rest of the logic. Two variables are declared outside the `try` in order to track what needs to be cleaned up: `currentNode` tracks whether a new node has been added to the queue, and `throwingWithoutExecuting` tracks whether we have reached the `finally` block due to throwing in such a way that the node should be cancelled. The latter starts out `true` and all normal returns (where a node might have been created already) are preceded by setting it to `false`. Furthermore, it is set to `false` right before executing the task, because the node has already been cancelled in that case.

The body of the `try` block proceeds in three steps:

1. Establish a _tentative_ position in the queue, without actually adding a node yet, and execute all tasks earlier than that that have satisfied guards. This is an optimistic policy, because if the current guard is thereby satisfied, then we don't need to block and therefore never need to add a node for the current thread at all.
2. Check whether the current guard is satisfied now, given the effects of all prior eligible tasks having run; and if not, then establish the actual queue position for this thread by atomically adding a node to the end of the queue (if requested by `addToQueue`). Once the node is added, we have to check whether any other nodes have been added to the queue concurrently since establishing the tentative position, which then have to be executed before proceeding (if their own guards are satisfied) and then the current guard re-checked.
3. At this point, all prior eligible tasks have been run, so the current task can be executed immediately without blocking if its own guard is already satisfied. It is possible that step 2 did put a node on the queue even so, which must be cancelled before executing the task. There is no chance that any other thread will have executed this thread's task, since we've been holding the lock exclusively the whole time, so we know that the node is still in the `WAITING` state. Whatever the task returns or throws will then be propagated up to the caller.

## subsequentAcquireAndExecute ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L970-L1014))

This method contains the entire scope in which the lock might be held, when the current thread already has a node on the queue. The logic is therefore similar to the preceding method, with the following differences:

* The branches for checking reentrancy and adding a node are gone.
* After acquiring the lock, we must check whether any other thread has already executed this thread's task, and return the consumed result. There are other places in the code where this is checked as well, without holding the lock, but it can always happen concurrently as long as we're not holding the lock, so we have to check again whenever we acquire the lock.
* Since we already have a definite position in the queue, there's no need to execute any tasks again after checking the current guard.
