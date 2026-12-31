# Hierarchy
**Shape:** a tree; each component talks only to its parent and a few children.

**Gives:** arguably the best distribution of responsibility; easy to replace or mock leaves; subtrees fail independently.
**Costs:** latency, hard debugging of global cases, interfaces fixed up front, slow start. **Few domains are truly hierarchical.**

**Use when:** large or huge project with a hierarchical domain, device fleets (IIoT), heavy customization.
**Avoid when:** siblings need to interact a lot, quick start, low latency.

**Children:** polymorphic (same SPI) or functionally distinct. Parents own the interfaces.
**Unload the root:** aggregate reports upward, delegate control loops downward, direct leaf-to-leaf channels.

**Forms:** Top-Down (orchestrator of orchestrators, PAC, HMVC; protocol parsers, building automation), Bottom-Up (bus of buses, network of networks), In-Depth (Cell-Based Architecture in the WSO2 sense, Vertical Slice Architecture).
