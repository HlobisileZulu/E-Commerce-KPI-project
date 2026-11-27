# E-Commerce Operations KPI Dashboard

An analysis of 96,211 delivered orders from the Olist Brazilian E-Commerce Public Dataset, January 2017 to August 2018, from raw files to an interactive dashboard.

**Live dashboard:** [Tableau Public](https://public.tableau.com/app/profile/hlobisile.zulu/viz/E-CommerceOperationsKPIDashboard/Dashboard1)

## Dashboard Image
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/41362294-fa78-4108-b16b-53cc07172db4" />


## Question
How did the business perform month to month, and which months stand out?

## KPIs
| KPI | Definition |
|---|---|
| Monthly revenue | Total payment value (BRL) of delivered orders, by purchase month |
| Order volume | Number of delivered orders, by purchase month |
| Average delivery days | Mean days from purchase to delivery (deliveries of 1 to 60 days) |
| Late delivery rate | % of delivered orders that arrived after the estimated date |

## Method
1. Cleaned dates and missing values in Python (Pandas) and kept delivered orders only
2. Calculated the four KPIs by month
3. Loaded the source tables into MySQL for SQL analysis
4. Flagged unusual months using Z-scores on monthly revenue (|z| > 2)
5. Built the interactive dashboard in Tableau Public

The first and last months in the data are nearly empty, so I excluded them. That leaves 20 months.

## What I found
- **Growth:** Monthly revenue rose from BRL 127,546 in January 2017 to BRL 1,153,528 in November 2017, about nine times higher. Orders peaked in the same month at 7,289.
- **Strain after the peak:** Average delivery time peaked at 16.0 days in February 2018, and the late delivery rate peaked at 21.4% in March 2018. Both peaks came a few months after the November 2017 order peak.
- **Recovery:** Delivery times fell to about 7 days by August 2018, while order volume stayed high.
- **Anomaly flag:** The Z-score flagged only January 2017, the smallest month. That reflects the strong growth, not a business problem.

## Limitations
- This is descriptive analysis. It shows what happened, not why, and it can't prove that the order surge caused the later delivery problems.
- The November 2017 peak coincides with Black Friday, but I haven't tested that.
- Revenue is payment value in Brazilian reais, so it includes freight.
- A Z-score on raw revenue flags the earliest month when a business is growing quickly. A trend-adjusted method would flag unusual months better.
- With only 20 months, seasonal effects can't be separated from growth.

## Repository
- `notebooks/`: Python analysis
- `sql/`: SQL queries
- `outputs/`: KPI tables used by Tableau
- `images/`: dashboard screenshot

## Data
Brazilian E-Commerce Public Dataset by Olist, on Kaggle. The raw files are not included. To reproduce the analysis, download them from Kaggle into a `data/` folder.
