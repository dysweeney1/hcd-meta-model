# HCD Meta Model

Shared sources, definitions, methods and working rules for data and reporting at Alameda County Housing and Community Development (HCD).

This repository is the common reference for HCD reporting projects. It records which sources we use, how we define and transform them, how figures move into published products, and the rules staff and large language models (LLMs) follow when they produce figures. Its purpose is consistency: the same concept should carry the same definition, source and date in every report, dashboard, deck and memo.

Maintainer: Dylan Sweeney, Policy and Programs Manager, HCD.

## How to use it

**With an LLM.** Give the assistant the link to `AGENTS.md` and to the project file you are working on. Any assistant that can read a web page can read the raw files:

- `https://raw.githubusercontent.com/dysweeney1/hcd-meta-model/main/AGENTS.md`
- `https://raw.githubusercontent.com/dysweeney1/hcd-meta-model/main/projects/<project>.md`

For a ChatGPT custom GPT, a Claude Project or Copilot, paste `AGENTS.md` and the project file into its instructions, or attach them. `llms.txt` lists every file with its raw link.

**As a person.** Start with `AGENTS.md` for the rules, then the registries in `registry/` and the method notes in `methods/`.

## What is here

| Path | Contents |
|---|---|
| `AGENTS.md` | Instructions for any LLM or analyst working on an HCD reporting project. Read first. |
| `standards/` | Data rules, writing style, charts and design. |
| `registry/sources.csv` | Every source in use: publisher, vintage, link, what it is used for, steward. |
| `registry/definitions.csv` | Shared concepts, the measure HCD has adopted for each, alternatives in use, and the date of each ruling. |
| `registry/methods.csv` | Index of transformations and models, with inputs and the method note that documents each. |
| `methods/` | One note per method or model. |
| `projects/` | One instruction file per project, plus a template. |
| `logs/CHANGELOG.md` | Dated record of changes to sources, definitions, methods and rules, for anyone who relies on them. |
| `llms.txt` | Index of files with raw links, for LLMs. |
| `skills/hcd-meta-model/SKILL.md` | A Claude skill that loads these rules; can be added as a skill or adapted for other assistants. |

## What is not here

This repository is public. It holds rules, public sources and methods only. Internal records stay inside the County:

- Figures computed from internal systems (ALIGN, County loan records, Auditor-Controller reports, payroll compliance systems), the registry of products and where each figure appears, and the discrepancy and rulings log are kept in the HCD Meta Model folder on County Google Drive.
- No personal information, applicant or tenant data, or draft figures belong here.

When a public file refers to an internal record, it names the record and its owner without reproducing it.

## How changes are made

1. Propose a change by opening an issue on this repository or by contacting the maintainer.
2. The steward of the affected item rules on it. Discrepancies between sources are never settled by an LLM or by whoever notices them; both values are logged and the steward decides.
3. The change is made, given a dated entry in `logs/CHANGELOG.md`, and noted in the affected registry rows. Rows are marked superseded, not deleted, so older products can still be traced.

To be notified of changes, use **Watch** on this repository.
