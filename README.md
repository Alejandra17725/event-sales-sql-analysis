# Event Sales and Contribution Analysis with SQL

## Overview
An introductory portfolio project analyzing 200 synthetic event
records generated using Mockaroo.

The analysis compares revenue, direct costs and contribution
across event types and seasons.

## Business Questions
- How does contribution differ between summer and winter?
- Which event types generate the highest total contribution?
- Which event types have the highest contribution per event?
- How many events have direct costs exceeding revenue?

## Tools and Skills
- SQL with SQLite
- Python and pandas
- Matplotlib
- Google Colab
- Filtering, sorting and grouped aggregations
- CASE expressions and data quality checks

## Dataset
The dataset contains five columns:

| Column | Description |
|---|---|
| event_id | Unique event identifier |
| event_type | Birthday, Corporate or School |
| season | Summer or Winter |
| revenue | Event revenue in USD |
| direct_cost | Event direct costs in USD |

Source: Mockaroo. All records are fictional.
Revenue and direct costs were generated independently.

## Key Findings
- Winter generated USD 27,035 in contribution across 101 events.
- Summer generated USD 21,742 across 99 events.
- School had the highest total contribution at USD 19,437.
- Birthday had the highest average contribution per event
  at USD 265.52 and the highest contribution margin at 29.25%.
- 66 events (33%) had direct costs exceeding revenue.

## Definitions
Contribution = revenue - direct costs.

Contribution margin = total contribution / total revenue × 100.

Contribution excludes fixed overhead and taxes and is not net profit.

## Files
- [Analysis notebook](Event_Sales_SQL_Analysis-6.ipynb)
- [Synthetic dataset](MOCK_DATA.csv)

## How to Run
1. Download the notebook and MOCK_DATA.csv from this repository.
2. Open the notebook in Google Colab.
3. Select Run all.
4. Upload MOCK_DATA.csv when prompted.
5. Review the query results, chart and conclusions.

## Limitations
This project demonstrates SQL analysis using randomly generated
data. It does not represent Kona Ice's actual performance,
establish seasonal demand or support real business recommendations.

## Author
Alejandra Díaz del Castillo
MBA in Business Analytics, Adelphi University
