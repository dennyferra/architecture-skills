# Orchestrator
**Shape:** a layer of high-level logic above services, which need not know each other.
Two roles: **Facade** (builds use cases from service calls) and **Mediator** (keeps components consistent after a change; typical in control software).

**Gives:** use cases are explicit, debuggable code; change and deploy independently; error handling is ordinary exception handling.
**Costs:** extra round trips (two messages per call), services' qualities coupled somewhat, API design up front.

**Use when:** large projects, specialized teams, complex and unstable requirements, evolving domain knowledge.
**Avoid when:** huge (orchestrator becomes unmanageable), very small, or low latency.

**Latency mitigations:** cache state, persist then reply early, call in parallel, let data streams bypass it.
**Open vs closed:** an open orchestrator handles only the consistency-critical scenarios; the rest go direct.
**Structure options:** single; scaled (persist saga state); layered by complexity; per client type (BFF); per subdomain (Hierarchy); per use case (tends to integration hell).

**Variants:** API Composer / Scatter-Gather / MapReduce (parallel fan-out, often declarative), Process Manager (stateful, multi-step, branching), Saga (distributed transaction: atomically consistent with do/undo pairs, or eventually consistent with retries), Integration Service, API Gateway, Event Mediator, ESB.

**Control vs processing:** backends can replicate stateless orchestrators; a control orchestrator holds system state and resists replication.
