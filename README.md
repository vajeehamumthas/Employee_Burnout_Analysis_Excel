# Employee Burnout Analysis in Tech (Excel Dashboard)

An interactive Excel dashboard that analyses burnout, stress and their drivers across **100,000 tech employees**.

## Objective
- Measure burnout and stress levels across the workforce
- Find the drivers: work hours, sleep, manager support and deadline pressure
- Compare groups by role, seniority, industry, country, gender and work mode
- Link burnout to outcomes: job change intent and support-seeking

## Dataset
- 100,000 employee records, 28 columns used
- Groups: demographics, job profile, workload and habits, support and wellbeing, outcomes
- Quality check: 0 null values, 0 duplicates

## Tools
Excel, Power Query, PivotTables, PivotCharts, Slicers, KPI cards

## Method
1. Data check (nulls, duplicates, data types)
2. Data preparation in Power Query
3. New columns: High + Severe flag, and bands for age, experience, sleep, work hours, support and deadlines
4. One master PivotTable, copied so that slicers connect to all pivots
5. Three dashboard pages with KPI cards, charts and slicers

## Dashboards
| Page | Question it answers |
|---|---|
| Burnout Overview | How widespread is burnout? |
| Burnout Drivers | What drives it? |
| Workforce Profile | Who is most affected? |

## Key findings
- **47.9%** of employees are in High or Severe burnout (average score 5.40 / 10)
- Average burnout rises from **3.3** (standard hours) to **8.8** (61+ hours a week)
- Less sleep goes with more burnout: **2.3** for the best-rested group vs **7.6** for the lowest-sleep group
- **Leads (79.7%) and Managers (79.3%)** are the most affected, compared with about 38% for Junior, Mid and Senior staff
- Job change intent rises from **16.9%** (Low burnout) to **46.5%** (Severe)
- Gender, country, age and work mode show small gaps

## Limitations
The data looks survey-style, so these results show patterns, not proven causes.

## Files
- `Employee_Burnout_Analysis.xlsx`: the dashboard workbook, including the data
- `Employee_Burnout_Analysis_Presentation_updated.pptx`: the presentation

## Author
Vajeeha Mumthas PV
[LinkedIn](https://linkedin.com/in/vajeeha-undefined-169594438) | [GitHub](https://github.com/vajeehamumthas)
