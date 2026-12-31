# Services
**Shape:** one component per subdomain (bounded context). Can be modules or distributed.

**Gives:** very large codebases, team and technology autonomy, per-subdomain qualities and scaling.
**Costs:** global use cases are slow and hard to debug, no good way to share state, operational complexity. **Boundaries are nearly impossible to move later.**

**Use when:** large project, specialized teams, components with very different forces, uneven load.
**Avoid when:** cohesive domain, unfamiliar domain, quick start, low latency across the whole system.

**Isolation ladder** (stop when the next step stops paying)
1. Modular Monolith, direct calls: multi-team, still easy to debug.
2. Async modules / embedded actors: event replay; hard to debug.
3. Separate processes: independent tech and updates; partial failures.
4. Distributed actor runtime: fault isolation, elastic; vendor lock-in.
5. Distributed services: full isolation; highest communication cost, very hard to debug.

**Communication:** direct calls (fast, thread safety), RPC / request-confirm (orchestration; debuggable; needs idempotency for retries), notifications or shared data (choreography; cheap, logic scattered). Avoid cross-service queries with CQRS Views or a Query Service.

**By size:** Domain Services / Service-Based Architecture (a whole subdomain, rarely more than a dozen, often a shared DB) > Microservices (tens to hundreds, no shared DB, usually Service Mesh) > Actors > Nanoservices (one function).
**Internals:** monolithic, layered, hexagonal (recommended for long-lived), scaled, or a Cell (service of services behind a gateway).

**Evolves by:** splitting, merging (when coupled), grouping into Cells; adding Middleware, Service Mesh, Shared Database, Proxies, Orchestrator; turning into a Sandwich.
