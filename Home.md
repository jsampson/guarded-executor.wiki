Introduction
------------

***This repository is provided for code review and testing of
GuardedExecutor.** The code is intended to be contributed to another
open source project rather than being released independently.*

I'm the original author of Guava's
[Monitor](https://google.github.io/guava/releases/snapshot-jre/api/docs/com/google/common/util/concurrent/Monitor.html)
class, and I have created a
replacement for it called GuardedExecutor. The new class is faster,
rivaling ReentrantLock; but more importantly, it's even cleaner and
easier to use than Monitor.

In summary, GuardedExecutor is an executor that executes each task while
holding an exclusive lock, optionally waiting for a guard condition to
become true before executing the task. Tasks will usually be executed in
the calling thread, but waiting threads may execute tasks for each other.

Motivation
----------

I originally developed the Monitor class, part of Google’s Guava library, as a wrapper around Java’s standard ReentrantLock class to abstract away the boilerplate around the _await_ and _signal_ operations, which are a source of common errors in real code. For example, the programmer must remember to put a _while_-loop around every _await_ call in order to re-check its condition; and the programmer must understand when _signal_ may be used instead of _signalAll_. I saw numerous incorrect usages of these operations in my career, including at Google, and was motivated to factor them out.

Since then, I had been wanting to go back and implement an even better interface, eliminating the boilerplate around _lock_ and _unlock_ just as I had done with _await_ and _signal_, and to use the opportunity to develop an optimized implementation directly on top of low-level concurrency primitives instead of wrapping a ReentrantLock. This would eliminate any overhead that came from the wrapping itself, and would possibly avoid any impedance mismatch between the “implicit signaling” that I was providing and the “explicit signaling” of ReentrantLock, in case that was holding back potential performance gains.

The result is GuardedExecutor, with an API built around Java 8’s “lambda” syntax, such that every call encapsulates a guard condition and the task to be executed in their own lambdas, which are attached to a queue entry together. The implementation is written purely in Java using low-level concurrency features that are provided by the language and its standard library. Despite providing such a simple and elegant interface, performance testing has shown this implementation to rival and even exceed that of ReentrantLock for many workloads, which seems to fly in the face of decades of literature. While ReentrantLock is still faster for the simplest use cases of locking in the presence of high contention without any conditional waiting and without any fairness guarantees, GuardedExecutor achieves significantly higher throughput in the presence of conditional waiting, matches ReentrantLock’s throughput in low-contention scenarios, and provides theoretically perfect fairness unmatched even by ReentrentLock’s “fair” mode.

Reviewing and Contributing
--------------------------

Because this is non-trivial code built on low-level concurrency
primitives, it deserves intensive code review and testing before being
released into the wild. I am eager to see your comments, questions, and
suggestions!

There is a [Design Overview](Design-Overview) discussing the design and
linking to other pages that walk through every method of GuardedExecutor
and informally describe their specifications and correctness arguments.

Please [create an issue](https://github.com/jsampson/guarded-executor/issues/new)
with any questions, suggestions, or problems you identify in the design or the
code; or even simply to express your interest and offer support. You can link an
issue to a specific line in the code by clicking on the line number and then the
"..." menu for that line.

I am hesitant to accept actual code contributions via pull requests for
the time being, simply because I want to be sure to comply with the
contribution guidelines for whichever open source project this code ends
up going into. Thank you for your help and understanding.

I have proposed to include GuardedExecutor in Guava with feature request
[#3265](https://github.com/google/guava/issues/3265), where you can also
comment on the API and express your support.

Running the Tests
-----------------

You can run the unit tests with "`mvn test`". For the performance test,
the `run-remote.sh` script is provided as a simple example of running on
a remote server. Copy the `run-remote-config-example.sh` file into your
own `run-remote-config.sh` file and edit it according to your particular
environment. Also see the `ConcurrentPerfOptions` class for additional
configuration options for the run.

A recent performance test run with Java 12 on an 8-core Linux machine is available here:
https://jsampson.github.io/guarded-executor/0d83289.c4.2xlarge.html

Contact
-------

Justin T. Sampson / <justin@krasama.com>
