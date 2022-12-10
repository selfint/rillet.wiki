# Why

Current stream processing solutions feel like they are more complicated than they need to be.
Rillet is an attempt at drastically simplifying stream processing.

# What does Rillet do differently

1. 100% stateless. **All** state is handled by an external, fast and fault-tolerant service (which service is TBD).
3. Unix pipelines. Rillet doesn't have a "pipeline" api, pipelines are built using Unix pipes.
4. Implicitly distributable. Rillet programs ("pebbles") expect to not be the only one processing the data.
5. No "sources"/"sinks. All IO is via stdin/stdout.