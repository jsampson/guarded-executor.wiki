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
https://jsampson.github.io/guarded-executor/d1664ff.c4.2xlarge.html

Contact
-------

Justin T. Sampson / <justin@krasama.com>
