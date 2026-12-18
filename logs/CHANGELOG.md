# Change log

Dated changes to sources, definitions, methods and rules in this repository. Newest first. Each entry says what changed, the old and new values where there are any, who ruled, and which products need updating.

To be notified of new entries, use **Watch** on this repository.

## 2026-12-18

- **Housing Cost Spectrum scenario, program and dollars views rebuilt on the December 15 model** (MTH-SPECTRUM step 9): the build deck's scenario slides (Housing Plan, RHNA, workforce homes, both together, rent pressure, 1,000 more homes, programs held in place, occupations, public dollars) now use HUD CHAS 2019 to 2023 with households placed by size-adjusted share of median income, replacing December 7 figures on the Census dollar axis. No rules changed. Open for the steward: supportive homes shown two ways (3,510 outside affordable homes in the data model, 4,178 in all in the build steps; same total); the dashboard's program-impact panel shows no effect for vouchers and Measure A1 under the December 15 placement rule (figures computed by the step 8 method instead); supportive homes lift about 1,190 households per 1,000 added; public benefit redefined as the drop in the remaining gap to rent pending a ruling; supportive housing operations and services still a combined $15,600 a home (DEF-OPEX requires a split).

- **Housing Cost Spectrum fully documented as nine build steps** (new MTH-SPECTRUM, `methods/spectrum-build.md`), with new notes for the two steps that had none: cost burden layers (MTH-BURDEN-LAYERS) and the without-support view (MTH-NO-SUPPORT). No figures or rules changed; this records the December 15, 2026 model as built. The project file now lists the spectrum artboards and the step-by-step build deck as products.

## 2026-12-17

- **Supportive housing costs shown as two estimates** (DEF-OPEX, adopted; new method MTH-PSH-COST): hard operations (building administration, management, maintenance, insurance, utilities, taxes) and critical services, each labeled as an estimate with its basis. No single all-in figure without its split; the State operating cost minimum is shown only as a minimum. Ruled by Dylan Sweeney. Products to update: CAO Legislative Convening deck (cost and operating gap slides) and any product showing supportive housing operating or services costs.

- **Terner Center supportive housing report added** (SRC-TERNER-PSH-2026, in use): Permanent Supportive Housing at a Crossroads, December 8, 2026, for statewide context on supportive housing operating costs and as a cross-check for hard operations and services estimates. Statewide figures; label them as statewide and do not substitute them for Alameda County figures.
- **Terner Center interim housing brief added** (SRC-TERNER-INTERIM-2026, proposed): Taking Stock of Interim Housing: Lessons from the Bay Area, August 18, 2026.

## 2026-12-16

- **Fair Market Rents move to FY2026** (SRC-FMR, SRC-SAFMR, DEF-MARKET-RENT) for all work going forward: Oakland-Fremont studio $2,142, 1 bedroom $2,385, 2 bedrooms $2,912, 3 bedrooms $3,724, 4 bedrooms $4,413. Was 2025 in the Measure A1 embedded subsidy model. Ruled by Dylan Sweeney. Products to update: Measure A1 rental dashboard (embedded subsidy), Wages and Housing Costs Simulator, Housing Needs Explorer.
- **CHAS 2019 to 2023 and the household size model apply to all products going forward** (DEF-COST-BURDEN, DEF-INCOME-BANDS, MTH-HHSIZE). Products on earlier CHAS releases keep their stated vintage until updated or reissued. Ruled by Dylan Sweeney. Products to update: Wages and Housing Costs Simulator, Housing Needs Explorer, the next edition of Issue Brief No. 3.
- **Rent growth in Issue Brief No. 3 left open** (DEF-RENT-TREND), to resolve with the rent trend measure.
- **Home Is Here current address** listed as https://homeishere.alamedacountyca.gov/; the achcd.org page is the earlier address.
- **Method notes added:** MTH-EMBEDDED-SUBSIDY, MTH-LAYERING, MTH-MA1-EXPEND, MTH-MA1-WORKFORCE, MTH-MA1-CONTRACTS, MTH-WAGES-SIM. They document methods already in use; no figures change. The construction estimate formula is still to be documented.
- **Measure A1 project file completed** (`projects/measure-a1-reporting.md`): product addresses with public and latest versions, sources, project definitions, methods and dated rulings through December 7, 2026. The October 2026 fund transfer rule now points to the December 3, 2026 ruling that tracks OakDays and Edes Avenue under the Acquisition and Opportunity Fund. Approved by Dylan Sweeney. Products to update: the Measure A1 overview site and the rental dashboard, which still show the earlier treatment.
- **Sources added:** SRC-CAPITAL, SRC-MA1-CONTRACTS, SRC-MA1-REPORTS, SRC-PROGRAM-INCOME, SRC-STATE-IL, SRC-BENEFITS, SRC-WHO-CAN-AFFORD, SRC-EEO, SRC-HNE, SRC-HT2026, SRC-PUBLIC-BENEFIT, SRC-BASEMAPS. All were already in use in Measure A1 products; no figure changes. Approved by Dylan Sweeney. Products to update: none.
- **Home Is Here project file expanded:** products with addresses and versions, source IDs, definitions, project rules and update steps added. Purpose updated to describe the 2026 calendar. Approved by Dylan Sweeney. Products to update: none.
- **Sources added:** SRC-ZHVI, SRC-BLS-OEWS, SRC-EDD-OEWS, SRC-PMMS, SRC-EPI-WAGES, SRC-TERNER-COMPLEXITY. Approved by Dylan Sweeney. Products to update: none.
- **SRC-ZORI row repaired:** quotation marks added around the vintage so the comma in $2,790 no longer splits the column. No values changed. Approved by Dylan Sweeney. Products to update: none.
- **Project files added:** Housing Needs Explorer, Home Is Here, SHIFT and ALIGN. Each is a first draft for its steward to complete.
- **Sources added:** SRC-SAFMR, SRC-BLS-LAUS, SRC-BLS-QCEW, SRC-HCD-APR, SRC-EVICTIONS, SRC-HPOP, SRC-BLS-PPI, SRC-CONSTRUCTION, SRC-COLBURN.
- **Repository created.** First version of the shared standards, registries, method notes and project files, drawn from the Measure A1 reporting rules and the Housing Cost Spectrum methods. Steward: Dylan Sweeney.
- **Rent measure options logged (open).** Eight candidate measures for the rent trend beside CHAS compared in `methods/rent-measures.md`; adoption pending (DEF-RENT-TREND).

## 2026-12-15

- **CHAS 2019 to 2023 adopted** for official household counts and cost burden, used as published (DEF-ELI, DEF-COST-BURDEN). Replaces CHAS 2018 to 2022. Ruled by Dylan Sweeney. Products to update: any product citing CHAS 2018 to 2022.
- **Support placement rule** (DEF-SUPPORT-PLACEMENT, MTH-SUPPORT): CHAS burden is not reduced; support affects renters only and sits among renters paying under 50%; extremely low income capped at its renters paying under 50%. Supersedes the same day's first rule (supported households paying under 30%, overflow taken from burdened renters).
- **Income placed by household size** (DEF-INCOME-BANDS, MTH-HHSIZE): each household placed by its own size-adjusted share of area median income, replacing four-person cuts.
- **Share of area median income axis** (MTH-AMI-AXIS) replaces dollar income axes for income spectra.

## 2026-12-14

- **Supportive homes** (DEF-SUPPORTIVE-HOMES): draft Home Together 2030 count, 4,178, owned by Health, Housing and Homelessness Services.

## 2026-12-07

- **Supported households counted once** (DEF-SUPPORTED): "vouchers" means tenant-based vouchers; project-based vouchers counted inside affordable homes.

## 2026-12-03

- **Asking rent** for the housing cost spectrum: $2,790 a month (Zillow, January to June 2026), for now (DEF-MARKET-RENT).
