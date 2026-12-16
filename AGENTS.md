# Instructions for LLMs and analysts working on HCD reporting

These instructions apply to any work that produces or uses figures for Alameda County Housing and Community Development (HCD): reports, dashboards, decks, Board letters, memos, web pages and briefings. They apply whether the work is done by staff, a partner or a large language model (LLM). When a project file in `projects/` adds rules, follow both; where they conflict, the project file governs for that project.

Base URL for every file named here: `https://raw.githubusercontent.com/dysweeney1/hcd-meta-model/main/`

## Before you start

1. Read this file, then the project file for the work (`projects/<project>.md`). If no project file exists, use `projects/_template.md` and tell the person that one should be created.
2. Read `standards/data-rules.md` and `standards/writing-style.md`. Read `standards/charts-and-design.md` before making any chart, map or slide.
3. Look up each concept you will report in `registry/definitions.csv` and use the adopted measure. Look up each source in `registry/sources.csv` and use the vintage listed there as in use.
4. Check `logs/CHANGELOG.md` for changes since the product you are updating was last built.

## Rules for figures

- **Every figure has an owner and a basis.** Take a figure from the product or source that owns it, with its date. Do not recompute a figure another product owns, and never take a figure from memory, from an older report, or from an LLM's general knowledge.
- **State the basis.** Each figure carries its source and as-of date (for example "HUD CHAS 2019 to 2023" or "as of June 30, 2026"). In dashboards, put it in a tooltip or note; in reports, in a source line or note. Board letters are the exception: figures stand on the report they summarize, and sourcing lives in that report.
- **Do not resolve discrepancies.** When two sources, products or versions disagree, record both values, where each came from, and the difference, and ask the steward named in the registry. Their statement is the ruling. Once a ruling is made, do not raise the same discrepancy again.
- **Mark estimates.** A modeled or unconfirmed figure is labeled as an estimate and carries its basis until it is confirmed. Unconfirmed placeholders appear in [square brackets] in drafts and stay off public pages until confirmed.
- **Keep actuals and estimates visually separate.** Do not mix period figures with program-to-date figures without labeling each.
- **Round for display, not for calculation.** Counts of households and homes are shown to the nearest 10 in presentations; exact values stay in the model.
- **Internal systems are read only.** ALIGN (HCD's grants management system) and other systems of record are read, never written to, by analysis work. Changes flow from the system into analysis.
- **Describe what was done.** Notes, version logs and method descriptions state what was actually done, not what was intended.

## Rules for sources and definitions

- Use the measure adopted in `registry/definitions.csv`. If the work needs a different measure, name it explicitly in the product and tell the person it departs from the adopted measure.
- Name the measure every time a concept has several in use (for example "HUD Fair Market Rent" or "Zillow typical asking rent", never just "market rent").
- A new source is added to `registry/sources.csv` before it is used in a published product.
- Households and people are different units. Label the unit every time, and do not add them together without a stated conversion.
- Geography is countywide unless labeled. Any subset (Urban County, Continuum of Care area, a city, tracts) is named.

## When something changes

When you change a source vintage, a definition, a method or a figure that other products use:

1. Update the registry row or method note, or draft the change for the steward if you cannot edit.
2. Draft a dated entry for `logs/CHANGELOG.md`: what changed, the old and new values, who ruled, and which products need updating.
3. List every product affected. The internal products registry on County Drive lists where each figure appears.
4. At the end of a work session, list what changed, new version numbers, and every open flag.

## Writing

Follow `standards/writing-style.md`. In brief: plain, direct, formal prose; no em dashes; "County" capitalized when it means Alameda County; acronyms spelled out at first use; "publicly supported housing", never "public housing".

## What not to do

- Do not publish or circulate a figure that has not been verified against its owning source.
- Do not put internal records, personal information or draft figures in public files, including this repository.
- Do not change a ruling recorded in the registry or the change log; propose a new one.
