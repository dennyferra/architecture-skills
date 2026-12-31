# Service-Oriented Architecture
**Shape:** 3-4 layers, each split into services (business process, entity, utility); anything may call anything below. OOP-style reuse, distributed.

**Gives:** huge codebases, many teams, fine-grained scaling.
**Costs:** very poor latency, hard to debug and test, high DevOps load, interdependent teams. Widely reused components freeze or bloat, then get duplicated, defeating reuse.

**Fits:** huge projects, or many specialized hardware devices interacting in complex ways.
**Avoid for:** fast-paced work, latency, high availability, frequently updated safety-critical systems.

**Forms:** Distributed Monolith, Enterprise SOA with ESB, Domain-Oriented Microservice Architecture (SOA of Cells; Uber grouped 2200 services into 70 domains).

**Escaping it (strangler fig, gradually):** duplicate utility services into their users (or sidecars); move ESB orchestration into explicit Orchestrators (one, per client, or per subdomain); unbundle the protocol adapters.
