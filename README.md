# rabtech-aiml-task2-ml-problem-framing
ML Problem-Framing Memo, Responsible Data Card, Risk Register, and leak-free baseline churn model (DummyClassifier + balanced Logistic Regression) — RabTech Academy AI/ML Internship Task 2.
## 1. ML Problem-Framing Memo

* **Business Decision:** Should the customer success team proactively offer a retention incentive (e.g., discount, check-in call, or plan upgrade) to a given customer this month?
* **Is ML Justified?** Yes—only if the cost of manually reviewing every customer is too high and retention incentives have a measurable cost. If simple rules (e.g., *flag anyone who hasn't logged in for 30 days*) achieve comparable recall, a non-ML heuristic should be kept as the production fallback.
* **Prediction Target (`y`):** Binary classification — whether a customer will churn (`1`) or remain active (`0`) within the action window.
* **Unit of Observation:** One unique customer account (`customer_id`) at a fixed monthly snapshot date.
* **Action Window:** **30 days** ahead of renewal/billing date (gives the team enough time to reach out before cancellation).
* **Non-ML Baseline:**
  * **Dummy Baseline:** Always predict the majority class (0 / No Churn) to establish the minimum accuracy floor.
  * **Rule-Based Heuristic:** Flag any customer with *high support tickets* OR *month-to-month contract + low tenure* as at-risk.
* **Metrics & Error Costs:**
  * **Primary Model Metrics:** **PR-AUC** (Precision-Recall Area Under Curve) and **Recall** at a fixed outreach budget (e.g., top 10–20% highest-risk customers), since churn datasets are typically imbalanced.
  * **Primary Business Metric:** Net retention revenue saved minus incentive cost.
  * **False Positive (FP) Cost (Low–Medium):** Offering a discount or call to a customer who would have stayed anyway — costs the retention discount amount and minor support time, but rarely harms the relationship.
  * **False Negative (FN) Cost (High):** Failing to flag a customer who actually churns — loses the full **Customer Lifetime Value (CLV)** and recurring subscription revenue.

---

## 2. Responsible Data Card

| Section | Details |
| :--- | :--- |
| **Dataset Name & Source** | `customer-churn-training.csv` — Provided as part of the RabTech Academy AI/ML virtual internship curriculum. |
| **Provenance & Intended Use** | Synthetic/educational labeled dataset for customer churn baseline modeling. Intended solely for educational prototyping and problem-framing practice; **not** for production credit, pricing, or punitive decisions. |
| **Consent & Privacy** | Contains no real-world PII (names, phone numbers, emails) if anonymized. For production deployment, explicit customer consent under applicable privacy frameworks (e.g., India's DPDP Act, GDPR) is required before using behavioral or demographic signals for automated targeting. |
| **Sensitive Attributes** | Any demographic fields (e.g., `gender`, `age`, `senior_citizen`, `location`) must be excluded from direct targeting or audited for disparate impact so retention offers are not unfairly withheld from protected groups. |
| **Missingness & Data Quality** | Numeric missing values (e.g., `TotalCharges` or usage metrics) must be inspected and imputed using **median** (fitted only on the training split). Categorical missing values should be imputed with a dedicated `"Unknown"` category rather than dropped silently. |
| **Leakage Risks** | Features recorded *after* or *during* the cancellation process (e.g., `cancellation_reason`, `refund_issued`, `account_closed_date`, or `tenure` measured after the snapshot date) must be strictly excluded. All scalers and imputers must be fitted **only on `X_train`**, never on the full dataset. |
| **Fallback Plan** | If model drift occurs or data pipelines fail, fall back to the rule-based heuristic (*recent inactivity + open billing tickets*) and route high-value accounts to manual review. |

---

## 4. Risk Register

| Risk ID | Risk Description | Likelihood | Impact | Mitigation / Fallback |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | **Target / Temporal Leakage:** Future events (post-churn signals) accidentally leak into training features, inflating offline AUC. | Medium | High | Audit feature timestamps; fit all imputers/scalers strictly inside the training split; use time-based splits when dates are available. |
| **R2** | **Class Imbalance:** A dummy model predicting "No Churn" gets high accuracy while missing all real churners. | High | High | Track **PR-AUC** and **Recall** instead of raw accuracy; use `class_weight="balanced"` and threshold tuning based on FP/FN costs. |
| **R3** | **Fairness / Disparate Impact:** Sensitive attributes skew retention offers toward certain demographics. | Medium | Medium | Exclude sensitive attributes from training and monitor outreach rates across segments before deployment. |
| **R4** | **Offer Fatigue / Cannibalization:** Over-contacting loyal customers trains them to expect discounts to stay. | Medium | Medium | Cap outreach to the top high-risk decile, run A/B holdout tests, and prefer non-monetary check-ins first. |
| **R5** | **Data Drift:** Customer behavior shifts after pricing or product changes, degrading model accuracy. | Medium | High | Monitor monthly feature distributions and precision@k; trigger retraining or fall back to the rule-based heuristic if performance drops >10%. |
