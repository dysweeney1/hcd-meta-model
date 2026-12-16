# Wages and Housing Costs Simulator

Status: in use, v1.3.2 (October 15, 2026); update required (see below). Steward: HCD Policy and Programs.

Published as the HCD Wages and Housing Costs Simulator (https://www.achcd.org/reports/hcd-wages-and-housing-costs-simulator/); internal working title "Who Can Afford to Live in Alameda County?" (SRC-WHO-CAN-AFFORD).

## What it shows

What workers in common occupations, and households on fixed incomes, can afford to rent or buy in Alameda County. Results are educational estimates, not a budget, a lending decision or a price for a specific home.

## Method

- **Affordability test.** Housing is affordable when it costs no more than 30% of gross income; above 30% is cost burdened and above 50% severely cost burdened. Users can change the share to 35% or 40%.
- **Wages.** BLS Occupational Employment and Wage Statistics, May 2025, San Francisco-Oakland-Fremont metropolitan area (SRC-BLS-OEWS). Early-career, typical and experienced pay are the 25th percentile, median and 75th percentile. Hourly wages convert to annual at 2,080 hours. Users can load County-level data from the California Employment Development Department.
- **Fixed incomes.** Social Security, disability and SSI/SSP benefits and the State minimum wage (SRC-BENEFITS).
- **Household.** A second earner can be added; children or dependents set the household size, the income band and a suggested home size.
- **Rent.** Zillow typical asking rent, all home sizes (SRC-ZORI); HUD Fair Market Rent by ZIP code for the selected home size (SRC-SAFMR); Census median rent paid by all renters (SRC-ACS-5Y). Label which one each result uses.
- **Buying.** Typical home value (SRC-ZHVI); down payment of 3.5%, 10% or 20%, with mortgage insurance below 20%; default rate from the Freddie Mac weekly survey (SRC-PMMS); property tax at a 1% base plus local voter-approved debt; insurance, closing costs and growth rates adjustable.

## Required update (ruled December 16, 2026)

- **Cost burden** moves to HUD CHAS 2019 to 2023 (DEF-COST-BURDEN); the current version uses CHAS 2018 to 2022.
- **Income bands** follow the household size model (`household-size-model.md`): each household's band is set by its own size-adjusted share of area median income, using HUD's size factors, and the year of the limits is stated.
- **Fair Market Rents** use FY2026 (SRC-SAFMR for ZIP-level results; SRC-FMR where an area-wide figure is shown).

## Open

- Debt-to-income limits, if any, and the vintages of the Census and Zillow figures are not stated on the page; add them to the simulator's methods section.
- Whether rent growth analysis in Issue Brief No. 3 follows the rent trend measure once chosen (DEF-RENT-TREND).
