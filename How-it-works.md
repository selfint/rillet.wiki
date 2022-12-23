# How it works

Each Rillet component is a docker image running a process. **Each process is responsible
for its own IO**, there is no 'sources/sinks' api. The process can be written in any language.

# How it solves

## Fast

The only overhead for processing is the overhead introduced by docker. Since [Docker is nearly identical to native performance](https://stackoverflow.com/questions/21889053/what-is-the-runtime-performance-cost-of-a-docker-container), this is very low.

Also, since each processes manages its own IO, messaging is zero-cost.

## Scalable and distributable

Since each component is just a docker container, scaling the components is trivial.
This also means that the processes are distributed by default.

## Robust

Since each component is stateless, a crash just means a delay until processing continues, no state is lost.

All state is stored in a separate database, that supports **high write/low read** operations.

How this works:

1. On init, the component reads the current state from the database.
2. Wherever the component changes the state, it sends an update to the database.

This means that the state contained in the database is always correct, excluding the last event the component processed.

If a process crashes, the docker management solution (e.g. Kubernetes) spins up a new docker with the same process.
Once it starts, it will read the state from the database and continue running.