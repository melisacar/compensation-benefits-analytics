# Compensation & Benefits Analytics

An end-to-end compensation analysis built the way a C&B analyst works: pay structure, compa-ratio, pay equity and merit budget scenarios.

> **Note:** This is a portfolio project using an illustrative, fictional HR dataset. Findings do not describe any real company.

## Business Questions

1. How is pay distributed across job levels, and where are the pay bands?
2. Who is paid below or above their level's midpoint (compa-ratio, range penetration)?
3. Is there a gender pay gap, and does it remain after controlling for level, role and tenure?
4. Is low compa-ratio associated with attrition?
5. What would a targeted pay adjustment cost?

## Dataset

IBM HR Analytics Employee Attrition & Performance (Kaggle), 1,470 employees, fictional.
Download it from Kaggle and place the CSV in `data/raw/`. Pay currency and period are not specified in the source.

## Approach

| Step | Tool | Output |
|---|---|---|
| Clean and prepare | Power Query | Cleaned table, job level mapping |
| Pay structure and compa-ratio | Power BI (DAX) | Pay bands, compa-ratio, range penetration |
| Pay equity | Python (statsmodels) | Raw vs adjusted gender pay gap |
| Merit budget scenarios | Excel | Cost of targeted adjustments |
| Reporting | Power BI | Dashboard and executive summary |

## Key Findings

_To be added after the analysis._

## Recommendations

_To be added after the analysis._

## Dashboard

_Screenshots to be added._

## Repository Structure

See the folder layout in this repo. Definitions are in `docs/methodology.md`.

## Limitations

- Fictional dataset, results are illustrative.
- No external market benchmark in this version.
- Pay equity regression shows association, not causation.

## Tech Stack

Power Query · Power BI (DAX) · Excel · Python (pandas, statsmodels) · Git

## License

MIT