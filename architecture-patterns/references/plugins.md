# Plugins
**Shape:** core logic plus attachable modules that customize behaviour.

**Gives:** customization, product lines, platform-specific code, plugins in another language or DSL.
**Costs:** combinatorial testing, some performance, good SPIs are hard to design and can later only be extended.

**Kinds:** true Plugin (low-level function behind an SPI), Extension (changes use cases), Addin (deep access to internals), Addon (wraps the public API from outside), Ambassador Plugin (another team's logic run inside your service, removing a remote call; feed it data through your event stream).
**Dimensions:** direction (input, output, controller, processor); built-in, loaded at startup or at runtime; function, aspect or module; 1, 0..1 or 0..n instances; binary, DSL or remote.

**Use when:** product lines, frameworks, per-platform or per-tenant differences. **Avoid** for highly optimized code.
Note: the "Microkernel" of Richards and Ford is this pattern, not this book's Microkernel.
