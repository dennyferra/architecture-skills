# Hexagonal Architecture (Ports and Adapters)
**Shape:** business logic core; each external dependency sits behind an adapter that translates to an interface **defined in the core's terms**.

**Gives:** replaceable vendors, portability, testing with stubs/mocks, deterministic replay, business programmers ignore vendor APIs.
**Costs:** boilerplate, interfaces designed early, lost optimizations (though each adapter is a good place to optimize).
**Pitfall:** a leaky abstraction whose contract mirrors one vendor.

**Use when:** medium or large long-lived components, cross-platform, uncertain technology choices, heavy testing needs.
**Avoid when:** little business logic, throwaway code, quick start, low latency.

**Driving (primary) side:** clients call in: Separated Presentation, Open Host Service.
**Driven (secondary) side:** you call out: Anticorruption Layer, HAL/OSAL/DAL, Pedestal (a driver per hardware part).
**Adapter placement:** next to the external component if you own it (fewer messages), else next to the core.

**UI family**
- MVP/MVVM/MVA/Document-View: input and output through the same layers. MVVM keeps view state in a ViewModel.
- MVC/ADR/MVC2: separate input (controller) and output (view).

**Related:** Onion (domain model below domain services), Clean Architecture, DDD-style (application loads aggregates via a repository, domain stays database-free), Cell (a cluster of services behind a gateway, synchronous inside and asynchronous between).
