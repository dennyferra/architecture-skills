# Middleware
**Shape:** a low layer providing communication between components, often also managing their instances. Usually third party and often left off diagrams.

**Gives:** services need not track each other's instances; transparent scaling, delivery and recovery.
**Costs:** latency, possible single point of failure, may not fit every communication need (specialized second middleware or direct bypass channels).

**Choose along these axes**
- Addressing: channels (1:1), actors/mailboxes (n:1), pub/sub (1:n), gossip (n:n).
- Flow: notification, request/confirm, RPC.
- Delivery: exactly once (slow, transactional), at least once (handlers must be idempotent), at most once, at will (streaming media).
- Structure: broker, mesh, or OS/runtime (microkernel).

**Variants:** Persistent Event Log / Shared Event Store (replay, but event schema couples everyone), Service Mesh (sidecars), Message Bus (adapter per protocol), Event Mediator (middleware + orchestrator), Enterprise Service Bus (bus + mediator; historically overgrown).

**Use when:** many instances, dynamic scaling, blue-green or canary, unreliable components. **Bypass it** on critical real-time paths.
