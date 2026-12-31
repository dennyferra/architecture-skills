# Mesh
**Shape:** interconnected shards forming a distributed layer, usually middleware; business code runs on top of each node.

**Gives:** no single point of failure, self-healing, dynamic scaling, off the shelf.
**Costs:** administration and security overhead, performance, engine hard to debug. **Messages can be duplicated or lost; code must handle it.** Node protocol must stay compatible across versions.

**Use when:** elastic scaling, high availability, very large networks. **Avoid** for low latency, security-critical, or quick-and-dirty work.

**Structure:** pre-wired or ad hoc; fully or partly connected; identical or specialized nodes.
**Forms:** peer-to-peer, leaf-spine, actor systems, Service Mesh (control plane plus data plane with sidecars), Space-Based Architecture (mesh with a data grid; resolve writes by async conflicts, sync propagation or write ownership).
