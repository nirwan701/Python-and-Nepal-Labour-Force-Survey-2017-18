# Data Dictionary

## Employment and labour-force data

File: [`employment_status_national_2017_18.csv`](../employment_status_national_2017_18.csv)

| Field | Type | Description |
|---|---|---|
| `survey_period` | string | Survey period: 2017/18 |
| `area` | string | Geographic area; prepared data contains the national area, Nepal |
| `sex` | string | Male, Female, or Total |
| `education_level` | string | Broad education category published in Table 1.7 |
| `employed_thousand` | integer | Employed population estimate, in thousands |
| `unemployed_thousand` | integer | Unemployed population estimate, in thousands |
| `outside_labour_force_thousand` | integer | Population outside the labour force, in thousands |
| `total_population_thousand` | integer | Total population estimate for the category, in thousands |
| `source_table` | string | Published source table |
| `source_url` | string | Direct source document and printed-page link |

### Important national rows

The CSV includes separate Male, Female, and Total rows. The notebook uses only `sex == "Total"`. Do not sum Male and Female to reconstruct Total because the Total rows are already complete aggregates.

## Earnings data

File: [`earnings_by_education_national_2017_18.csv`](../earnings_by_education_national_2017_18.csv)

| Field | Type | Description |
|---|---|---|
| `survey_period` | string | Survey period: 2017/18 |
| `area` | string | Geographic area; prepared data contains the national area, Nepal |
| `sex` | string | Male, Female, or Total |
| `education_level` | string | Broad education category published in Table 3.30 |
| `average_monthly_earnings_npr` | integer | Mean monthly earnings, NPR |
| `median_monthly_earnings_npr` | integer | Median monthly earnings, NPR |
| `employees_only` | boolean | True for every row in this employee-only table |
| `source_table` | string | Published source table |
| `source_url` | string | Direct source document and printed-page link |

## Category boundaries

The earnings category names follow the published table. "Tertiary", "Bachelor level and equivalent", "Master", and "Degree" are broad official categories; they are not a complete or field-specific map of Nepal's education system.
