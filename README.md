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

Data preparation notes:

- No missing values. `EmployeeCount`, `StandardHours` and `Over18` hold a single value in every row and are dropped.
- `DailyRate`, `HourlyRate` and `MonthlyRate` are uncorrelated with `MonthlyIncome` (|r| < 0.04), so `MonthlyIncome` is used as the pay measure.

## Approach

| Step | Tool | Output |
|---|---|---|
| Clean and prepare | Power Query | Cleaned table, job level mapping |
| Pay structure and compa-ratio | Power BI (DAX) | Pay bands, compa-ratio, range penetration |
| Pay equity | Python (statsmodels) | Raw vs adjusted gender pay gap |
| Merit budget scenarios | Excel | Cost of targeted adjustments |
| Reporting | Power BI | Dashboard and executive summary |

## Key Findings

1. **Pay structure:** median monthly income rises with job level: 2,670 (L1), 5,340 (L2), 9,980 (L3), 16,154 (L4), 19,232 (L5). Adjacent levels overlap, for example the highest L2 income (9,998) is above the lowest L3 income (5,210).
2. **Compa-ratio** (income divided by the median of the employee's job level): only 39.8% of employees are within 0.90-1.10. 14.7% are below 0.80 and 18.7% are above 1.20.
3. **Attrition by compa-ratio zone:** 20.8% of employees below 0.80 left, compared with 14.7% in the 0.90-1.10 zone and 13.5% above 1.20. This is an association and was not tested for causality.
4. **Gender pay gap:**
   - Raw median gap: women earn 5.0% more than men, because women are more represented at higher job levels.
  - Within job levels the gap ranges from -2.5% to +2.0%.
   - After controlling for level, experience, education and role, the gap is +0.4% for men (95% CI: -2.0% to +2.7%, p = 0.76), not statistically distinguishable from zero.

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
- Compa-ratio midpoints are the dataset's own level medians, not a real salary policy, so about half of employees fall on each side by construction.
- `PerformanceRating` takes only the values 3 and 4, so pay-for-performance cannot be assessed.
- The attrition differences between compa-ratio zones were not tested for statistical significance.

## Tech Stack

Power Query · Power BI (DAX) · Excel · Python (pandas, statsmodels) · Git

## How to Run

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/01_eda.ipynb` and `notebooks/02_pay_equity.ipynb` and run the cells in order.

## License

MIT