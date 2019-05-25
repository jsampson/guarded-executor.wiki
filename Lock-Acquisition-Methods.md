## initialAcquireAndExecute ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L902-L968))

This method contains the entire scope in which the lock might be held, when the current thread does not yet have a node on the queue. It is split into four outermost branches:

* If we are able to acquire the lock without blocking, we proceed to execute tasks up to and including this thread's own task, as described after these bullets.
* If the lock is unavailable but it is currently held by this thread itself, we throw RejectedExecutionException to indicate reentrant execution.
* Otherwise, the lock is held by another thread, so we add a node to the queue and return it if desired.
* Finally, if we don't want to add a node to the queue, then return `NOT_EXECUTED_YET` to indicate failure to execute the task immediately without blocking.

_TODO_

## subsequentAcquireAndExecute ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L970-L1014))

This method contains the entire scope in which the lock might be held, when the current thread already has a node on the queue.

_TODO_
