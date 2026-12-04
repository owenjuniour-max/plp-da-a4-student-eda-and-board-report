# Student Performance EDA & Duka Electronics H1 2026 Board Report

**Analyst:** Owen Juniour  
**Cohort:** PLP Data Analytics — Week 4  
**Repository:** `plp-da-a4-student-eda-and-board-report`

---

## Project Summary

This repository delivers two complementary analytics engagements:

1. **Engagement 1 — County Education Office (`student_eda.ipynb`)**: Systematic five-step Exploratory Data Analysis (Structure, Univariate, Bivariate, Multivariate, Hypotheses) on `student_performance.csv` (1,200 learners, seed 55) to identify At Risk students and advise the County Director of Education on targeting a learner-support programme.
2. **Engagement 2 — Duka Electronics Board (`board_report.ipynb`, `reports/duka_board_report.png`, `dashboard.md`)**: Story-driven H1 2026 visual report and Looker Studio dashboard built from `duka_sales.csv` (1,000 orders, seed 2026), featuring a before-and-after chart makeover and a mobile-ready single-page board briefing.

---

## How to Run

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Regenerate both raw datasets (seeds 55 and 2026):
   ```bash
   python generate_data.py
   ```
3. Run `student_eda.ipynb` and `board_report.ipynb` from top to bottom in Jupyter / VS Code / Colab to refresh all figures in `figures/` and `reports/duka_board_report.png`.

---

## Five Key EDA Insights (County Education Office)

1. **Overall Performance & Risk Share**: Across 1200 students, the mean `average_score` is **72.01** (median **71.67**, SD **9.11**), with **99 learners (8.3%)** in the **At Risk (< 60)** band, **56.0%** Meeting (60–74), and **35.8%** Exceeding (≥ 75).
2. **Right-Skewed Study Habits**: Weekly `study_hours` has a median of **4.5 hrs** (mean **5.1 hrs**, IQR **3.8 hrs**, skewness **1.17**), with **29 upper outliers** above the **12.4 hr** IQR fence.
3. **Strongest Academic Correlates**: `study_hours` (**r = 0.704**) and `attendance_rate` (**r = 0.359**) are the two strongest predictor correlations with `average_score`, while all three subject scores move closely together (**r = 0.814** for Math vs. Average Score).
4. **County Disparity**: **Nairobi** shows the highest share of At Risk learners at **9.2%**, compared with **Nakuru** at **6.4%**, highlighting geographic targets for county support.
5. **Persistent Private-School Advantage**: Private-school learners average **76.01** versus **70.46** in Public schools (**+5.55 points**), and multivariate pivot tables confirm this gap persists across every attendance band and study-hour quartile.

---

## Board Summary (Duka Electronics — H1 2026)

In the first half of 2026, Duka Electronics generated KES 71.79 million across 1,000 orders, averaging KES 71,793 per transaction. Revenue is heavily concentrated in high-ticket computing: Laptops (KES 41.53M) and Tablets (KES 19.35M) deliver 84.8% of total revenue, while Nairobi leads all branches at 36.4% of sales compared with Eldoret at KES 8.84M. Monthly turnover peaked in April (KES 13.52M) before softening to KES 10.90M in June. Although In-store purchases represent 57.1% of revenue (KES 70,759 average order), Phone orders (KES 79,576) and Online orders (KES 71,207) achieve stronger basket values. For H2 2026, the board should protect Laptop and Tablet stock in Nairobi while expanding Online and Phone-order campaigns across regional branches to lift order volume outside the capital.

---

## One-Page Board Report

![Duka Electronics H1 2026 Board Report](reports/duka_board_report.png)
