# Embedded subsidy

Status: in use (Measure A1 rental dashboard, Annual Reports 5 and 6). Steward: HCD Policy and Programs.

## What it measures

The rent that tenants of a restricted affordable home save, compared with market rent, over the full term of the affordability restriction. It puts a dollar value on the depth and length of affordability, to set beside development cost and leverage. It is a modeled estimate, not spending and not a cash flow to the County.

## Method

Revised December 22, 2026. For each development:

1. List every home with an income limit by affordability level and number of bedrooms, from ALIGN (SRC-ALIGN).
2. Restricted rent for each home is the California Tax Credit Allocation Committee (TCAC) maximum rent for its affordability level and bedrooms (SRC-TCAC, 2026 limits for Alameda County). A single-room home uses the studio limit. A 15% level is not published and is taken as 15% of the 100% limit.
3. Market rent is the Zillow Observed Rent Index typical asking rent for Alameda County (SRC-ZORI).
4. Monthly embedded subsidy for a home is market rent less restricted rent. When the restricted rent is higher, the home counts as zero.
5. Lifetime embedded subsidy is the monthly amount times 12 times the restriction term (55 years for Measure A1), summed across homes.

Conventions:

- Nominal dollars, no rent growth and no discounting.
- Homes with income limits only. Market-rate homes and homes for building staff have no restricted rent and are left out.
- State the basis: Measure A1-restricted homes only, or all homes with income limits in the development. The Measure A1-restricted amount is the development's total times the share of its homes that Measure A1 restricts.
- A development without home-level records in ALIGN has no estimate. State how many developments an estimate covers.
- Ratios (embedded subsidy per Measure A1 dollar, per local subsidy dollar) are averages of project-level ratios. Label them as such.

## Inputs (ruled December 22, 2026)

| Input | Value |
|---|---|
| Market rent | Zillow Observed Rent Index, Alameda County, all home sizes, January to June 2026 average: $2,790 a month |
| Restricted rent | TCAC maximum rents effective May 1, 2026. At 100% of area median income: studio $2,970, 1 bedroom $3,182, 2 bedrooms $3,820, 3 bedrooms $4,412, 4 bedrooms $4,922 |

TCAC limits: https://www.treasurer.ca.gov/sites/default/files/ctcac/2026%20RENT%20Limits%205-1-26%2B.pdf

These inputs replace the HUD Fair Market Rent (FY2026, ruled December 16, 2026) and the use of each development's average home size and average affordability level. Do not compare results across the two methods without saying so.

## Limits

- The Zillow rent is one figure for all home sizes. Set against studios and one-bedroom homes, it raises the estimate; set against homes with three or more bedrooms, it lowers it.
- Asking rents usually leave out utilities, while TCAC limits include them. This lowers the estimate.
- The asking rent is not the rent a specific tenant would otherwise pay.
- Restricted rents are maximums; actual rents can be lower, which would raise the subsidy.
- No adjustment for vacancy, turnover or early loss of restrictions.

## Open

- Whether to adjust the Zillow rent for home size. For the steward to rule.
