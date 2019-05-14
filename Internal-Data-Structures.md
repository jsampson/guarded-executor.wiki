* [Static Initializers](#static-initializers-code)
* [Atomic Fields](#atomic-fields-code)
* [Node Class](#node-class-code)

## Static Initializers ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L1348-L1376))

The `static{}` block that forces `LockSupport.class` to load was suggested by the Guava folks in an early code review. It appears in AbstractQueuedSynchronizer and various other JDK and Guava classes that use LockSupport. I don't understand why it works, and apparently [the bug that it is working around](https://bugs.openjdk.java.net/browse/JDK-8074773) hasn't been reproducible since Java 7, but I've left it in for good measure.

GuardedExecutor is serializable but doesn't actually serialize any state, so `serialVersionUID` is simply set to 0.

The `SPIN_FOR_TIMEOUT_THRESHOLD` constant of 1&mu;s is also borrowed from AbstractQueuedSynchronizer, and is [used up in doExecuteWithTimeout](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L761) in order to decide whether to park (if the remaining time is > 1&mu;s) or spin (if &leq; 1&mu;s), which may improve responsiveness for small wait times (if we are to believe the comment in AQS).

`NOT_EXECUTED_YET` is used as a special sentinel value in several places throughout GuardedExecutor. Its value is unimportant except that it must be unique and distinguishable from Node instances and from any possible value that a task might return, hence constructing a new Object used only for this purpose. This allows methods such as the [lock acquisition methods](Lock-Acquisition-Methods) to effectively have three distinct return paths.

The `UNLOCKED`/`LOCKED` values for the `state` field and the `WAITING`/etc. values for the `status` field are effectively enumerations, but using ints as more natural representation for atomic variables. See the [design overview](Design-Overview#queue-implementation) for discussion of the state transitions.

## Atomic Fields ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L1378-L1384))

We use AtomicIntegerFieldUpdater and AtomicReferenceFieldUpdater to perform `compareAndSet()` operations on the `state` and `tail` fields. Both fields are also accessed with normal volatile reads (not using the updaters), and the `state` field is also updated with a normal volatile write in [the releaseLock method](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L1338-L1342) since it is known that the current thread is controlling it exclusively. This seems to be the accepted way of using atomic updaters even though the docs suggest that reads and writes should be done through the updaters as well.

I tried running the performance test using VarHandles instead of AtomicFieldUpdaters, but the performance was no better (sometimes worse) and the code was uglier (and of course can't be used with Java 8).

The `state` and `tail` fields are both volatile, being the starting points for accessing the lock and queue. They are also transient in order to ignore all internal state in the serialized form.

## Node Class ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L1386-L1424))

The Node class forms a linked list of tasks waiting in the queue. Only the `status` field is volatile, as explained in the [design overview](Design-Overview#queue-implementation). It is accessed in the same manner as `state` and `tail` described above.

Nodes are only constructed in [the addNewNodeAtTail method](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L1190-L1219). The fields that identify the waiting thread (`thread`, `guard`, and `task`) are initialized in the constructor and become safely visible once the new node is added to the queue. The `prev` field is then assigned the current `tail` value in a compare-and-set retry loop until the new node is successfully set as the new tail. The `next` field is not initialized when adding to the queue, only being used for temporary bookkeeping in the [inner execution methods](Inner-Execution-Methods).

The other methods of the Node class are all pretty trivial. The `execute()` method calls either `run()` or `get()` on the task depending on whether it is actually a Runnable or a Supplier. The `instanceof` check is potentially ambiguous if the task object happens to implement _both_ of those interfaces, so we prevent that up in [addNewNodeAtTail](Private-Helper-Methods#addnewnodeattail-code). It is important that the order of setting/checking Runnable vs. Supplier is the same in both places.

The `complete()` method is merely to help the garbage collector by nulling out values that are no longer needed on completed nodes. The node will eventually drop out of the queue and be garbage-collected anyway, so this is just a gentle optimization. The fields being nulled are not volatile, but that's okay because the null value does not have to be seen by any other threads for correctness.