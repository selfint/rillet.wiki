# What

Rillet is an idea more than a technology, on how to write fast, robust, scalable and distributable
pipelines.

Really, Rillet is a way to execute processes on multiple machines, as if they were all running
on a single machine.

# Why

Current stream processing solutions feel like they are more complicated than they need to be.
Rillet is an attempt at drastically simplifying stream processing.

## Problems

1. Fault tolerance strategies are backwards.

Current fault tolerance solutions attempt to 'snapshot' running pipelines, and restore
the snapshot on failure. This adds overhead to the development of stream processing libraries,
and to their performance.

Instead, Rillet pipelines are stateless, so if a pipeline crashes there is nothing to
"restore".

2. Declarative libraries are not debug/test-able.

Most (if not all) stream processing libraries are declarative, meaning they describe *what* the pipeline does,
and not *how* it does it. This is great for writing new pipelines, and is much faster than the imperative
alternative. The problem is that when the pipeline doesn't work, debugging the code is hard, since the actual
code running isn't the code that you wrote.

Instead, Rillet pipelines aren't written in a declarative API/DSL, they are just normal programs that read/write
using stdio.

3. Over engineered

"Stream processing" isn't a complicate problem, and it's solution also shouldn't be complicated.

Rillet pipelines use only existing solutions, and add as little overhead/biolerplate as possible.

# What does Rillet do differently

1. 100% stateless. **All** state is handled by an external, fast and fault-tolerant service (which service is TBD, probably Redis).
3. Imperative. Rillet doesn't have a "pipeline" API/DSL, pipelines are built using Unix pipes, and Kafka Topics.
4. Zero overhead. Rillet pipelines don't pay for tools they don't use.