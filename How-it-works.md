# How it works

Each Rillet component is a docker image running a process. **Each process is responsible
for its own IO**, there is no 'sources/sinks' api. The process can be written in any language.

# How it solves

## Fast

*Fast* is relative, turning a process into Rillet components is [*zero cost*](https://stackoverflow.com/questions/69178380/what-does-zero-cost-abstraction-mean).

Besides these overheads, each component is just executing vanilla code.

### Docker overhead

Since [Docker is nearly identical to native performance](https://stackoverflow.com/questions/21889053/what-is-the-runtime-performance-cost-of-a-docker-container), this is very low.

Also, we aren't using docker for virtualization, just for simple distribution and management of the processes
across multiple machines. The dockers should all match the architecture and OS of the underlying machine.

### State overhead

Each process will write to the state database **a lot**. This means that each process is limited by the
write speed of the database. But, since sub-millisecond write databases exist (e.g. [Redis](https://aws.amazon.com/elasticache/redis-details/)), this should be OK.

Since, in order to guarantee 100% fault tolerance, there must be a record of the state of each component **at all times**, any other
solution must either also have this many writes, or not have 100% fault tolerance. Meaning this is also zero-cost state management.

### Messaging overhead

Each process manages its own IO, using that solution's API for the processes' language. This means zero-cost messaging.

## Scalable/distributable

Since each component is just a docker container, scaling the components is trivial.
This also means that the processes are distributed by default.

## Debug-able/testable

Each component is written in your language of choice, and with zero additional libraries.

To debug your code, just attach your debugger to the process inside the docker.

To test your code, write a normal unit test.

## Robust

Since each component is stateless, a crash just means a delay until processing continues, no state is lost.

All state is stored in a separate database, that supports **high write/low read** operations.

How this works:

1. On init, the component reads the current state from the database.
2. Wherever the component changes the state, it sends an update to the database.

This means that the state contained in the database is always correct, excluding the last event the component processed.

If a process crashes, the docker management solution (e.g. Kubernetes) spins up a new docker with the same process.
Once it starts, it will read the state from the database and continue running.

## Tl;dr

1. Each component runs inside a docker container, and is automatically restarted after crashing.
2. Each component is stateless, so fault-tolerance is implicit.
3. Scaling and distributing the processing is done by the docker management solution.
4. Performance overheads are zero cost.