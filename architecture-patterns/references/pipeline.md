# Pipeline
**Shape:** one component per processing step, data flowing one way. A variation of Services with no request owner: business logic lives in the wiring.

**Gives:** easy to add, replace, reuse and test steps; scales well; spreads load across cores without locks.
**Costs:** poor latency, heavy communication, hard error handling (rollback needs its own pipelines), turns into a tangle as scenarios multiply.

**Use when:** experimental data algorithms, stream or batch processing, building customer variants from shared parts.
**Avoid when:** many or complex use cases, conditional logic, low latency.

**Dependency direction:** commands (senders depend on receivers; easy new inputs), pub/sub (receivers depend on publishers; easy new branches), shared schema (all depend on it; steps reorderable).
**Scheduling:** stream (always on, near real time) or batch (cheaper, delayed).

**Variants**
- Pipes and Filters: local, linear, single format (Unix pipes, media processing).
- Choreographed Event-Driven Architecture: services publish and subscribe, forming branching graphs. Good for loaded systems of moderate size.
- Data Mesh: system-wide analytical pipeline of Data Product Quanta beside the operational system.
- Pipelined Nanoservices: elastic and cheap to start; becomes unmanageable.

**Evolves to:** Front Controller (first step tracks request status), or add an Orchestrator and it becomes ordinary Services.
