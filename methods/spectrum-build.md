# The Housing Cost Spectrum: how it is built

Status: in use (December 15, 2026 rules). Steward: HCD Policy and Programs. Project file: `projects/housing-cost-spectrum.md`.

The spectrum places every Alameda County household on one axis, its share of area median income adjusted for household size, and shows who affords housing, who is held above the affordability line by public support, and who pays 30% or more of income. It is built in nine steps. Each step names its inputs, its transformation, its output and the check that must hold before the next step runs.

| Step | Component | Inputs | Transformation | Output and check |
|---|---|---|---|---|
| 1 | Households by band and tenure | SRC-CHAS | None: taken as published (DEF-COST-BURDEN, DEF-INCOME-BANDS) | Households by band, tenure and burden. Band cells sum to 593,125; CHAS's published total is 593,115 because each cell is rounded |
| 2 | Household size model | SRC-ACS-5Y (B25118, B25009, B19019, B19001); SRC-HUD-IL | Multinomial logit of size given income (MTH-HHSIZE) | Households by size at every income. Largest error against B25009 2.2% |
| 3 | Share-of-median grid | Steps 1 and 2 | Income ÷ (FY2023 four-person median × size factor); 1-point steps from 0% to 400%; each band rescaled to CHAS by tenure (MTH-AMI-AXIS) | Households per point. Band totals equal CHAS |
| 4 | Cost burden layers | Steps 1 and 3; fitted Census curves | Logistic curves by tenure, calibrated to CHAS band totals (MTH-BURDEN-LAYERS) | Three layers per point. Burden totals equal CHAS exactly |
| 5 | Support inventory | Affordable homes count; SRC-PSH; SRC-HT2030 | Each household counted once; project-based vouchers inside affordable homes (DEF-SUPPORTED) | Supported households by program |
| 6 | Support placement | Step 5; HUD-reported incomes; ALIGN covenant income mix | Renters only; fill under 30%, then 30% to 50%; caps by band, excess moves up (MTH-SUPPORT) | Supported households by band and point. Sum equals step 5 |
| 7 | Today's spectrum | Steps 4 and 6; SRC-PIT | Supported households taken out of the layers they sit in | Affording with no help + supported + paying 30% to 50% with no help + paying more than 50% = all households |
| 8 | Without support | Step 6; SRC-ZORI; SRC-HUD-IL 2026; SRC-PIT; SRC-HT2030 | Supported households pay the asking rent (MTH-NO-SUPPORT) | Added households paying half or more and 30% to 50%; people without a home |
| 9 | Scenarios and overlays | Steps 3 to 8; fitted curves; overlay sources | Rent, support and production levers move households along the fitted curves at the typical renter income for each point; overlays mapped by that income | Dashboard views and presets |

## Where each step lives

- **Data model (internal spreadsheet):** BurdenCHAS (step 1), SpectrumBands and SpectrumGrid (steps 3 and 4; grid every 5 points, column M the typical renter income in 2026 dollars), Supports and SupportPlacement (steps 5 and 6), Homelessness (steps 7 and 8), BurdenModel and BurdenFit (step 9), Sources and DataReview (every source and ruling).
- **Scripts:** kept with the model in HCD's project files (household size fit, grid, support placement, chart builds). Ask the steward for access.
- **Products** read the data model and own no figures: the live dashboard, the CAO Legislative Convening deck, the spectrum artboards, Behind the Figures, and Annual Report 6, Section 1.

## Conventions

- Display: counts rounded to the nearest 10 and labeled as modeled estimates; exact values stay in the data model.
- Axis labels follow `methods/ami-axis.md`; dollar labels at break points use the 2026 limits for one to four people.
- A change to any input or rule is made in the data model first, logged in `logs/CHANGELOG.md`, and carried to each product listed in the project file.

## Open

- Support placement likely counts too many extremely low and very low-income renters as supported (`methods/support-placement.md`).
- Scenario curves (step 9) are still fitted to Census dollar tables.
- Inclusionary homes are not counted separately.
