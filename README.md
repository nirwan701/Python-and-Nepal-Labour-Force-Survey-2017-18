# Nepal Labour Force Survey 2017/18: Education and Work

![Employment and unemployment indicators by education](figure_1_two_labour_market_measures.png)

A reproducible Python analysis of Nepal's **Labour Force Survey 2017/18**, examining the relationship between education categories and two labour-market outcomes.

The chart compares two figures that are easy to mix up:

- **Employment-to-population ratio:** employed people divided by the full population in that education category.
- **Unemployment rate:** unemployed people divided by the labour force (employed + unemployed).

Among the two broad categories reported in Table 1.7, the national Total rows show an employment-to-population ratio of **43.1% for Secondary** education and **61.8% for Tertiary** education. The unemployment rate is **15.2%** and **8.4%**, respectively.

![Average monthly employee earnings by education category](figure_2_earnings_by_education.png)

Table 3.30, which covers employees only, reports average monthly earnings of **NPR 16,937 for Secondary**, **NPR 25,787 for Tertiary**, **NPR 23,091 for Bachelor level and equivalent**, **NPR 30,526 for Master**, and **NPR 35,907 for Degree**.

> [!IMPORTANT]
> These are 2017/18 descriptive estimates, not current salaries or a causal assessment. Higher education categories are associated with different outcomes in these tables, but the aggregated data does not identify majors, control for experience or occupation, or establish that education caused the differences.

## Explore the analysis

- **[Open the analysis notebook](analysis_notebook.ipynb)** - loads the prepared CSVs, derives the indicators, and recreates both charts.
- **[Read the project wiki](wiki/Home.md)** - detailed methodology, indicator definitions, data dictionary, and interpretation guidance.
- **[View the labour-market data](employment_status_national_2017_18.csv)** - national male, female, and total rows from Table 1.7.
- **[View the earnings data](earnings_by_education_national_2017_18.csv)** - national male, female, and total rows from Table 3.30.

## Quick start

Python 3.9+ is recommended.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook analysis_notebook.ipynb
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

Run all notebook cells to:

1. Use only the national `Total` rows.
2. Calculate the employment-to-population ratio and unemployment rate.
3. Filter the employee earnings comparison.
4. Recreate and save both PNG charts in the project root.

## Project structure

```text
.
|-- analysis_notebook.ipynb
|-- employment_status_national_2017_18.csv
|-- earnings_by_education_national_2017_18.csv
|-- figure_1_two_labour_market_measures.png
|-- figure_2_earnings_by_education.png
|-- requirements.txt
|-- README.md
`-- wiki/
    |-- Home.md
    |-- _Sidebar.md
    |-- Methodology.md
    `-- Data-Dictionary.md
```

## Reproducible formulas

For a national education category in Table 1.7:

```text
Labour force = employed + unemployed
Employment-to-population ratio = 100 x employed / total population
Unemployment rate = 100 x unemployed / labour force
```

The counts are in thousands. Population counts in Table 1.7 are rounded published estimates.

The earnings comparison uses `average_monthly_earnings_npr` from Table 3.30. Both average and median values are included in the CSV; the published chart visualizes the average.

## Scope and limitations

- Table 1.7 is used for the labour-market indicators.
- Table 3.30 covers employees and should not be treated as a salary distribution for all people in an education category.
- Broad education categories do not represent majors or degree fields.
- The data describe 2017/18 and may not reflect more recent labour-market conditions.
- The source tables are transcribed into CSV files and contain no survey microdata or statistical weights.
- Published counts and rates are rounded and do not support individual-level inference.
- The analysis is descriptive and does not establish causation.

## Official sources

- [Nepal Labour Force Survey 2017/18 - NSO dataset page](https://data.nsonepal.gov.np/dataset/nepal-labour-force-survey-2018)
- [Table 1.7, printed page 77](https://data.nsonepal.gov.np/dataset/a095d482-4f68-4aec-809b-ae8041d3817c/resource/9f5e1585-2af7-4257-bb6b-59073b1da34f/download/labour-force-survey-2017_18.pdf#page=99)
- [Table 3.30, printed page 116](https://data.nsonepal.gov.np/dataset/a095d482-4f68-4aec-809b-ae8041d3817c/resource/9f5e1585-2af7-4257-bb6b-59073b1da34f/download/labour-force-survey-2017_18.pdf#page=138)
