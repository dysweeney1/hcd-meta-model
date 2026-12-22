# Data rules

Rules that govern every HCD figure, whatever the project. Project files may add rules; they do not relax these.

## Authority

- **Order of authority.** Systems of record and owning dashboards or models come first, then adopted annual reports, then drafts. A live owning product is more current than a report built from it; a report's own reporting-period figures stay fixed as adopted.
- **Homes and affordability levels.** ALIGN is the source of truth for homes and affordability levels in developments HCD funds (ruled December 22, 2026). When a product differs from ALIGN, the product is updated. When an ALIGN record is incomplete, program staff complete it in ALIGN; until then the product keeps its last published value for that development and says so in a note.
- **Expenditures.** The Alameda County Auditor-Controller basis is authoritative for every expenditure figure.
- **Partner-owned figures.** Figures owned by another department are taken as given, with their date: the Point-in-Time Count and the supportive housing inventory (Alameda County Health, Housing and Homelessness Services), for example. HCD does not recompute them.
- **Systems of record are read only.** ALIGN, County loan records and payroll compliance systems are read by analysis work and never written to by it.

## Basis and dates

- Every figure declares its basis: source, vintage and as-of date.
- Period figures (a fiscal year, a reporting period) and cumulative or program-to-date figures are labeled and never mixed without saying so.
- Money is reported by fiscal year (July 1 to June 30) unless a source reports otherwise; counts carry an as-of date.
- Annual report figures are dated by the report's cutoff (for example "as of June 30, 2024").

## Discrepancies and rulings

1. When two values disagree, record both, with where each came from and the difference.
2. Send the item to the steward of the figure or source. The steward's statement is the ruling.
3. Record the ruling with its date in the internal rulings log, and, if it changes a definition, source or method, in this repository's registry and change log.
4. Do not raise a settled item again unless new evidence appears.
5. Discrepancies are shown in working products until ruled, not hidden for polish.

## Estimates and models

- A model built on the best available evidence illustrates relationships; its outputs are labeled modeled estimates, not forecasts or official counts.
- Each model has a method note in `methods/` and its assumptions in one place.
- Estimates carry their basis in a tooltip or note wherever they appear.
- Projections are left out of trend displays of actual results.

## Counting

- Each record counts once. Where programs overlap (restricted-rent homes, tenant-based vouchers, project-based vouchers, supportive housing), apply a stated rule for counting each household once.
- The counting basis for a program (for example, one record per development) is set by ruling and stated in the product.
- **Headline home counts include every home in the development** (DEF-HOME-COUNT): homes with income limits, moderate-income and market-rate homes in mixed-income buildings, and homes for building staff.
- **Breakdowns add to the headline.** A breakdown by affordability level uses the groups in DEF-AFFORD-LEVELS, ending with "Moderate income and building staff". No product shows a "not itemized" group for homes.
- Claims about reach (every city, every district) must be checked against the records.

## Versions and change

- Products carry version numbers and version notes.
- When a shared figure changes, every product that shows it is updated in the same session or marked as needing update, with both values.
- Changes to sources, definitions and methods are logged in `logs/CHANGELOG.md`.
