# Cost burden layers on the share-of-median axis

Status: in use since December 15, 2026. Steward: HCD Policy and Programs.

## What it does

Splits the households at each point of the share-of-median axis (MTH-AMI-AXIS) into three layers: paying under 30% of income for housing, paying 30% to 50%, and paying more than 50%. Band totals come from HUD CHAS exactly; fitted Census curves supply only the gradient within each band.

## Inputs

- HUD CHAS 2019 to 2023 (SRC-CHAS): households paying more than 30% and more than 50% of income, by income band and tenure, as published (DEF-COST-BURDEN).
- Fitted burden curves by tenure (Census ACS 2020 to 2024, tables B25074 for renters and B25095 for owners).
- Households per point by size and tenure from the household size model (MTH-HHSIZE).

## Method

1. **Curve.** For tenure *k*, household income *y* (thousands of dollars) and threshold *t* (0.30 or 0.50), the share paying at least *t* of income is

   P(y, t) = 1 / (1 + exp(−(a<sub>k</sub> − b<sub>k</sub> · ln(y / 50) − ln t) / s<sub>k</sub>))

   | Tenure | a | b | s |
   |---|---|---|---|
   | Renters | −0.867 | 0.501 | 0.250 |
   | Owners | −0.972 | 0.548 | 0.344 |

2. **Apply by size.** At each point of the axis and each household size, income is the point's share times the four-person median (FY2023, $147,900, to match the CHAS period) times the HUD size factor. Households paying 30% or more and 50% or more are summed across sizes.
3. **Calibrate to CHAS.** For each tenure and threshold, multiply the layer by a smooth factor (log factors set at band midpoints of 15%, 40%, 65%, 90% and 150%, interpolated across the axis, 60 passes), then rescale each band exactly to its CHAS total. Keep 50% or more no larger than 30% or more, and 30% or more no larger than all households.
4. **Layers.** Under 30% = all − paying 30% or more; 30% to 50% = paying 30% or more − paying 50% or more; more than 50% = paying 50% or more.

## Checks

Every band and tenure matches CHAS exactly. Countywide: 101,415 paying more than 50% and 109,580 paying 30% to 50%.

## Rules

- CHAS cost burden is observed and is never reduced (ruled December 15, 2026). Support placement (MTH-SUPPORT) works inside these layers and does not change them.
- Burden rates vary by band and tenure, not by household size within a band.

## Limits

- The curves are fitted to Census dollar tables; scenario responses in the dashboard still use them in dollars (MTH-SPECTRUM, step 9).
- CHAS counts housing costs as gross rent or owner costs; households with zero or negative income are counted in CHAS as not computed and are not placed.
