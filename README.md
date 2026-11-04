# E-Commerce KPI Dashboard: Olist Orders, Jan 2017 to Aug 2018

An end-to-end analysis of nearly 100,000 e-commerce orders: cleaning the data in Python, defining KPIs, analysing it in SQL, and presenting it in an interactive Tableau dashboard.

**Live dashboard:** [https://public.tableau.com/app/profile/hlobisile.zulu/viz/E-CommerceOperationsKPIDashboard/Dashboard1]

## Question
How is the business performing month to month, and which months look unusual?

## KPIs
| KPI | Definition |
| Monthly revenue | Total payment value of delivered orders, by purchase month |
| Order volume | Number of delivered orders, by purchase month |
| Average delivery days | Mean days from purchase to delivery (orders delivered in 1 to 60 days) |
| Late delivery rate | % of delivered orders that arrived after the estimated date |

## Method
1. Cleaned dates, handled missing values, kept delivered orders only (Python, Pandas)
2. Built the four KPIs month by month
3. Loaded the source tables into MySQL for SQL analysis
4. Flagged unusual revenue months using Z-scores (|z| > 2)
5. Built the interactive dashboard in Tableau

## Limitations
- The first and last months in the data are nearly empty, so I excluded them
- A Z-score flags an unusual month but does not explain it
- This is descriptive analysis: it shows what happened, not why

## Repository
- `notebooks/` Python analysis
- `sql/` SQL queries
- `outputs/` KPI tables used by Tableau

## Data
Brazilian E-Commerce Public Dataset by Olist, on Kaggle. The raw files are not included. To reproduce, download them from Kaggle into a `data/` folder.
