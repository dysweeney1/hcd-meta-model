# Household size by income and tenure

Status: in use since December 15, 2026. Steward: HCD Policy and Programs.

## Why

HUD sets income limits for a four-person household and adjusts them for household size. A household's income band depends on its own size: a one-person household is extremely low income at 70% of the four-person limit, a six-person household at 116%. Placing every household with four-person cuts overstates extremely low-income households, because lower-income households are smaller. In Alameda County, four-person cuts overstate extremely low-income renters by about 19% and owners by about 32% against HUD CHAS 2019 to 2023.

## HUD size factors

| People | 1 | 2 | 3 | 4 | 5 | 6 | 7 or more |
|---|---|---|---|---|---|---|---|
| Share of four-person limit | 0.70 | 0.80 | 0.90 | 1.00 | 1.08 | 1.16 | about 1.27 |

## Method

Census American Community Survey five-year tables only, Alameda County (county 06001), read through data.census.gov.

1. **Income by tenure** from B25118, spread evenly within each bracket. Above $150,000, a Pareto tail set by the B19001 ratio of households above $200,000 to households above $150,000.
2. **Household size given income** by a multinomial logit in log income: P(size | income, tenure) is proportional to exp(a[tenure, size] + b[size] × ln income), with slopes shared by owners and renters. Fitted so that households by size and tenure match B25009 (largest error 2.2%) and median income by size matches B19019 (within about 3 points of the 50th percentile).
3. **Share of area median income** for each household: income divided by the HUD four-person median times the size factor.

Average household size rises with income: renters about 1.5 people at $10,000, 2.1 at $50,000, 2.5 at $100,000 and 2.9 at $200,000.

## Check against HUD CHAS 2019 to 2023

Same households (ACS 2019 to 2023: 593,117; CHAS: 593,115), HUD FY2023 four-person median $147,900.

| Band | Renters, model | Renters, CHAS | Owners, model | Owners, CHAS |
|---|---|---|---|---|
| Extremely low | 62,460 | 64,290 | 27,070 | 26,340 |
| Very low | 38,610 | 37,680 | 24,000 | 22,550 |
| Low | 49,870 | 47,435 | 39,430 | 38,785 |
| Moderate | 26,830 | 27,185 | 27,700 | 26,165 |
| Above median | 94,640 | 95,815 | 202,500 | 206,880 |

The best-fitting median is $144,900, within 2% of HUD's. CHAS burden rates by band, applied through the model, reproduce Census burden by dollar income (B25074, B25095) within about 10% in most brackets.

## Use

- Band totals by tenure come from CHAS as published; the model supplies only the shape within each band.
- For a newer year, apply the model to the newer ACS vintage with the matching HUD median (FY2024 $155,700; FY2025 $159,800; 2026 $169,700).

## Assumptions and limits

- Burden rate depends on band and tenure, not on household size within a band. CHAS household-type tables could refine this.
- Income is spread evenly within Census brackets.
