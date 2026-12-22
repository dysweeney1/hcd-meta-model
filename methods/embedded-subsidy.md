# Embedded subsidy

Status: in use (Measure A1 rental dashboard, Annual Reports 5 and 6). Steward: HCD Policy and Programs.

## What it measures

The rent that tenants of a restricted affordable home save, compared with market rent, over the full term of the affordability restriction. It puts a dollar value on the depth and length of affordability, to set beside development cost and leverage. It is a modeled estimate, not spending and not a cash flow to the County.

## Method

For each development:

1. Group homes by size (bedrooms) and affordability level. Homes and affordability levels come from ALIGN (SRC-ALIGN, ruled December 22, 2026).
2. Market rent for each home is the HUD Fair Market Rent for its size (SRC-FMR). Restricted rent is the rent allowed at its affordability level and size (SRC-TCAC limits).
3. Monthly embedded subsidy for a home is market rent less restricted rent.
4. Lifetime embedded subsidy is the monthly amount times 12 times the restriction term (55 years for Measure A1), summed across homes.

Measure A1 reporting applies steps 2 to 4 at each development's average home size and average affordability level.

Conventions:

- Nominal dollars, no rent growth and no discounting.
- State the basis: Measure A1-restricted homes only, or all homes in the development except managers' units.
- Ratios (embedded subsidy per Measure A1 dollar, per local subsidy dollar) are averages of project-level ratios. Label them as such.

## Inputs (ruled December 16, 2026)

Market rent is the **FY2026** HUD Fair Market Rent, Oakland-Fremont area (Alameda and Contra Costa counties):

| Studio | 1 bedroom | 2 bedrooms | 3 bedrooms | 4 bedrooms |
|---|---|---|---|---|
| $2,142 | $2,385 | $2,912 | $3,724 | $4,413 |

Source: HUD, FY2026 Fair Market Rent schedule. Earlier editions of the model used 2025 Fair Market Rents; products built on them carry that date until rebuilt.

Do not mix this area-wide Fair Market Rent with Small Area Fair Market Rents (by ZIP code) or with asking rents. If a product uses another market rent, name it.

## Limits

- Fair Market Rent is the 40th percentile rent plus utilities for recent movers, not the rent a specific tenant would otherwise pay.
- Restricted rents are maximums; actual rents can be lower, which would raise the subsidy.
- No adjustment for vacancy, turnover or early loss of restrictions.

## Open

- Whether moderate-income and market-rate homes in mixed-income buildings are left out of the all-homes basis, as managers' units are. For the steward to rule.
