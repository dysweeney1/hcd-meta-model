# Share of area median income axis

Status: in use since December 15, 2026. Steward: HCD Policy and Programs.

## Rule

Income spectra and distributions are drawn by each household's share of HUD area median income, adjusted for household size, not by dollar income. A dollar axis is misleading because the same dollar income falls in different bands for households of different sizes.

## Construction

- Axis from 0% to 400% of area median income in 5-point steps; values are households per point.
- Households are placed with the household size model (`household-size-model.md`); band totals by tenure are HUD CHAS counts as published.
- Cost burden layers (paying under 30%, 30% to 50%, more than 50% of income) are CHAS counts by band and tenure, with the gradient within each band from fitted Census curves calibrated to CHAS.
- Break points at 30%, 50%, 80% and 100% (and 120% where used), each labeled with its dollar range for one to four people at the stated year's limits.
- Where a dollar figure is needed at a point on the axis (to apply a rent, for example), use the typical renter income at that share, in the stated year's dollars.

## Labels

- Axis title: "Share of area median income, adjusted for household size".
- Note the CHAS vintage and the year of the income limits used for dollar labels.

## Trends across CHAS releases

Each release is placed relative to its own period's HUD median, so a change between releases mixes changes in households with changes in the median itself. Label comparisons across releases accordingly, and do not attribute shifts between bands to household change alone.
