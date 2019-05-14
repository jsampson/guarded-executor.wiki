* [Static Initializers](#static-initializers-code)
* [Atomic Fields](#atomic-fields-code)
* [Node Class](#node-class-code)

## Static Initializers ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L1348-L1376))

The `static{}` block that forces `LockSupport.class` to load was suggested by the Guava folks in an early code review. It appears in AbstractQueuedSynchronizer and various other JDK and Guava classes that use LockSupport. I don't understand why it works, and apparently [the bug that it is working around](https://bugs.openjdk.java.net/browse/JDK-8074773) hasn't been reproducible since Java 7, but I've left it in for good measure.

GuardedExecutor is serializable but doesn't actually serialize any state, so `serialVersionUID` is simply set to 0.

The `SPIN_FOR_TIMEOUT_THRESHOLD` constant of 1&mu;s is also borrowed from AbstractQueuedSynchronizer, and is [used up in doExecuteWithTimeout](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L761) in order to decide whether to park (if the remaining time is > 1&mu;s) or spin (if &leq; 1&mu;s), which may improve responsiveness for small wait times (if we are to believe the comment in AQS).

`NOT_EXECUTED_YET` is used as a special sentinel value in several places throughout GuardedExecutor. Its value is unimportant except that it must be unique and distinguishable from Node instances and from any possible value that a task might return, hence constructing a new Object used only for this purpose. This allows methods such as the [lock acquisition methods](Lock-Acquisition-Methods) to effectively have three distinct return paths.

The `UNLOCKED`/`LOCKED` values for the `state` field and the `WAITING`/etc. values for the `status` field are effectively enumerations, but using ints as more natural representation for atomic variables. See the (design overview)[Design-Overview#queue-implementation] for discussion of the state transitions.

## Atomic Fields ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L1378-L1384))

_coming soon_

## Node Class ([code](https://github.com/jsampson/guarded-executor/blob/a01260b26f4566510fa75fa48c516b7e0c2e850b/src/main/java/guardedexecutor/GuardedExecutor.java#L1386-L1424))

_coming soon_