# Cross-cutting analysis

## Sharing functionality or data
1. Deploy together: fast, simple, messy.
2. Dedicated shared service: slow, less reliable.
3. Delegate to another layer (proxy or middleware logs for you): easy but generic.
4. Copy per user (sidecar, data grid, shared library): fast and reliable, hard to keep in sync.

## Decoupling between subdomains
| Where | Commands (OLTP) | Queries (OLAP) |
|---|---|---|
| Consumer side | Anticorruption Layer | CQRS View |
| Provider side | Open Host Service | Reporting Database (Data Mesh) |
| Coordinator | Orchestrator | Query Service |

Dependency inversion: define an SPI if you can make suppliers obey it; write adapters if they will not.

## Latency toolbox
- Shortcut: early response (firewall, cache, ack-then-process), local reaction in low-level nodes, bypass channels, Half-Proxy, open layers.
- Co-locate: client-side logic, Ambassador, Sidecar, actor placement, Monolith.
- Precompute: in-memory data, caches, materialized views, search indexes.
- All at once: inject decision logic plus data where events arrive (Ambassador Plugin, HFT on FPGA).
- Avoid blocking and sharing: Proactor, shards, actors.
- Other: parallel fan-out, request hedging (tail latency), shared memory, archive old data.

## Read/write separation is broader than CQRS
Read replicas, response cache, in-memory control model, OLAP/OLTP, MVCC, time-phased read/write (actor-with-extractors), Data Mesh.

## Ambiguous names: ask which is meant
- Monolith: tightly coupled code (this book) vs single deployment unit.
- Reactor: often actually a Proactor.
- Microkernel: OS-style mediator (this book) vs plugin architecture (Richards/Ford).
- Domain service: DDD domain layer vs a whole bounded-context service.
- Service-Based Architecture: anything made of services vs coarse subdomain services.
- Front Controller: web request dispatcher vs status-tracking first stage of a pipeline.
- Cell: WSO2 group of services behind a gateway vs Amazon regional full-system shard.
- Nanoservices: no agreed definition.
