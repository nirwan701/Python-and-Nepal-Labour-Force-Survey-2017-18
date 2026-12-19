# Methodology

## Source selection

The project uses two tables from the Nepal Labour Force Survey 2017/18:

- **Table 1.7** for employment, unemployment, outside-the-labour-force, and total population counts.
- **Table 3.30** for average and median monthly employee earnings by education category.

The CSV files are prepared transcriptions of the published national tables. They do not contain survey microdata.

## National population comparison

The notebook filters `employment_status_national_2017_18.csv` to:

```text
area == "Nepal"
sex == "Total"
```

It then compares the broad Secondary and Tertiary categories.

```python
labour_force = employed_thousand + unemployed_thousand

employment_to_population_pct = (
    100 * employed_thousand / total_population_thousand
)

unemployment_rate_pct = (
    100 * unemployed_thousand / labour_force
)
```

The labour-force calculation includes employed and unemployed people. It excludes people outside the labour force.

## Earnings comparison

The earnings data is filtered to:

```text
area == "Nepal"
sex == "Total"
employees_only == True
```

The chart uses `average_monthly_earnings_npr`. The CSV also retains `median_monthly_earnings_npr` for optional analysis.

## Chart outputs

The notebook recreates:

- `figure_1_two_labour_market_measures.png` - a side-by-side comparison of the employment-to-population ratio and unemployment rate.
- `figure_2_earnings_by_education.png` - average monthly employee earnings for the selected broad categories.

Both charts are saved in the project root. They use the national Total rows and label the source table in the footer.

## Reproducibility

Reproducibility means that the notebook performs the same filtering and calculations against the checked-in CSV data. It does not mean the original survey microdata is included, because this repository contains published-table transcriptions only.

## Interpretation limits

- Table 1.7 counts are rounded and recorded in thousands.
- Table 3.30 is employee-only.
- Broad education categories can conceal substantial differences by field, occupation, region, sex, age, and experience.
- The figures describe the survey period and are not estimates for 2026 or a later period.
- The data are cross-sectional aggregates, so they cannot establish that education caused employment or earnings differences.
