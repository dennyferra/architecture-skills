---
name: architecture-patterns
description: Software and systems architecture reference based on Denys Poltorak's "Architectural Metapatterns". Use when designing or refactoring and choosing an architecture, deciding module or service boundaries, splitting or merging a monolith, picking orchestration vs choreography vs shared data, addressing scaling, latency, coupling or vendor lock-in, or explaining a named pattern (microservices, CQRS, hexagonal, saga, event-driven, service mesh, BFF, SOA, plugins). For auditing an existing codebase use architecture-audit. Not for code-level refactoring or UI styling.
---

# Architectural metapatterns

## How to use
1. Establish the forces first: size, team count, domain coupling and familiarity, latency, load, fault tolerance, expected lifetime. Ask if they are unknown and change the answer.
2. Pick candidates from the tables below, then read only those files in `references/`.
3. Recommend the simplest option that meets the forces. State what it costs and what would trigger the next step.
4. For more depth, search `references/book/` (full chapter text). For trade-off questions across patterns read `references/choosing.md`.

## Symptom to pattern
| Situation | Read |
|---|---|
| Starting a project, unknown domain | monolith, layers |
| Codebase too big, teams colliding | services, sandwich, hierarchy |
| Services too chatty or coupled | layered-services, orchestrator, hexagonal-architecture (Cells), sandwich |
| Use cases span many services | orchestrator |
| Stream, batch or step processing | pipeline |
| Needs more throughput or uptime | shards, mesh, polyglot-persistence |
| Database is the bottleneck | polyglot-persistence, shared-repository |
| Services need each other's data | shared-repository, polyglot-persistence |
| Instances and messaging hard to manage | middleware, mesh |
| Auth, TLS, routing, caching repeated | proxy |
| Very different client types | backends-for-frontends |
| Vendor lock-in, untestable logic, MVC/MVVM | hexagonal-architecture |
| Customer or platform customization | plugins |
| Many apps sharing resources, scripting | microkernel |
| Many reused services, ESB | service-oriented-architecture |

## All files in references/
- Basic: monolith, shards, layers, services, pipeline
- Extensions: middleware, shared-repository, proxy, orchestrator, sandwich
- Fragmented: layered-services, polyglot-persistence, backends-for-frontends, service-oriented-architecture, hierarchy
- Implementation: plugins, hexagonal-architecture, microkernel, mesh
- General: foundations (forces, integration styles, kinds of software), analysis (latency, data sharing, ambiguous terms), choosing (selection and life cycle)

(All end in `.md`.)

## Attribution
Condensed and reorganized from *Architectural Metapatterns: The Pattern Language of Software Architecture* v1.2.1 by Denys Poltorak (editor Lars Noodén), licensed CC BY 4.0. Summaries are adaptations; `references/book/` holds text extracted from the PDF, without its diagrams. "Sandwich" and the taxonomy are the author's, so say so when using terms others may not know.

Source: <https://metapatterns.io/>. License: <https://creativecommons.org/licenses/by/4.0/>. Not endorsed by the author.
