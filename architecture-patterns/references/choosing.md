# Choosing and evolving an architecture

Everything is a balance of **cohesion** (debuggability, data consistency, analytics, latency) against **decoupling** (variability, location, team structure). Some forces flip with size: clarity, velocity, throughput, security. Every split adds components and rules.

## By size
| Effort | Starting point |
|---|---|
| About a day | Monolith |
| About a person-month | Layers |
| Larger | at least partial split into subdomain modules/services (Sandwich is cheap) |
| Very large | SOA or Cell-Based |

Layers rarely support more than 3 teams. If teams will grow, set boundaries early but keep them in one process until distribution is required.

## By domain
Hierarchical -> Hierarchy. Stepwise data -> Pipeline. Many cross-subdomain use cases -> Orchestrator. Everything needs all the data -> Shared Repository or Space-Based. Independent subdomains -> modules or services.

## By requirement
- Throughput: Shards, replicas, Space-Based, Polyglot Persistence, Pipeline.
- Uneven load: Nanoservices, Service Mesh, Space-Based.
- Fault tolerance: replicate everything including data; Actors or Mesh.
- Low latency: first response near the input (MVP/MVC, strategy injection, Hierarchy).
- Customization: Plugins. Decade-long life: Hexagonal. Brokering resources: Microkernel.
- Less team interdependence: Anticorruption Layer, Open Host Service, CQRS View.
- Deep analytics across a large system: Data Mesh.

## Life cycle
Proof of concept: Monolith. Prototype: Layers or Hexagonal. Feature growth: split by subdomain. Production: merge what proved coupled, split what outgrew its team. Support: flexibility collapses back toward Layers. Expect to move both ways; rewriting a component is often cheaper than refitting it.

Step-by-step evolution options for each pattern: `book/31e-appendix-e-evolutions.txt`.
