## unparkAnotherThreadIfNecessary ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1145-L1176))

Called by a thread that has recently released the lock ([releaseLock](#releaselock-code)), or has just cancelled its own node outside of holding the lock ([cancelWithoutExecuting](#cancelwithoutexecuting-code)), and therefore needs to ensure that another thread, later in the queue than itself, will wake up and continue executing all the later nodes. The cancellation case is needed because the thread itself may have just been awakened by another thread in this same method, and therefore needs to pass along the implicit signal to yet another thread.

Firstly, if another thread has already acquired the lock, we have nothing to do because that thread is now responsible. Then, we traverse the queue starting from the tail, because we are looking for the latest possible thread to wake up. The first thread we find still waiting is chosen to get the signal by unparking&mdash;unless, of course, that is this same thread, which we know just decided it doesn't have any work to do itself. If we see any node currently being executed, we can also give up because that must mean that another thread is holding the lock and will take care of propagating the implicit signal after releasing it.

The queue may grow longer during the traversal, with nodes being added past the tail where the traversal started, but those new nodes can be ignored because the threads that are adding them are already awake and trying the acquire the lock, so there is no need to signal one of them.

The racy read of `node.thread` when unparking the first waiting thread is safe because it can only be null if the thread in question has just transitioned out of the waiting state somehow. Either it has been executed, and the executing thread is now responsible for propagating the implicit signal; or it has cancelled its node without executing, and will proceed into this method itself.

## addNewNodeAtTail ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1178-L1191))

The addNewNodeAtTail method may be called with or without holding the lock. It instantiates a new Node and then atomically inserts it at the tail of the queue.

Up until creating a Node, the Runnable and Supplier options for the task are passed around in separate parameters, exactly one of which is non-null. When creating a Node in this method, those two options get collapsed into a single field of type Object. This means that if the given task happens to implement _both_ Runnable _and_ Supplier, execution of the task becomes potentially ambiguous. No one should ever do this, but we avoid surprising outcomes just in case, by checking and throwing an exception before constructing the Node.

After constructing the Node, this method goes into an idiomatic compareAndSet loop, repeating until it succeeds in atomically setting the tail to the new node, with its `prev` field pointing directly at the immediately preceding tail value. See the [Node Class](Internal-Data-Structures#node-class-code) section for discussion of Node field visibility.

## cancelBeforeExecuting ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1193-L1200))

Called by a thread that is about to execute _its own_ task, to cancel its queue node so that _no other_ threads will execute it. The calling thread can only decide to execute its own task if it is holding the lock and its node is currently in the `WAITING` state, so it is legal to simply transition it into `CANCELLED`.

## cancelBecauseThrowing ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1202-L1211))

Called by a thread that was holding the lock and executing tasks but is throwing for some reason, such as some other thread's task or guard throwing an Error, and is therefore forced to abandon waiting for its own task's turn. It should still be in the `WAITING` state at this point, but we check anyway just to simplify the reasoning.

## cancelWithoutExecuting ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1213-L1225))

Attempts to atomically cancel the current thread's node, which may or may not succeed because another thread may be executing this node's task concurrently. Of the three private `cancel` methods, this is the only one called while **not** holding the lock, and therefore it must signal (unpark) another waiting thread **if** it successfully transitions its node from `WAITING` to `CANCELLED` (the others will take care of it after releasing the lock).

Note that proving this method is only called while not holding the lock requires looking a couple steps up the call stack. It is called by `consumeResult` only if the `cancelIfNotExecuted` parameter is `true`, which is only the case when not holding the lock.

## beginExecuting ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1227-L1231))

Attempts to atomically transition the given node (which always belongs to _another_ thread) from `WAITING` to `EXECUTING`, which effectively locks the node itself against any other state transitions until the current thread later calls `endExecuting`. The only way that this can fail (returning `false`) is when the other thread cancels the node concurrently, because this method is only called while holding the lock and immediately after checking that the node's status is `WAITING`, so we know that it has not already been executed and the current thread is the only one that can execute it now.

## endExecuting ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1233-L1238))

Communicates the execution result back to the thread owning the given node, which is only done while holding the lock shortly after having called `beginExecuting` so that the node's status is known to be `EXECUTING`. The precise order of the four statements is important:

1. Save the thread in a local variable because it is about to be nulled out on the node.
2. Save the execution result into the node with a non-volatile write (`node.complete(...)`).
3. Change the status with a volatile write (`node.status = ...`), which which makes the preceding non-volatile write visible to the other thread.
4. Unpark the other thread so that it is able to wake up and consume the result.

## consumeResultOrInterrupt ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1240-L1264))

This is an interruptible wrapper around `consumeResult`, which is not itself interruptible. It is only called when **not** holding the lock, right after being unparked and before attempting to acquire the lock again. If the current thread has been interrupted _or_ its task has already been executed by another thread, there's no need to reacquire the lock. There are three paths through this method:

1. If the thread has been interrupted **and** its task has been executed, we prefer to return the result (or propagate the thrown exception) and ignore the interrupt, restoring the thread's interrupt status so that the interrupt is not lost.
2. If the thread has been interrupted and its task has **not** been executed, we go ahead and throw InterruptedException.
3. If the thread has not been interrupted, we simply delegate to `consumeResult` (which is not itself interruptible).

We prefer to return the executed result rather than responding to a pending interrupt in order to satisfy [the class contract](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L249-L251) saying that an interrupt or timeout guarantees that the task has **not** been executed. This is necessary for higher-level abstractions to be built on top of GuardedExecutor in a natural way. See further discussion on 
[Issue #1](https://github.com/jsampson/guarded-executor/issues/1) (_closed_).

## consumeResult ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1266-L1306))

Attempts to atomically consume the result of executing this thread's task in another thread. The main body of this method is a loop looking at the `status` field:

1. `EXECUTING` means another thread has already started executing our task, so we have to wait for it, ignoring any interrupts or timeouts, in order to satisfy [the class contract](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L249-L251) saying that an interrupt or timeout guarantees that the task has **not** been executed. Therefore we simply park and then check the node status again.
2. `RETURNED` or `THREW` means another thread has finished executing our task, so we can null out the `taskOrResult` field to help the garbage collector and then go ahead and return or throw.
3. `WAITING` means that another thread has not started executing our task, so we check the `cancelIfNotExecuted` parameter:
    * `false` means that we immediately return `NOT_EXECUTED_YET` and leave the node alone.
    * `true` means that we _attempt_ to cancel the node before returning. This must be done atomically, again in order to satisfy the class contract. If it succeeds, then no other thread will ever execute the node, and we can return. If it fails, we must re-read the status and try again, because it might mean that another thread has concurrently begun to execute our task.

## tryAcquireLock ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1308-L1315))

Attempts to atomically acquire the lock, which will fail if another thread is already holding it. The `exclusiveOwnerThread` field inherited from AbstractOwnableSynchronizer is not volatile, and by convention it is simply set to the current thread immediately after successfully acquiring the lock.

## releaseLock ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1317-L1321))

Atomically releases the lock, which is simply done with a volatile write since it is only called when we already hold the lock in the current thread. The `exclusiveOwnerThread` field must be nulled immediately before releasing the lock so that the visibility of the null value piggybacks on the volatile write of `state` (which doesn't apply in `tryAcquireLock` since setting the owner happens _after_ the volatile write). Finally, another thread must be awakened to continue working through the queue in case any tasks are waiting after the current thread's queue position, which must happen after the volatile write of `state` so that the awakened thread has a chance to acquire the lock itself.