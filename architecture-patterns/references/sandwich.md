# Sandwich (the author's own name)
**Shape:** shared integration layer on top, subdomain services/modules in the middle, shared data layer below. Halfway between Layers and Services.

**Gives:** multiple teams with little operational burden, many evolution paths.
**Costs:** no aggressive optimization, low fault tolerance, shared layers can bottleneck.

**Use when:** medium project with complex domain logic; a sensible pragmatic default with no unusual forces; data-centric domains.
**Avoid when:** huge systems, very many use cases, demanding elasticity, latency or flexibility.

**Invocation:** orchestration (usual), data change notifications, rarely pub/sub.
**Occurs as:** Service-Based Architecture, CQRS (write model vs read model over one DB), Vertical Slice Architecture (slice per use case; only one feature writes a given table), Space-Based Architecture, Blackboard, Nanoservices, replicated load-balanced services.

**Evolves:** merge or split domain services freely; data layer to shards, replicas, private or polyglot stores; fat integration layer to services, BFF, layers or Hierarchy.
