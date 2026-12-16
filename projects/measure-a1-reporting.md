# Project: Measure A1 reporting

Steward: Dylan Sweeney, Policy and Programs Manager, HCD
Status: active
Last updated: December 16, 2026

Read `AGENTS.md` first. This file adds the rules for this project only.

## Purpose and audience

Reporting and accountability for Measure A1, the $580 million general obligation bond for affordable housing approved by Alameda County voters in 2016. Products serve the Measure A1 Citizens' Oversight Committee, the Board of Supervisors and the public. Programs: Rental Development, AC Boost (down payment assistance), Renew AC (home preservation loans), Homeownership Development, the Acquisition and Opportunity Fund and the Innovation Fund.

## Products

| Product | Type | Public address | Owns |
|---|---|---|---|
| Measure A1 overview site | Web page | https://measurea1.acgov.org/ | No figures of its own; shows the dashboards' figures |
| Expenditure Accounting | Dashboard | Loaded on the overview site | Every expenditure, allocation and transfer figure |
| Affordable Rental Development | Dashboard | Loaded on the overview site | Commitments, homes, capital stacks, project status and construction dates |
| Homeownership Programs | Dashboard | Loaded on the overview site | AC Boost and Renew AC loans |
| Labor and Workforce Compliance | Dashboard | Loaded on the overview site | Work hours, local hire, contracting goals |
| Annual reports | Report | Adopted reports on the overview site | Reporting-period figures, fixed at each report's cutoff |

The products registry and Measure A1 Data Map on County Drive list every shared figure, its owning dashboard and every place it appears, with versions.

## Sources

| Source ID | Used for | Vintage or extract |
|---|---|---|
| SRC-AUDITOR | Expenditures | Fiscal year through June 30, 2026 |
| SRC-ALIGN | Rental status, homes and construction dates; Innovation Fund awards | Read only, by dated read and ruling |
| SRC-LOANS | Homeownership programs | Through May 2026 |
| SRC-PAYROLL | Labor and workforce | Payroll through June 30, 2025; contracting through June 30, 2026 |

## Project rules and rulings

- The Auditor-Controller basis is authoritative for expenditures. The expenditure dashboard and the adopted annual reports set the expense categories, which differ slightly from the Auditor's report; check with the steward before restating prior years.
- Counting basis: 56 rental developments, one record per development (ruled September 2026).
- Rental construction start is the ALIGN construction loan closing; completion is ALIGN initial occupancy (completed) or construction completion (ruled November 22, 2026).
- Contracting goals count projects completed through June 30, 2026, a year after the payroll measures, with the lag noted (ruled November 2026).
- Funds transferred between programs are described as transfers; for expenditure purposes spending stays in the source fund, with a note (ruled October 2026).
- Public site figures are program to date from the dashboards; avoid report-period framing such as "delivered this period".
- Development spending is framed as investment ("total development investment").
- Plum highlights the reporting period in every chart.
- Annual report figures are dated "as of" the report's cutoff (Annual Report 5: June 30, 2024).

## Update steps

1. Update the owning dashboard and its data model file.
2. Look up every place the changed figure appears in the Data Map. Update each now, or mark it "Needs update" with both values.
3. Bump the version, add a version note, and update the README, the suite standard's version table and the Data Map.
4. Website: follow the overview update protocol. Hosted dashboard copies keep their exact file names.
5. End the session with a list of what changed, new versions and open flags.

## Open items

Kept in the Measure A1 issues lists and the internal rulings log on County Drive.
