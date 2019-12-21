The following methods are always called while holding the lock. They take care of executing all tasks having satisfied guards _earlier_ than the current thread's task in the queue.

Within these methods, the pointers have these relationships:

```
                                                         caller's
  head        runningHead     priorLast        last      own node         tail
,------.       ,------.       ,------.       ,------.    ,------.       ,------.
| prev |<=...==| prev |<=...==| prev |<=...==| prev |<===| prev |<=...==| prev |
| next |--...->| next |--...->| next |--...->| next |    | next |       | next |
`------'       `------'       `------'       `------'    `------'       `------'
```

That is, `head` is the earliest node in the entire queue. Its `prev` link is known to be `null`. The `runningHead` pointer starts out equal to `head` and traverses later in the queue whenever the node it is pointing to is known to no longer be waiting. The `priorLast` pointer, if it is provided, points to some node earlier than `last`, to indicate that nodes up to that node have already been checked and executed by an immediately prior call without releasing the lock in between, meaning that execution can start over from the next node after that. The `last` pointer indicates the last node that we care about executing. Its `next` pointer is set to `null` as a sentinel; the next node in the queue is known to the be the current thread's node (if it has been added to the queue already), but these methods never need to traverse past `last`. The `tail` is somewhere at or beyond `last`, and never gets accessed by these methods.

## executeTasksUpTo ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1020-L1026))

_TODO_

## updateNextLinksUpTo ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1028-L1040))

_TODO_

## executeTasksFromHead ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1042-L1120))

_TODO_

## cleanUpCompletedNodes ([code](../blob/master/src/main/java/guardedexecutor/GuardedExecutor.java#L1122-L1139))

_TODO_