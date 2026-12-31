# Nykaa Beauty Repeat Purchase and Basket Analysis

## Overview

This is a learning portfolio project by Arijit Majumder, MBA Data Analytics graduate and fresher Data Analyst.
Industry: E-commerce beauty retail. Primary tool: Power BI. Dashboard font: Century Gothic style geometric sans.

Business question: Which beauty categories bring customers back within ninety days without relying only on sale days?

## Data honesty note

The dataset is clearly labelled realistic synthetic data generated for learning.
It is not internal company data and it does not claim any real company performance.
Every insight below was computed from the included cleaned CSV with 2,400 records.

## Dashboard

![Dashboard](dashboard.png)

The dashboard uses a company inspired colour theme, KPI cards, a category bar chart,
a monthly trend, an outcome rate chart and a scatter view. It is not a plain white template.

## Key insights

| Metric | Value | Business meaning |
|---|---|---|
| Records analysed | 2,400 | Enough rows to compare categories and months with stable averages |
| Total basket value inr | 1.39 crore INR | Overall scale of the analysed activity |
| Average basket value inr | 5,791 INR | Typical value before skew is considered |
| Median basket value inr | 5,470 INR | Midpoint record, useful beside the mean |
| Average products per basket | 6.5 | Operating level of the secondary driver |
| Repeat Purchase 90D rate | 42.0% | Share of records reaching the tracked outcome |
| Top category | Wellness | Largest contributor at 20.8% of total value |
| Top segment | Repeat Buyer | Largest segment at 25.3% of total value |
| Peak month | May 2025 | Highest monthly total at 13.51 lakh INR |
| Correlation, value with secondary metric | 0.37 | Direction and strength of association, not causation |
| Average rating | 3.98 out of 5 | Experience quality signal in the synthetic records |

## Category summary

| Beauty Category | Records | Total value | Outcome rate |
|---|---|---|---|
| Wellness | 360 | 28.85 lakh INR | 49.7% |
| Bath and Body | 395 | 27.93 lakh INR | 40.5% |
| Fragrance | 373 | 23.81 lakh INR | 43.7% |
| Skincare | 539 | 21.36 lakh INR | 39.1% |
| Hair Care | 380 | 20.88 lakh INR | 42.1% |
| Makeup | 353 | 16.15 lakh INR | 38.5% |

## Segment summary

| Customer Segment | Records | Total value | Outcome rate |
|---|---|---|---|
| Repeat Buyer | 601 | 35.11 lakh INR | 39.8% |
| New Buyer | 600 | 34.75 lakh INR | 44.5% |
| Luxe Buyer | 602 | 34.71 lakh INR | 40.7% |
| Sale Hunter | 597 | 34.43 lakh INR | 43.2% |

## Process, step by step

1. Framed the business question before touching the data, so every chart answers a decision.
2. Generated clearly labelled synthetic records with a fixed random seed for reproducibility.
3. Checked missing values, duplicates, date range and numeric ranges after generation.
4. Standardised category and segment labels so grouping does not split the same label twice.
5. Created the cleaned CSV with one row per record and typed columns for basket_value_inr, products_per_basket and repeat_purchase_90d.
6. Aggregated by beauty_category to compare volume, total value, average value and outcome rate together.
7. Aggregated by customer_segment to see whether segment mix explains category differences.
8. Built a monthly trend to separate steady movement from one month spikes.
9. Compared mean with median to spot skew from large records.
10. Measured correlation between basket_value_inr and products_per_basket and treated it as association, not proof of cause.
11. Ranked categories and segments so recommendations start where impact is largest.
12. Designed the dashboard with KPI cards first, then category, trend, outcome and scatter views.
13. Used Century Gothic style geometric sans on the dashboard so this project has its own visual identity.
14. Wrote findings only from numbers computed in the included data file.
15. Added limitations and a short interview explanation so the work can be defended honestly.

## Findings and recommendations

### Finding 1: Wellness leads on total value

It contributes 28.85 lakh INR, which is 20.8% of the total across 2,400 records.

Recommendation: Protect the drivers behind this category first, because small percentage gains here move the overall number most.

### Finding 2: Wellness has the strongest outcome rate

Its repeat purchase 90d rate is 49.7%, against 38.5% for Makeup.

Recommendation: Study what differs in process, mix and timing before copying the playbook to weaker categories.

### Finding 3: Repeat Buyer is the largest segment

It accounts for 25.3% of total value.

Recommendation: Segment level targets should reflect this weight instead of treating every segment as equal.

### Finding 4: Peak month was May 2025

Monthly value reached 13.51 lakh INR in that month.

Recommendation: Check whether seasonality, campaigns or supply explain the peak before forecasting it forward.

### Finding 5: Average value sits above the median

Mean is 5,791 INR and median is 5,470 INR, so larger records pull the average up.

Recommendation: Report median beside mean in reviews so a few large records do not hide the typical experience.

### Finding 6: Secondary metric moves with value, correlation 0.37

Average products per basket is 6.5 across the dataset.

Recommendation: Treat this as association only. Test changes on a small cohort before claiming cause and effect.

### Finding 7: Overall outcome rate is 42.0%

Average rating is 3.98 out of 5 in the synthetic records.

Recommendation: Set the next improvement target from the best category rate, then track weekly with the same definition.

## Files

| File | Purpose |
|---|---|
| README.md | Project file described in the run section |
| dashboard.png | Project file described in the run section |
| data/nykaa_beauty_repeat_powerbi_cleaned.csv | Project file described in the run section |
| linkedin_draft.md | Project file described in the run section |
| DAX_measures.dax | Project file described in the run section |

## How to run or recreate

1. Open the cleaned CSV in the data folder and confirm the column names.
2. Recreate the KPI cards from the key insights table definitions.
3. Build the category bar chart, monthly trend, outcome rate chart and scatter view in that order.
4. Apply the colour theme and the Century Gothic style geometric sans font family used on dashboard.png.
5. For SQL files, load the CSV into a table named records and run queries in order.
6. For Excel files, start on the Summary sheet, then inspect Data and Formulas Used.
7. For the Docker project, run docker compose up from the project folder, then open localhost port 8501.
8. Containers were not claimed as run during creation. The compose file is provided for local verification.

## Skills demonstrated

1. Business question framing for e-commerce beauty retail analytics.
2. Data cleaning and typed CSV preparation.
3. Aggregation by category, segment and month.
4. KPI definition with mean, median, share and outcome rate.
5. Correlation reading with honest causation limits.
6. Dashboard storytelling with colour, hierarchy and a distinct font.
7. Tool specific work in Power BI.
8. Recommendation writing tied to computed evidence.

## What I learned

1. Averages need medians beside them when large records skew the mean.
2. Category rank changes when volume, value and outcome rate are read together.
3. Monthly peaks need a seasonality check before they become forecasts.
4. A dashboard reads faster when KPI cards answer scale before charts explain mix.
5. Honest synthetic data labelling keeps a learning portfolio credible in interviews.

## Limitations

1. Synthetic data cannot prove real customer or company behaviour.
2. No cost, margin or competitor data is included, so profit conclusions are out of scope.
3. Correlation in this file does not establish cause and effect.
4. Category effects were built into generation, so real data may rank categories differently.
5. The next version should use a public dataset with a cited source and refresh the findings.

## Sixty second interview explanation

I built this e-commerce beauty retail project to answer one question: Which beauty categories bring customers back within ninety days without relying only on sale days?
I prepared 2,400 clearly labelled synthetic records, cleaned them into one typed table,
then compared category, segment and monthly views. The headline result is that
Wellness contributes 20.8% of total value, while
Wellness reaches a 49.7% outcome rate.
I used Power BI for the analysis layer and designed the dashboard in Century Gothic style geometric sans
so the story is readable in under a minute. My recommendation is to protect the
leading category, learn from the best outcome rate, and test changes on a small
cohort before scaling, because correlation here is not proof of causation.

## Author

Arijit Majumder, fresher Data Analyst. Strongest tools: Power BI, Advanced Excel and SQL.
