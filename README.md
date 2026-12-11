# b2b-rfm-profit-maintenance-triage
Evaluates customers orders with a RFM Score, Maintenance Index, and Categorizes them.
# B2B Customer Profitability & Maintenance Triage (RFM + Behavioral Effort)

An end-to-end customer segmentation and account triage pipeline built in Python and Tableau Public. Rather than ranking B2B accounts solely on top-line revenue or order frequency, this project pairs **simulated gross profit** with a behavioral **Maintenance Load Index (0–100)** to isolate high-margin winners from high-friction accounts.

## Live Interactive Dashboards
* **Main Dashboard (K-Means + Profit vs. Maintenance Matrix):** `https://public.tableau.com/views/rfm_profit_maintenance/B2BProfitMaintenanceDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link`
* **Plan B Dashboard (Deterministic 1–5 RFM Score Grid):** 'https://public.tableau.com/views/rfm_Scores/RFMScores-PlanB?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link'
## Key Features
* **Audited ETL Pipeline:** Combines multi-year transaction records, captures pre-filter cancellation counts (`Invoice` starting with `'C'`) as an operational friction signal, and logs row drops step-by-step.
* **Profit & Effort Modeling:** Computes `Est_Gross_Profit` alongside a percentile-ranked `Maintenance_Load_Index` (`45%` order frequency + `30%` inverse AOV + `25%` cancellation rate).
* **Dual Segmentation Lenses:**
  * **Primary Model:** K-Means clustering (`k = 4`) paired with a median-split `Q1–Q4` Profit vs. Maintenance triage matrix.
  * **Plan B Fallback:** Rule-based `1–5` quantile scoring (`3–15` total) with deterministic `RFM_Tier_Action` recommendations for non-technical auditability.

## Repository Contents
* `notebooks/` & `src/`: Reproducible Python pipeline (`pandas`, `numpy`, `scikit-learn`, `seaborn`).
* `docs/case_study_summary.md`: One-page executive case study.
* `assets/`: High-resolution dashboard screenshots and cluster visuals.

## Data Privacy & Source Note
Raw transaction workbooks and exported customer-level spreadsheets are excluded from this repository. The pipeline was developed and validated using the public UCI Online Retail II transaction structure with simulated line-item margin assumptions.
