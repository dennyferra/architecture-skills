# Monolith
**Shape:** one block with no internal interfaces. Root of all metapatterns: every component elsewhere is either monolithic or encapsulates another pattern.
The book means "no modularity", not "single deployment unit".

**Gives:** fastest start, easy single-step debugging, best latency and cost per core, self-consistent state.
**Costs:** degrades as it grows, hard for multiple teams, cannot scale parts, cannot satisfy conflicting forces, any failure takes down everything.

**Use when:** tiny project (< ~10k lines, stable requirements), prototype in an unfamiliar domain (wrong module boundaries are worse than none), ultra-low latency, squeezing the last 5% of performance, out of time and money.
**Avoid when:** conflicting NFRs, long-lived project, > ~100k lines, several teams, fault tolerance, outgrowing one machine, multiple devices.

**Variants by execution model**
- Reactor: a thread per task, blocking calls. Simple default; contention, deadlocks, memory cost.
- Proactor: one thread, non-blocking handlers. Real-time and reactive; fragmented, hard to debug.
- Half-Sync/Half-Async (coroutines, fibers): imperative style at near-Proactor cost.
- (Re)Actor-with-Extractors: alternate a read-only query phase (plan) and a command phase (mutate own state). Lock-free simulation of interacting objects (games).

**Misnomers:** Modular Monolith is a kind of Services. Layered Monolith is Layers. Distributed Monolith is coupled SOA/Services with the drawbacks of both.

**Evolves to:** Shards (scale), Layers (differing qualities/tech), Services or Pipeline (team size), Plugins / Hexagonal / Scripts (customize).
