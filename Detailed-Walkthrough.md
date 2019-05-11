This page, and linked pages, walk through every method of GuardedExecutor and informally describe their specifications and correctness arguments. Please review and critique! You can add questions or comments directly in these wiki pages.

(I am intending to create a formal model for a portion of the design in TLA<sup>+</sup> in the near future.)

There is also an earlier [Design Overview](https://jsampson.github.io/guarded-executor/design/index.html) that will probably help as an introduction before getting into the individual method explanations below. Refer to the [generated API documentation](https://jsampson.github.io/guarded-executor/apidocs/guardedexecutor/GuardedExecutor.html) as the official user-facing specification as well.

The following additional pages discuss every individual method:

* [Public Methods](Public-Methods)
* `doExecute*` (_coming soon_)
* `*AcquireAndExecute` (_coming soon_)
* `executeTasksUpTo` (_coming soon_)
* Private Helper Methods (_coming soon_)
* Internal Data Structures (_coming soon_)

## Design Introduction

GuardedExecutor is a high-performance implicit-signalling monitor implementation for Java 8+. This page provides a brief overview of its design.

The essence of the GuardedExecutor interface starts with the standard Executor interface:

```
void execute(Runnable task)
```

It then adds a “guarded” form of the same method:

```
void executeWhen(BooleanSupplier guard, Runnable task)
```

Both methods acquire an exclusive lock, encapsulated within the executor, and then execute the given task before releasing the lock and returning. The guarded form additionally waits until the guard becomes satisfied before executing the task.

Additional methods appear in the interface to provide a variety of options regarding interruptibility, timeouts, and returning a value by giving a Supplier rather than a Runnable. Even `execute(task)` is semantically equivalent to `executeWhen(() -> true, task)`, so the design can be understood by focusing only on the executeWhen method.

## Performance Benefits

Besides its interface being more programmer-friendly, GuardedExecutor turns out to have several performance benefits as well.

The key to GuardedExecutor’s robustness under high contention is that any thread might execute the tasks of other threads, which reduces the amount of task switching required. The executor contains a single, unified queue, in which every node holds both the guard and the task submitted by a waiting thread. This queue is managed in a strictly sequential order: The task that is executed at any moment is the earliest task in the queue that has a currently-satisfied guard.

Additional benefits of a unified queue include:

* With `synchronized` or ReentrantLock, a thread must first block to acquire the lock, then awaken when the lock is available, and then evaluate its guard, and then block again if the guard evaluated as false. With GuardedExecutor, a thread will often block just a single time and find its task already executed when it awakens.
* With `synchronized` or ReentrantLock, a thread that encounters a timeout or interrupt must reacquire the lock before continuing, which is itself an untimed and uninterruptible action. With GuardedExecutor, such a thread continues immediately without blocking again.

GuardedExecutor actually prefers to let the _most recent_ thread in the queue acquire the lock, including letting a newly-arrived thread “barge” the lock without first being added to the queue, because it will then be responsible for executing all eligible tasks before its own task in the queue. This maximizes the number of tasks executed per context switch, and therefore minimizes the number of context switches required for a given level of throughput, while at the same time maintaining perfect fairness. A thread never executes tasks _after_ its own task in the queue, which is another factor in maintaining fairness—one thread cannot become stuck doing all of the executor’s work.

## Implementation

Because of this bias toward the last thread in the queue, the implementation of the queue itself can be extremely simple. New nodes are added to the queue by atomically updating the tail pointer, and whenever one thread releases the lock it simply unparks the thread currently at the tail.

```
                                              Guarded
  Node          Node           Node           Executor
,---------.    ,---------.    ,---------.    ,--------.
| status* |    | status* |    | status* |    | state* |
| prev    |<===| prev    |<===| prev    |<===| tail*  |
| next    |--->| next    |--->| next    |    `--------'
| thread  |    | thread  |    | thread  |    
| guard   |    | guard   |    | guard   |    
| task    |    | task    |    | task    |    
`---------'    `---------'    `---------'
```

In this diagram, fields followed by `*` are volatile and all others are non-volatile. Notice that most of the Node class’s fields are non-volatile. The implementation is coded carefully to minimize volatile accesses. There are some racy accesses, which are nonetheless correct due to causality. Every volatile field is only accessed in a volatile (never racy) manner, and every non-volatile field is only accessed in a non-volatile (sometimes racy) manner. The `next` links are shown thinner than the `tail` and `prev` links because the `next` links are only used for temporary bookkeeping by a thread holding the lock.

The volatile `state` field is initially 0. To acquire the lock, a thread must successfully compare-and-set its value from 0 to 1. To release the lock, its value is reset to 0 with a volatile write.

The volatile `tail` field is initially null. Thereafter it is only ever set to a non-null value using compare-and-set. While nodes may be removed from within the queue once they are cancelled or executed, a node is never removed while it is at the tail itself. Therefore the `tail` field moves strictly forward.

A node’s volatile `status` field is initially 0 (a.k.a. `WAITING`) and follows these possible transitions:

```
WAITING -------> EXECUTING -------> RETURNED
   |                   |
   `----> CANCELLED    `----> THREW
```

All of the Node class’s other fields are non-volatile, but they are initialized before the node is added to the queue, so their initial visibility piggy-backs on the volatile write to `tail`.

Once initialized, `prev` is only ever modified by a thread holding the lock, and only to point to another node earlier in the queue (or null). Therefore, whenever it is read by a thread that is not holding the lock, the read is racy but still safe as long as that thread is traversing the queue starting from a volatile read of `tail`. Such a volatile read of `tail` ensures that the initial values of the tail node and all earlier nodes are safely visible. Since any given read of any such node’s `prev` field, even if racy, can only possibly point to some node earlier in the queue, the traversal always goes in the right direction and always visits nodes that are safely visible to the thread doing the traversal.

The `next` field is purely for temporary bookkeeping done by a thread that is executing tasks for other threads on the queue. Since that requires holding the lock, it is never subject to races.

The `thread` and `guard` fields are only modified by nulling them out when cancelling or executing the node. Therefore a racy read will only ever see the initial value or null. Several monitoring methods read `thread` in a racy manner, which is safe as long as they check for null; seeing null implies, causally, that the node has been, or is being, cancelled or executed already, even though there is no guaranteed ordering between a read of `thread` and a read of `status`. The `guard` field can be null initially, which means that seeing null does not imply that the node has been cancelled or executed already; but the only place that it is read is robust to this fact.

Finally, the `task` field (actually called `taskOrResult` in the code) is never actually accessed in a racy manner. It serves double duty, holding the task object before it is executed and then holding the result returned by the task after it is executed until it is consumed. It is only read by a thread that is about to execute another thread’s task or by a thread whose task has been executed by another thread. It is only written in those same scenarios or by a thread that is cancelling its node, which can only happen if it is definitely not being executed. The visibility of the result of such an execution piggy-backs on a volatile write of `status` (to either `RETURNED` or `THREW`).

## Alternative Designs Tested

Along the way to the current GuardedExecutor design described above, I’ve also experimented with some alternative design choices. The design that I’ve arrived at is not necessarily the strongest in every single scenario, but is the most robust overall and therefore seems to be the best design to move forward into peer review and official release.

**Executing tasks in the caller thread:** This was my starting point, essentially taking the ideas from Guava’s Monitor and reimplementing from the ground up instead of wrapping a ReentrantLock as Monitor does. This design had a bit higher throughput in low-contention scenarios, but was less robust under high contention. Its queue structure and signalling logic were actually more complicated as well, since it attempted to find the next thread having a satisfied guard rather than simply unparking the latest thread as the current implementation does. This implementation also allowed barging to improve throughput, so tasks were not always processed strictly in queue order.

**Executing tasks in a dedicated thread:** This implementation was intended to be the “fair” version of the first implementation, by executing all tasks strictly in queue order. That was accomplished by having a single dedicated thread that did nothing but execute such tasks. The effective fairness of this design was nearly perfect. Interestingly, its throughput was extremely consistent: No matter how many threads were submitting tasks, it maintained a near-constant throughput. For large numbers of threads, that actually made this design the throughput leader. Unfortunately, for small numbers of threads that same property made it much slower than the other options. Also, properly maintaining a dedicated thread would have required expanding the API to support thread factories and shutdown semantics.

The experience of implementing those first two design choices strongly suggested the current GuardedExecutor design. Under low contention, tasks are almost always executed in the caller thread, while under high contention, tasks are almost always executed in batches. This achieves the best properties of both approaches: near-perfect fairness _and_ robust throughput under contention.