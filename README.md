# US Drug Overdose Mortality Trends

An analysis of CDC provisional drug overdose death data (2015-2026), exploring national
trends, per-capita state comparisons, drug category breakdowns, and regional patterns.

**Live dashboard (Tableau Public):** https://public.tableau.com/app/profile/savannah.wilcox4290/viz/USDrugOverdoseMortalityTrends/USDrugOverdoseMortalityTrends?publish=yes

## Key findings

- US overdose deaths (12-month rolling total) rose from about 47,000 in 2015 to a peak
  of 111,466 in the year ending June 2023, then declined 39.4% to 67,531 by February 2026.
- The decline is driven overwhelmingly by falling synthetic opioid (fentanyl) deaths,
  which peaked near 78,000 in 2023. Heroin deaths have fallen steadily since 2017,
  consistent with displacement by fentanyl in the drug supply. Cocaine and
  psychostimulant deaths rose throughout the same period and have only recently
  started to level off.
- Per-capita rates (deaths per 100,000 people) show a different picture of current
  burden than raw counts or percent change alone: West Virginia has one of the
  steepest declines from its peak but still has one of the highest current rates,
  while several Western states (Arizona, Nevada, Alaska) peaked much later
  (2024-2025) and remain both high-rate and early in their recovery.
- Grouping states into Census regions shows the crisis moved geographically over time:
  the Northeast and Midwest peaked earliest and have recovered the most, the West
  started lowest, peaked latest (around 2024), and remains the highest-rate region
  today.

## Data sources

- [CDC VSRR Provisional Drug Overdose Death Counts](https://data.cdc.gov/National-Center-for-Health-Statistics/VSRR-Provisional-Drug-Overdose-Death-Counts/xkb8-kh2a),
  national and state-level, 12-month rolling totals.
- [US Census Bureau Vintage 2025 State Population Estimates](https://www.census.gov/data/tables/time-series/demo/popest/2020s-state-total.html),
  used to compute per-capita rates.

## Tools

- Python, pandas: data cleaning, time-series analysis, regional aggregation
- Plotly: exploratory notebook visualizations
- Tableau Public: final interactive dashboard

## Limitations

- Figures are 12-month rolling totals, not raw monthly counts, so month-to-month
  changes reflect shifts in the trailing year's total.
- Per-capita rates use a single 2025 population estimate applied across the full
  2015-2026 period as a simplification, rather than year-matched population.
- New York City is reported separately from the rest of New York State by CDC and is
  excluded from per-capita and regional analysis due to lack of a matching
  city-level population figure. Puerto Rico is also excluded from regional grouping.
