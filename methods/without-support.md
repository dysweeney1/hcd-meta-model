# Without support: what changes if housing support ended

Status: in use since December 15, 2026. Steward: HCD Policy and Programs.

## Question

How many supported households would become cost burdened, and how many more people could be without a home, if affordable homes, tenant-based vouchers and supportive housing ended. It is an illustration of what support holds in place, not a forecast.

## Inputs

- Supported households by point of the axis, from support placement (MTH-SUPPORT).
- Asking rent: Zillow Observed Rent Index, typical asking rent (SRC-ZORI, DEF-MARKET-RENT), the figure in use for this model.
- Renter household size mix at each point, from the household size model (MTH-HHSIZE).
- HUD 2026 four-person median income and size factors (SRC-HUD-IL).
- People without a home: Point-in-Time Count (SRC-PIT); supportive homes count (SRC-HT2030, DEF-SUPPORTIVE-HOMES).

## Method

1. Each supported household pays the asking rent, times 12.
2. Its income is the point's share of median times the 2026 four-person median times its size factor, weighted by the renter size mix at that point.
3. Share of income = annual asking rent ÷ income. Fifty percent or more counts as paying more than half; 30% to 50% as cost burdened; under 30% as still affording.
4. Totals after support ends = CHAS paying more than 50% + supported households who would pay half or more; paying 30% or more = CHAS paying 30% or more + newly burdened supported households who were not already in CHAS's 30% to 50% count.
5. People without a home: today's count, plus one person for each supportive home, plus homes for medically frail residents in the plan. Added people are counted as unsheltered because shelter is assumed full. This is deliberately conservative (ruled December 4, 2026): no one else is assumed to lose housing.

## Rules

- Support affects renters only (MTH-SUPPORT); owners do not change.
- Label results as a model illustration, with the asking rent and the year of the income limits.

## Limits

- Uses one countywide asking rent for every household and size; actual rents vary by place and home size.
- Does not model moves, doubling up, or market responses to added demand.
