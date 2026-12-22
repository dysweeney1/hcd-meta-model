# Project: ALIGN

Steward: Dylan Sweeney, Policy and Programs Manager, HCD
Status: active (live since July 1, 2026)
Last updated: December 22, 2026

Read `AGENTS.md` first. This file adds the rules for this project only.

## Purpose and audience

ALIGN, the Alameda County Local Integrated Grants Network, is HCD's grants management system, built on Salesforce. It replaced City Data Services on July 1, 2026 and brings applications, invoicing, reporting, compliance and document submission into one system, with a portal for funded partners and vendors. It is the center of HCD's data model: required reporting drives what it collects, and analysis products read from it.

## Role in the meta model

- ALIGN is a source of record (SRC-ALIGN). It is read only for analysis: data flow from ALIGN into dashboards, reports and models, never back.
- ALIGN is the source of truth for homes and affordability levels in developments HCD funds (ruled December 22, 2026). Products are updated to match it, with the date of the read.
- ALIGN is intended to govern commitments and funding sources once those records are complete. Until then SRC-CAPITAL governs them (ruled December 22, 2026).
- Other figures read from ALIGN enter published products by ruling, with the date of the read. For those figures, ALIGN operating records are not a reporting basis until a product that owns the figure adopts them.
- An incomplete record is completed in ALIGN by program staff, not filled in by analysis work.

## Products

| Product | Type | Notes |
|---|---|---|
| ALIGN system and partner portal | System of record | Internal; partner portal by license |
| ALIGN introduction materials for partners and vendors | Decks and guides | ALIGN has its own brand, separate from the HCD brand |

## Project rules

- Read ALIGN through the read-only connector or exports; never write to it from analysis work.
- Record the date and time of every read used for a figure.
- Partner-facing views (portal screens) are included in review materials.
- Keep personal information and partner financial records out of any public product, including this repository.

## Open items

- Steward to complete: list of ALIGN objects and fields used by each reporting product, and the owner of each.
- Integration questions under study (Homeless Management Information System, Doorway income verification, regional use) are recorded here when decided.
