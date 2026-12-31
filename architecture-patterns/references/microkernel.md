# Microkernel
**Shape:** a thin core mediating between consumers (applications, via its API) and resource providers (implementing its SPIs). Middleware to the apps, orchestrator to the providers.

**Gives:** replaceable providers, sandboxed apps, platform independence, parts testable alone.
**Costs:** API and SPIs very hard to change, overhead, latency unpredictable when resources run short.

**Use when:** many applications share independent, complex-to-manage resources; frameworks over several libraries; scripting or DSLs.
**Avoid when:** providers are coupled.

**Forms:** operating system, software framework, hypervisor, container orchestrator, distributed actor runtime, interpreter, configuration file, Saga engine, AUTOSAR Classic.
