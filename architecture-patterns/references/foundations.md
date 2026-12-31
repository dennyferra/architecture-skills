# Foundations

**Diagram axes:** abstractness (vertical), subdomain (horizontal), sharding (depth). Dividing a Monolith along them gives Layers, Services and Shards; all architectures combine these.

**Modules:** prefer low coupling and high cohesion. Splitting a cohesive cluster yields two parts each nearly as complex as the whole. Modules add operational complexity; nesting hides them but prevents reuse (then you forward the API or duplicate the module).

**Forces** (NFRs plus business reality) drive architecture; conflicting forces drive decomposition. Each step of isolation decouples more qualities and costs more:
modules -> asynchronous -> distributed.
Rules: do not over-isolate, keep cohesive logic together, keep chatty components together.

**Four kinds of software**
| Kind | Traits | Usual patterns |
|---|---|---|
| Control (real-time, hardware) | never blocks, in-memory model of the controlled system | Actors, Proactor, Mediator, Pedestal, Hierarchy |
| Interactive (soft real-time, user) | immediate feedback | MVP/MVVM/MVC, State, Command |
| Streaming (raw data) | stepwise transforms | Pipes and Filters, Event-Driven, Data Mesh |
| Computational (long run) | parse, execute, output | Interpreter, Facade, Process Manager |

## Integration styles
| Style | Shared | Best for | Weakness |
|---|---|---|---|
| Orchestration | active component with use-case logic | complex, coupled, still-evolving (sub)domains | latency, orchestrator growth |
| Choreography | nothing; a chain of events | weakly coupled, few simple use cases, high throughput, users not waiting | unintelligible as scenarios grow; error handling becomes architecture |
| Shared data | passive data | data-centric, stable model | schema and vendor hard to change |

Common advice: choreography **between** bounded contexts, orchestration or shared data **inside** them (gives Cell-Based Architecture).
Mutual orchestration (services calling each other) couples everything; layering confines it to application layers.
