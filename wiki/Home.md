# Nepal Labour Force Survey 2017/18

This project is a small, reproducible data-analysis companion to Nepal's **Labour Force Survey 2017/18**. It extracts selected published totals into CSV files, derives two labour-market indicators, and compares employee earnings across broad education categories.

## Start here

- [Methodology](Methodology.md) - calculations, formulas, chart design, and source handling
- [Data dictionary](Data-Dictionary.md) - every CSV field and category used by the analysis
- [Repository README](https://github.com/nirwan701/Python-and-Nepal-Labour-Force-Survey-2017-18) - setup, quick start, headline findings, and project structure
- [Run the notebook](../analysis_notebook.ipynb) - reproduce the outputs step by step

## Two different questions

| Indicator | Formula | Denominator | Interpret as |
|---|---:|---|---|
| Employment-to-population ratio | employed / total population | All people in the education category | A share of the category that is employed |
| Unemployment rate | unemployed / labour force | Employed + unemployed | A share of the labour force that is unemployed |

The denominators make these figures genuinely different. A person outside the labour force contributes to the employment-to-population ratio calculation but not to the unemployment-rate calculation.

## National 2017/18 headline values

| Education category | Employment-to-population ratio | Unemployment rate |
|---|---:|---:|
| Secondary | 43.1% | 15.2% |
| Tertiary | 61.8% | 8.4% |

## Employee earnings

Table 3.30 is limited to employee respondents. The chart shows average monthly earnings in NPR:

| Education category | Average monthly earnings |
|---|---:|
| Secondary | NPR 16,937 |
| Tertiary | NPR 25,787 |
| Bachelor level and equivalent | NPR 23,091 |
| Master | NPR 30,526 |
| Degree | NPR 35,907 |

These are not graduate starting salaries, and they do not describe self-employed or unemployed people.

## Interpretation guardrails

- Do not present the figures as current estimates.
- Do not describe education categories as majors or degree fields.
- Do not infer causation from the national aggregate table.
- Do not compare Table 1.7 employment outcomes with Table 3.30 earnings as if they describe the same population.
- Do not add the Male and Female rows to the Total rows.

## Official sources

- [NSO Labour Force Survey 2017/18 dataset](https://data.nsonepal.gov.np/dataset/nepal-labour-force-survey-2018)
- [Table 1.7 PDF](https://data.nsonepal.gov.np/dataset/a095d482-4f68-4aec-809b-ae8041d3817c/resource/9f5e1585-2af7-4257-bb6b-59073b1da34f/download/labour-force-survey-2017_18.pdf#page=99)
- [Table 3.30 PDF](https://data.nsonepal.gov.np/dataset/a095d482-4f68-4aec-809b-ae8041d3817c/resource/9f5e1585-2af7-4257-bb6b-59073b1da34f/download/labour-force-survey-2017_18.pdf#page=138)
