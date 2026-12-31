# Backends for Frontends
**Shape:** a dedicated Proxy and/or Orchestrator per client type over shared core services.

**Gives:** clients independent in protocol, workflow and technology; smaller cohesive integration code.
**Costs:** **no good place to share functionality**, more DevOps.

**Which piece per client:** differing protocols only -> Gateway per client with a shared Orchestrator; differing workflows -> Orchestrator per client; both -> pair or API Gateway.
**Use when:** several protocols or UI teams, drastically different workflows (user vs admin, OLTP vs OLAP).
**Avoid when:** clients are mostly alike; handle differences with ordinary code (strategies, factories) in one codebase.

**Evolves:** merge back into one Orchestrator, add a shared orchestration layer or integration services, share libraries via sidecars.
