# Toronto Blue Jays 2025 Postseason Pitching Analysis

## Interactive Dashboard

**[Launch the Interactive Dashboard](https://sean02lxz.github.io/blue-jays-2025-postseason-pitching/)**

Explore pitcher salaries, workload comparisons, salary-peer benchmarks, postseason performance, and management recommendations through interactive visualizations.

## Project Overview

This data science project examines the Toronto Blue Jays' pitching performance during the 2025 MLB postseason from three perspectives: salary, workload, and competitive performance.

**Main Research Question:**

How effectively did Toronto Blue Jays pitchers perform during the 2025 postseason relative to their salaries, workloads, and opposing teams?

## Dataset Overview

| Metric | Value |
|---|---:|
| Total pitch records | 14,096 |
| Qualifying plate appearances | 3,564 |
| Postseason pitchers | 143 |
| Toronto Blue Jays pitchers | 15 |
| Toronto postseason games | 18 |
| Combined annual salaries of Toronto pitchers analyzed | $100.37M |

## Research Questions

### RQ1 — Salary and Pitcher Performance

How did Blue Jays pitchers perform compared with similarly paid postseason pitchers, and was salary associated with postseason performance?

Three benchmarking methods were implemented:

- V1: Salary quartile median
- V2: 10 nearest-salary peers
- V3: Plate-appearance-weighted nearest-salary benchmark

Spearman's rank correlation was used to investigate the association between annual salary and postseason pitching performance.

### RQ2 — Workload Comparison

How did Blue Jays pitchers perform compared with teammates who faced similar numbers of qualifying plate appearances?

We identified 14 workload-matched pitcher pairs and used bootstrapping to estimate uncertainty in the performance difference between Kevin Gausman and Trey Yesavage.

### RQ3 — Series-Level Performance

How did Toronto's pitchers perform compared with opposing pitchers during each postseason series?

We analyzed:

- ALDS against the New York Yankees
- ALCS against the Seattle Mariners
- World Series against the Los Angeles Dodgers

Team-level and individual pitcher comparisons were conducted, supported by game-level bootstrap confidence intervals for team differences.

## Tools and Methods

**Technologies:** Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, SciPy, HTML, CSS, and JavaScript.

**Analytical and statistical methods:**

- Data cleaning and integration
- Feature engineering
- Exploratory Data Analysis (EDA)
- Weighted On-Base Average (wOBA) calculations
- Salary-based peer benchmarking
- Workload-matched comparisons
- Spearman's rank correlation
- Bootstrap confidence intervals
- Interactive data visualization

## Key Findings

- Salary showed no statistically significant monotonic association with postseason wOBA allowed among the 63 qualifying pitchers (Spearman ρ = 0.0375, p = 0.7706).
- Kevin Gausman, Chris Bassitt, Eric Lauer, and Jeff Hoffman outperformed all three of their respective salary-peer benchmarks.
- Despite a $22.24 million annual salary difference, Gausman and Yesavage handled comparable postseason workloads. Their observed performance difference was not statistically conclusive.
- Toronto recorded lower wOBA allowed than its opposing pitching staff in all three postseason series, although the 95% game-level bootstrap confidence intervals included zero.
- Gausman demonstrated relatively consistent observed pitching performance across all three postseason rounds.

## Business Recommendations

The findings were used to inform three areas of management decision-making:

- **Roster and payroll allocation:** Prioritize effective pitching depth and consider performance relative to similarly compensated pitchers.
- **Workload and compensation:** Recognize workload contributions alongside individual effectiveness when evaluating pitcher responsibilities and future compensation.
- **Rotation planning:** Consider performance consistency across opponents, retain experienced rotation anchors, and support the development of younger pitchers.

## Data Sources

- MLB Statcast / Baseball Savant — 2025 postseason pitch-by-pitch data.
- [2025 MLB Contract Efficiency](https://github.com/leo-sykucki/2025-mlb-contract-efficiency) — Cot's-derived salary records.
- [2025 MLB Payroll Evaluation](https://github.com/Owen-Quast/war-and-payroll-evaluation-2025) — supplementary salary records.
- FanGraphs, Baseball Almanac, and The Baseball Cube — additional salary references.

Original third-party datasets are not redistributed in this repository. They must be obtained separately in accordance with their providers' terms.


## Files Description 

| Jupyter Notebook | Data preparation, exploratory analysis, benchmarking, and statistical testing |
| Interactive Dashboard | Interactive visualizations and management recommendations |
| Final Report | Detailed methodology, findings, conclusions, and limitations |


## Limitations

This project focuses on a single postseason. Differences in sample sizes, pitcher roles, opposing lineups, and salary data sources may affect the comparisons.

Salary figures represent annual player compensation rather than postseason-only pay or the actual prorated payroll paid by Toronto.

The findings are observational and should not be interpreted as causal relationships or definitive predictions of future performance.

## Academic Disclaimer

This project was completed as part of MATH 1130 — Introduction to Data Science at York University.

This is an academic project and is not affiliated with Major League Baseball or the Toronto Blue Jays.
