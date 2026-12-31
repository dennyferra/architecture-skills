# Layers
**Shape:** one component per level of abstractness. The default way to start a project.

**Gives:** quick start, easy debugging inside a layer, team per layer, layers can differ in language, deployment, scaling and hardware; business-free layers are reusable.
**Costs:** the business-logic layer still grows into monolithic hell; does not resolve conflicts between subdomains; blocks cross-layer optimization.

**Typical roles (top to bottom):** interface (UI/API/SPI) -> application (use cases, or event integration) -> domain (business rules) -> generic libraries -> communication -> persistence -> OS/hardware. Real systems merge these coarsely.
**Named forms:** Entity-Control-Boundary; DDD layers (presentation, application, domain, infrastructure); three tiers (frontend, backend, database; tiers are deployment, layers are code); embedded stacks (HMI, SDK, HAL, firmware).

**Dependencies:** upper depends on the more stable lower layer. For polymorphic lower layers, the upper layer defines an SPI (dependency inversion). Closed layers hide what is below; open layers allow skipping (smaller, but callers learn two APIs).

**Cutting interlayer chatter:** caching a model of lower layers, aggregation, batching, strategy injection (push a hook down).
**Isolation ladder:** in-process calls -> async in-process messaging -> process per layer -> distributed tiers. Stop when the next step costs more than it gives.

**Use when:** small/medium code (< ~100k lines), specialized teams, hardware-specific deployment, independent scaling.
**Avoid when:** large projects (more than about 3 teams), real-time decisions that cannot cross layers.

**Evolves to:** Sandwich / Event-Driven / Hierarchy (size), Space-Based or Polyglot Persistence (performance), Plugins / Hexagonal / Backends for Frontends (flexibility).
