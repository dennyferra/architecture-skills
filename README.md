# architecture-skills

Two Claude Code skills:

- `architecture-patterns`: which pattern fits a design or refactoring, with trade-offs.
- `architecture-audit`: what an existing codebase's architecture is, where it drifts and whether it fits.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), for Claude Code, in your user folder:

```sh
npx skills add dennyferra/architecture-skills --skill '*' -g -a claude-code
```

Install both skills: the audit reads the pattern catalog from its sibling folder.

### From a clone

Both folders must sit side by side in `~/.claude/skills/` (the audit reads the pattern catalog). On Windows, from this repo:

```powershell
foreach ($n in 'architecture-patterns','architecture-audit') { New-Item -ItemType Junction -Path "$HOME\.claude\skills\$n" -Target (Resolve-Path $n) }
```

## Attribution

The pattern catalog is condensed from *Architectural Metapatterns: The Pattern Language of Software Architecture* v1.2.1 by Denys Poltorak (editor Lars Noodén), available at <https://metapatterns.io/> and licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0).

Changes made: the summaries in `architecture-patterns/` are condensed and reorganized; `architecture-patterns/references/book/` holds chapter text extracted from the PDF, split into files, without diagrams and with some appendices left out. The drift signs and audit workflow in `architecture-audit/` are not from the book.

The author and editor have not reviewed or endorsed this repository. The book's material is provided as-is, without warranties, as set out in Section 5 of the license.

## License

This repository is licensed under CC BY 4.0. See [LICENSE](LICENSE).
