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