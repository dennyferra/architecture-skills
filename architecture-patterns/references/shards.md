# Shards
**Shape:** several functionally identical instances with little or no intercommunication.
(Mesh is the sibling where instances communicate heavily.)

**Gives:** scalability, often redundancy and locality.
**Costs:** whole-system state is hard to synchronize; deploy/update effort. Cross-shard work needs either tolerated inconsistency or slow distributed transactions.

**Variants by state**
| Kind | State | Notes |
|---|---|---|
| Sharding / Partitions / Multitenancy / Amazon Cells | each owns a slice | hash the key; needs a Sharding Proxy, client Ambassador, published hash function, or shard-to-shard forwarding |
| Replicas | same data everywhere | throughput, failover, request hedging; keeping them in sync is the hard part |
| Stateless pool / Lambdas | none between requests | Load Balancer; usually a Shared Repository that then limits scale |
| Create on Demand / Actors | per session | responsive and elastic; slower session setup, external persistence |

**Isolation ladder:** threads (locks) -> processes (fault isolation) -> distributed (full scale, no shared state).

**Use when:** high or variable load, hardware failure survival, tail latency (hedge to replicas), regional locality, canary releases.
**Avoid when:** instances must modify the same data. Control logic that needs one model of the whole system cannot be sharded.

**Sharing data:** move all of it (or only the coupled part) into a Shared Repository; use Space-Based Architecture if collisions are tolerable; or give the coupled data to one single-instance service.
**Sharing logic:** Middleware, Sharding Proxy, Orchestrator, or a split-off service.
