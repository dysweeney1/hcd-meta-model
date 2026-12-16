# Measure A1 labor and workforce measures

Status: in use (Measure A1 Labor and Workforce Compliance dashboard, annual reports, labor compliance reports). Steward: HCD Policy and Programs.

## Sources

Certified payroll from Elation and from the City of Oakland's LCPtracker, and contracting payments to certified firms from County contracting reports (SRC-PAYROLL). Each project is matched to a single project number used across all three.

## Combining payroll systems

- Projects reported in both systems use LCPtracker payroll; Elation adds only what LCPtracker lacks. Hours count once.
- Completed LCPtracker projects keep the export taken when they completed, because later exports relabel worker ZIP code and Section 3 status (ruled November 4, 2026).
- Each pull is complete only when its reconciliation checks pass (hours tie between reports, local hire ties to the City's reports, every project matches a project number).

## Measures

| Measure | Definition | Goal |
|---|---|---|
| Work hours | Certified payroll hours | |
| Local hire | Share of hours worked by Alameda County residents. Elation: county of residence on the worker record. LCPtracker: worker ZIP code on the City's Alameda County ZIP list | 30% |
| Equity priority hire | Share of hours worked by Section 3 or disadvantaged workers plus County-resident apprentices, counted once. Overlap is removed on LCPtracker projects; Elation reports the parts separately, so they are added | 5% |
| Apprentice hours | Elation apprentice columns; LCPtracker classifications that name an apprentice. Everyone else is a journeyperson | |
| Construction jobs | LCPtracker distinct workers per project; Elation per-project worker counts. A person on two projects counts on each, so this counts jobs, not people | |
| Local and small local contracting | Confirmed payments to certified local (LBE) and small local (SLEB) firms, divided by Measure A1 investment in completed projects subject to the goals | 25% and 20% |

## Conventions

- Payroll and contracting can run through different dates; state both and note the lag.
- Goal-exempt projects are named and left out of goal denominators; their payroll still counts in totals.
- A result that rounds to its goal but falls short is shown with its exact value.
- Contracting counts based on a business address alone are a different measure from certified contracting; label it when shown.
- Workforce demographics use reporting groups mapped from each system's categories; the mapping is published with the dashboard. Census Equal Employment Opportunity tabulations (SRC-EEO) serve as the benchmark.
- Section 3 flags are incomplete in LCPtracker, so the Section 3 part of equity priority hire is a floor.
