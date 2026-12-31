# Proxy
**Shape:** a layer between a system and its clients that pre-processes or routes requests.

**Jobs:** isolation, protocol translation, routing, offloading cross-cutting concerns (auth, TLS, logging).
**Costs:** extra hop (except a warm cache), single point of failure unless replicated.

**Variants**
- Transparency: Full Proxy (handles every message) vs Half-Proxy (sets up the connection, then steps out).
- Placement: standalone, Sidecar (beside the service), Ambassador (beside the client).
- Firewall, rate limiter (reject), throttling (queue).
- Response Cache: read-through, write-through, write-behind; sharded or replicated.
- Load Balancer (identical instances) vs Sharding Proxy (data-specific) vs Cell Router (region).
- Reverse Proxy / Ingress / Dispatcher: routes to different services.
- Adapter / Anticorruption Layer (owned by consumer) / Open Host Service (owned by supplier) / Repository / Driver / abstraction layers.
- API Gateway: protocol Gateway plus Orchestrator.
- User Interface is a proxy translating for humans.

**Evolves by:** stacking more proxies, or one stack per client type (Backends for Frontends).
