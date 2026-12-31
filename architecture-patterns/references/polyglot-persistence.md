# Polyglot Persistence
**Shape:** several data stores with different roles or technologies.

**Gives:** performance per access pattern, load spread, conflicting forces satisfied.
**Costs:** expertise and DevOps work, more failure points, consistency is slow or eventual (replication lag).

**Independent data:** private plus one shared database for only the coupled data; specialized engines; files and CDN.
**Derived from a system of record** (fed by change data capture, the application, an event stream or an indexer):
read-only replicas; Cache-Aside; Memory Image / Materialized View (event sourcing); Reporting Database (same service) vs CQRS View (another service's events); Query Service (joins many services); Data Warehouse (unified schema) and Data Lake (raw); external search index; historical archive.

**Use when:** high load, low latency reads, event sourcing, needing other services' data without calling them.
**Avoid when:** small project, strict high availability, users must read their own writes without extra handling.
