# Layered Services
**Shape:** subdomain services, each internally layered. An implementation of Services, Pipeline or Monolith. Layers inside a service scale independently.

**Three-Layered (orchestrated):** likely the most common backend. Application layers call each other, so they become mutually dependent; domain code stays isolated. If coupled: merge application layers into one Orchestrator, share databases, or go Sandwich; or use CQRS Views / Query Service.

**Two-Layered (choreographed):** domain layers form a Pipeline; use-case logic lives in the event wiring, outside any service's code. If coupled: merge logic or databases, or add derived views.

**CQRS:** separate write (OLTP) and read (OLAP) paths joined by data replication. Use when reads and writes share no model and have different forces. Costs: replication lag and complexity. Read side scales easily. Usually needs a gateway to split the traffic.
