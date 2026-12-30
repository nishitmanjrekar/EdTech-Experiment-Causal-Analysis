# EdTech Experiment & Causal Analysis

End-to-end experimentation and causal inference project evaluating two initiatives at a fictional multi-center coaching institute chain in Ahmedabad, separating true educational impact from seasonal trends.

> **Data Basis & Reproducibility:** Because no raw CSV dataset was provided with the brief, a fully reproducible synthetic dataset (`np.random.seed(42)`) was generated in Python: **402,000** operational learner-record rows (Ahmedabad vs. Surat, Jul–Dec 2025) and **10,000** A/B experiment learners replicating duplicate enrollments, ghost active drop-outs, and missing recorded-session attendance.

## Executive Decision
- **New Initiative (A/B Test):** **GO** for targeted rollout to **Hybrid batches** (+6.65 pp lift, 95% CI: [+3.69%, +9.61%], p < 0.0001); **EXTEND** testing for **Offline batches** (+2.06 pp lift, 95% CI: [-0.37%, +4.49%], p = 0.0970).
- **Last Quarter's Ahmedabad Change (DiD):** Confirmed real causal impact of **+4.49 assessment points** (95% CI: [+4.31, +4.67], p < 0.0001) after separating **+2.98 points** of Q2 seasonality observed in Surat.

## Summary of Results

| Analysis | Metric / Segment | Estimate | 95% CI | p-value | Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Data Cleaning | Dupes removed / Ghosts / Recorded NaNs | 3,303 / 3,373 / 119,375 | n/a | n/a | 77.40% live attendance |
| Power Analysis | MDE = +3.0 pp (80% power, α = 0.05) | 4,129 / arm (8,258 total) | n/a | n/a | ~4 weeks runtime |
| Diagnostics | SRM / pre_score / mode balance | n/a | n/a | 0.1285 / 0.5020 / 0.8903 | PASS |
| A/B Primary | Course completion (Overall Welch) | +3.89 pp | [+2.01%, +5.77%] | < 0.0001 | Bootstrap: [+1.88%, +5.79%] |
| A/B Segment | Hybrid batches (n = 3,997) | +6.65 pp | [+3.69%, +9.61%] | < 0.0001 | **GO** |
| A/B Segment | Offline batches (n = 6,003) | +2.06 pp | [-0.37%, +4.49%] | 0.0970 | **EXTEND** |
| Guardrail | Refund rate | +0.53 pp | [-0.19%, +1.26%] | 0.1508 | Monitor post-launch |
| DiD (Q2) | Assessment score (Ahmedabad vs. Surat) | +4.49 pts | [+4.31, +4.67] | < 0.0001 | Pre-trends p = 0.1395 |
| CUPED (Stretch) | Binary completion / Cont. score* | -0.64% / -67.44% var. | n/a | n/a | Up to ~67.4% shorter test |

*\*Illustrative comparison on Q2 continuous `assessment_score` showing why CUPED gains depend on covariate correlation.*

## Files in This Repository
- `edtech_experiment_causal_analysis.ipynb` — Complete Python workflow (synthetic data generation, cleaning, power analysis, A/B testing, DiD, parallel-trends test, clustered SEs, and CUPED).
- `EdTech_Experiment_Causal_Analysis_Report.docx` — Full project report with 1-page Executive Decision Memo, Experiment Design Document, charts, and Threats to Causal Validity.
- `requirements.txt` — Python dependencies required to reproduce all outputs.

## How to Run
1. Open `edtech_experiment_causal_analysis.ipynb` in Google Colab or Jupyter Notebook.
2. Install packages if running locally: `pip install -r requirements.txt`
3. Click **Run All** — Cell 1 generates both datasets deterministically (`seed=42`) and Cells 2–7 reproduce every table, statistic, and chart.
```[cite: 3, 10]

If you get stuck on any screen while uploading to GitHub, share a screenshot or tell me which step you're on and I'll walk you right through it.
