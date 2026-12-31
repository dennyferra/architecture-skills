---
name: architecture-audit
description: Audit an existing codebase's architecture - identify the patterns it actually follows, find drift from them, and judge whether they fit the project's forces. Use when asked to audit, assess or review the architecture of a repository, service or folder. Not for reviewing a diff or PR, hunting bugs, code style, or designing something new (use architecture-patterns for that).
---

# Architecture audit

Report only: never edit the code under audit.

Pattern descriptions live in `../architecture-patterns/references/` (relative to this skill's folder). If that folder is missing, say so and stop.

## Scope
The whole repository, or the folder or service the user names. For large repos, map the top level first, then go deep on the parts that carry the business logic. Say what you did not look at.

## Steps
1. **Map what is there.** Deployable units, modules, data stores, how parts communicate, dependency direction between modules. Read manifests, entry points, deployment config and imports. Do not trust README or folder names: a `domain/` folder proves nothing.
2. **Name the patterns** at each level (system, then inside each component), each with file evidence and a confidence. "Unstructured" or "mixed" is a valid answer. Read the matching catalog files.
3. **Ask about forces**, once, with questions shaped by what you found: team size and ownership, load, expected lifetime, what hurts today, what is about to change. Also ask whether apparent oddities are deliberate. If nobody can answer, state your assumptions and mark dependent findings.
4. **Check drift** using `drift-signs.md`. Open the files behind every search hit before calling it a finding.
5. **Check fit.** For each pattern: are its known costs hurting here? Are its benefits unused (paying for decoupling that nothing uses)? Would a force in step 3 be better met by something simpler?
6. **Report.**

## Report
Keep it short, in chat; write a file only if asked.
- **What this is:** a few lines naming the architecture, with a small diagram if it helps.
- **Findings,** most consequential first, at most about seven. Each: what and where (file:line), why it matters given the forces, the smallest next step, and whether it is drift (departs from the codebase's own pattern) or fit (the pattern suits the forces badly).
- **Working well:** what to keep.
- **Not checked / assumed.**

## Rules
- A pattern is not a law. A shared database or a layer skip can be a deliberate trade-off; report it only with a concrete consequence here.
- No findings is an acceptable result. Do not pad.
- Small or short-lived projects rarely need more structure.
- For possible moves, read `../architecture-patterns/references/choosing.md` and search `../architecture-patterns/references/book/31e-appendix-e-evolutions.txt`.
