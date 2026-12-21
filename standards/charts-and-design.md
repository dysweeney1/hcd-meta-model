# Charts and design

## Every chart

- A title that states what the chart shows, and a source line with vintage and date.
- Units on axes or labels (households, people, homes, dollars, percent).
- Actual results and modeled estimates are visually distinct (solid against hatched or dashed, or separate panels), and labeled.
- Projections are left out of trend charts of actual results.
- Counts shown to the nearest 10 unless the exact value is the point.
- Name the measure in the label when several exist (for example "Census median gross rent").

## Color

- Plum is reserved for highlighting the reporting period.
- Housing Cost Spectrum charts use the names and colors in the section below. Other cost burden charts use the same colors: orange for cost burdened, deep red for severely cost burdened, pale green for affording.
- HCD products use the HCD brand identity. ALIGN materials use ALIGN's separate brand.
- Check contrast for accessibility (WCAG 2.1 AA) and do not rely on color alone to carry meaning.

## Maps

- Choropleth maps: no polygon borders or boundary outlines; let the fill show the area of analysis.
- Name the geography (countywide, Urban County, city, tract) in the title or note.

## Income axes

- Income placed on a share of area median income is adjusted for household size, using HUD's size factors (see `methods/household-size-model.md`), and the axis is labeled "share of area median income, adjusted for household size".
- Dollar ranges, when shown, appear at the income-limit break points with their year.

## Housing Cost Spectrum charts

Ruled by Dylan Sweeney, December 21, 2026. Every product that draws the spectrum follows this standard. Colors are the working set and may change; names and layout are adopted.

**Layout**

- Horizontal axis: share of area median income, adjusted for household size, 0% to 250%. Incomes above 250% continue past the axis and are included in totals.
- Dollar ranges for one to four people appear at 30%, 50%, 80% and 100%, with their year.
- Households affording housing are above the affordability line. Cost burdened households are below it.
- Households affording because of support are drawn next to the line, with households affording market rates above them.
- Homeless residents are drawn at the bottom edge of the curve, from zero income up to the most one person receives from Supplemental Security Income and the State supplement (SRC-SSI), with most at zero. The Point-in-Time Count does not record income, so the placement is an estimate and is labeled as one in notes.
- Solid areas are reported counts. Hatched areas are estimates and added amounts, such as households added if support ended.

**Names and colors**

| Group | Name | Color |
|---|---|---|
| Paying under 30% with no help | Affording market rates | #BFD6C3 |
| Paying under 50%, with support | Affording because of support | #004D32 |
| Affordable homes | Affordable homes | #004D32 |
| Vouchers | Tenant-based vouchers | #6C9D3B |
| Supportive housing | Supportive homes | #2A7F8E |
| Paying 30% to 50% with no help | Cost burdened | #E8892B, text #9A5400 |
| Paying more than 50% with no help | Severely cost burdened | #8C1D33 |
| Homeless, sheltered | Sheltered homeless | #6D8FB8 |
| Homeless, unsheltered | Unsheltered homeless | #1D3557 |

Background #F4F6F0, income bands #E7ECE3. Text is in the convening deck style: Aptos, dark green titles, green section labels.

**One builder.** Static charts come from a single script that reads the data model's grid, so every product shows the same curve. Do not redraw the curve by hand or smooth it in a product.

**Interventions by income.** Programs are shown as light brackets under the spectrum, grouped by homelessness response, prevention, rental homes and vouchers, and homeownership. A bracket spans the incomes a program is meant to serve, not where every participant falls. Planned programs are dashed.

## Files

- PowerPoint exports use the Aptos font.
- Hosted dashboards keep their exact file names across versions so links do not break.
