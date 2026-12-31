# Shared Repository
**Shape:** a data layer shared by higher components (database, file system, shared memory, data grid). Services communicate indirectly through data.

**Gives:** handles coupled data, consistency and transactions, quick start, saves cost.
**Costs:** **every user depends on the schema and the technology**, single point of failure, limited scalability, one store may not suit all. A data access layer adds flexibility but does not remove the coupling.

**Use when:** data-centric domain with a stable model (ticket reservation), stateless instances of one service, huge datasets too costly to copy, simple short-lived projects.
**Avoid when:** fast-evolving complex domain, services need different stores, big data with random writes.

**Variants:** Shared Database, Shared File System (restartable pipelines), Shared Memory, Blackboard (scheduler + independent algorithms over shared hypotheses), Space-Based Data Grid (in-memory replica per processing unit; elastic and fast, write collisions, RAM and traffic cost), Persistent Event Log, Stamp Coupling (one message accumulates fields through a pipeline).

**Performance traps:** DB becomes the bottleneck; services locking tables in different order deadlock.
**Evolves to:** sharding, Space-Based Architecture, private databases, Polyglot Persistence.
