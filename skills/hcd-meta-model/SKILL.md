---
name: hcd-meta-model
description: Use for any Alameda County HCD reporting, data, dashboard, deck, memo or model work that produces or uses figures: loads HCD's shared sources, definitions, methods and project rules first.
---

# HCD Meta Model

Alameda County Housing and Community Development (HCD) keeps one shared reference for sources, definitions, methods and working rules, so every product states the same concept the same way. Use it before producing or changing any HCD figure, chart, report, dashboard, deck, Board letter or memo.

Repository: https://github.com/dysweeney1/hcd-meta-model
Raw base for reading files: `https://raw.githubusercontent.com/dysweeney1/hcd-meta-model/main/` (index of every file: `llms.txt`)

HCD staff also have an internal registry (products, figures and where they appear, rulings, open issues, change notices) in the County Drive folder "HCD Meta Model". Read it if you have access.

## Steps

1. **Load the rules.** Fetch `AGENTS.md`, then `projects/<project>.md` for the work. If no project file fits, use `projects/_template.md` and say one should be created. Fetch `standards/data-rules.md` and `standards/writing-style.md`; fetch `standards/charts-and-design.md` before any chart, map or slide.
2. **Look up what you will use** in `registry/definitions.csv`, `registry/sources.csv` and `methods/`.
3. **Check for changes** in `logs/CHANGELOG.md` since the product was last built.
4. **Do the work under the rules:** each figure from its owner with its date; every basis stated; discrepancies recorded with both values for the steward, never resolved by you; estimates labeled; systems of record read only; no internal records or personal information in public files.
5. **Record what changed:** draft registry changes and a dated `logs/CHANGELOG.md` entry (what changed, old and new values, who ruled, products to update).
6. **Close the session** with what changed, new versions, products to update and open flags.

If the repository cannot be reached, say so and do not invent its contents.
