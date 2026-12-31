# Drift signs

These checks are our own, derived from each pattern's definition. They are **not** from the book and are leads to verify, not verdicts.

| Pattern | Sign | How to check |
|---|---|---|
| Monolith / any | grab-bag modules, dependency cycles, a few files changed by everything | import graph; `git log --name-only` for hot and co-changing files |
| Layers | lower layer imports an upper one; business rules in UI, controllers or SQL; closed layer bypassed | search imports against the intended direction |
| Services / modular monolith | importing another module's internals; reading or writing another's tables; features that always change several modules; shared "common" holding business rules | imports, migrations and queries per owner, co-change history |
| Distributed services | must deploy together; long synchronous call chains; retried calls without idempotency; no timeouts | deploy config, client code |
| Pipeline / event-driven | replies sent back upstream; event loops; step needing another step's private state; no path for failed messages | trace publishers and subscribers |
| Hexagonal / Cell | core imports vendor SDK, ORM or framework types; port shaped like one vendor's API; adapters calling each other; no test substitute for a port | imports in the core folder, interface signatures, tests |
| Orchestrator | business rules inside it; services also calling each other for the same flows; multi-step writes with no compensation or retry | read the longest use cases |
| Proxy / Gateway | domain logic in gateway or proxy config | routes, middleware |
| Shared Repository | several writers of the same data with conflicting invariants; schema changes breaking others | grep writes per table |
| CQRS / derived stores | read side written directly; reads needing fresh data served from a lagging copy | write paths to the read store |
| Plugins | core branching on specific plugin names; plugins reaching into core internals | search plugin identifiers in core |
| Backends for Frontends | same logic copied across backends | compare handlers |
| Sandwich / Vertical Slice | domain modules calling each other heavily; one table written by several slices | imports, writes |
| Middleware / Mesh | handlers that break on duplicate or reordered messages | consumer code |

No sign here for a pattern you found? Derive one from its "Shape" line and say you did.
