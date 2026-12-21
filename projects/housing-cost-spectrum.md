# Project: Housing Cost Spectrum

Steward: Dylan Sweeney, Policy and Programs Manager, HCD
Status: active
Last updated: December 21, 2026

Read `AGENTS.md` first. This file adds the rules for this project only.

## Purpose and audience

A model of Alameda County households by income and housing cost, showing who can afford housing, who is held above the affordability line by public support, and what would change with more or less support. Built for the County Administrator's Legislative Convening on Homelessness and Planning (December 17, 2026) and used in Annual Report 6, Section 1. Its outputs are modeled estimates built on the best available evidence, not forecasts or official counts.

## Products

| Product | Type | Owns |
|---|---|---|
| Housing Cost Spectrum data model | Spreadsheet (internal) | Every spectrum figure |
| The Housing Cost Spectrum, live | Dashboard | No figures of its own; reads the data model |
| Legislative Convening deck | Slides | No figures of its own |
| Behind the Figures | Methods document for partners | No figures of its own |
| Spectrum artboards | Design canvas, including a build row that shows each step | No figures of its own |
| How the model is built | Slides: the build step by step, for analysts | No figures of its own |

## Sources

| Source ID | Used for | Vintage |
|---|---|---|
| SRC-CHAS | Households by band and tenure; cost burden | 2019 to 2023, as published |
| SRC-ACS-5Y | Household size model; burden curves within bands | 2019 to 2023 (with CHAS); 2020 to 2024 (current projection) |
| SRC-HUD-IL | Size factors; income limits for dollar labels | FY2023 with CHAS; 2026 for labels |
| SRC-PSH | Tenant-based vouchers | 2025 |
| SRC-HNE | Affordable homes, 30,731 before 668 Measure A1 supportive homes are moved to supportive homes | As of 2023, by ruling of December 3, 2026 |
| SRC-HT2030 | Supportive homes | Draft, Appendix A |
| SRC-PIT | Homeless residents, sheltered and unsheltered | 2026 |
| SRC-SSI | Top of the homeless income range | 2026 |
| SRC-ZORI | Asking rent if support ended | January to June 2026, $2,790 |

## Definitions and methods

DEF-INCOME-BANDS, DEF-COST-BURDEN, DEF-SUPPORTED, DEF-SUPPORT-PLACEMENT, DEF-MARKET-RENT, DEF-UNITS, DEF-SUPPORTIVE-HOMES. Methods MTH-SPECTRUM (the nine build steps, `methods/spectrum-build.md`), MTH-HHSIZE, MTH-AMI-AXIS, MTH-BURDEN-LAYERS, MTH-SUPPORT, MTH-NO-SUPPORT.

## Project rules and rulings

- December 3, 2026: asking rent $2,790 for now; Point-in-Time Count not labeled preliminary.
- December 7, 2026: "vouchers" means tenant-based vouchers; project-based vouchers counted inside affordable homes; supportive housing outside the Measure A1 portfolio included.
- December 14, 2026: supportive homes are the draft Home Together 2030 count, 4,178.
- December 15, 2026: CHAS 2019 to 2023 for every figure, burden as published; support among renters paying under 50%; axis by share of area median income adjusted for household size, with dollar ranges at break points.
- December 21, 2026: supportive homes are 4,178 and other affordable homes 30,063 in every product; operations $16,800 and critical services $10,700 a supportive home a year, both estimates (`methods/supportive-housing-costs.md`); homeless residents at the bottom edge of the curve from zero to SSI income; standard names, layout and hatching (`standards/charts-and-design.md`).
- Figures are shown rounded to the nearest 10 and labeled as modeled estimates.

## Open items

- Support rule likely places too many extremely low and very low-income renters as supported.
- State four-person median ($162,800) differs from the HUD 2026 median ($169,700); the 100% and 120% labels use the State figure.
- Inclusionary homes not counted separately.
- Rent measure for the CHAS trend chart to be chosen (`methods/rent-measures.md`).
- Affordable homes: products have credited the 30,731 count to different sources (Housing Needs Explorer, 2023; Home Is Here inventory, 2026). Steward to confirm the source.
- Critical services estimate to be confirmed by H&H.
- Public subsidy for a new supportive home: the dashboard slider and the draft plan's range differ.
- Loan sizing on the convening deck's capital slide still uses the State operating cost minimum. Steward to decide whether it moves to the operations estimate.
- The dashboard's program-impact panel needs updating for the December 15 placement rule; until then, program removal is computed with the without-support method (MTH-NO-SUPPORT).
- Public benefit of added homes: the December 15 engine reports the drop in the remaining gap to rent after public dollars; the earlier measure (burden relieved for households without help) is not computed. Definition to rule.
