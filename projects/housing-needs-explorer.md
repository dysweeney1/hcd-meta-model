# Project: Housing Needs Explorer

Steward: Dylan Sweeney, Policy and Programs Manager, HCD
Status: active (public beta)
Last updated: December 16, 2026

Read `AGENTS.md` first. This file adds the rules for this project only.

## Purpose and audience

An interactive public dashboard of housing needs in Alameda County and its cities: population and demographics, jobs, housing stock and tenure, homeownership and renting, construction rates and costs, housing cost and cost burden, and homelessness. Rebuilt from the County's 2023 Housing Needs Assessment model. It is the first dashboard of the Home Is Here outreach and engagement effort and is published for informational use, with the instruction to verify all data against the sources shown.

## Products

| Product | Type | Public address |
|---|---|---|
| Housing Needs Explorer | Dashboard | https://www.achcd.org/housing-needs-explorer/ |
| Quickstart guide | PDF | Linked from the dashboard |
| Data downloads | CSV and data dictionary | Download menu in the dashboard |

## Sources

| Source ID | Used for |
|---|---|
| SRC-ACS-5Y | Demographics, income, tenure, rent, cost burden (B25106), household size, education; tract-level estimates |
| SRC-CHAS | Cost burden by income band; tract renter cost burden (table T8) |
| SRC-DOF-E5 | Residents and homes by city, annual |
| SRC-FMR, SRC-SAFMR | Fair Market Rents by bedroom size; Small Area Fair Market Rents by ZIP |
| SRC-ZORI | Asking rents, rolled up from cities to the County and subregions |
| SRC-BLS-LAUS, SRC-BLS-QCEW | Employment and wages |
| SRC-PIT | People without a home, countywide and for cities that publish counts |
| SRC-HCD-APR | Regional Housing Needs Allocation (RHNA) targets and progress |
| SRC-EVICTIONS | Eviction filings |
| SRC-HPOP | Non-homeowner population |
| SRC-BLS-PPI, SRC-CONSTRUCTION | Construction input costs and cost composition |
| SRC-COLBURN | Structural homelessness model (staff education; preliminary, not for citation) |

## Project rules and rulings

- Use the most recent vintage of every source, and add new vintages to the series rather than replacing older ones; show the most recent first.
- Income and rent figures are in constant 2024 dollars.
- Every percentage carries its count in the hover tooltip. Margins of error are kept out of visible tooltips and included as `moe_` columns in the CSV export; tract estimates with a margin of error above 40% of the estimate are flagged.
- Where a source publishes only for smaller areas, roll it up to the parent geography and say so.
- For annual figures with only part of a year available, extrapolate to a full year and label the projection.
- When data are missing, show the chart with a note that the data are missing and will be updated.
- Eviction filings for San Leandro and Hayward carry an asterisk: counts likely include neighboring unincorporated communities because of mailing-address naming.
- Time-series charts use proportional time spacing even where years are missing.
- RHNA and other acronyms are spelled out at first use, with hover definitions.
- CoStar data are not used.
- Model outputs in the homelessness section are called a model, not by their estimation technique, and stay labeled preliminary and not for citation.

## Update steps

1. Add the new vintage to the series and the data dictionary; keep the older vintage.
2. Bump the version (the pill shows the version and the date updated) and update the quickstart guide if features change.
3. Check `logs/CHANGELOG.md` for definition changes (for example the CHAS vintage adopted on December 15, 2026) and align the explorer's cost burden figures or label the difference.

## Open items

- Move cost burden to CHAS 2019 to 2023, income bands to the household size model, and Fair Market Rents to FY2026 (ruled December 16, 2026). Confirm which CHAS vintage the explorer shows now and label it until updated.
