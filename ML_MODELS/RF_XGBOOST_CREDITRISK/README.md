# Credit Risk Audit: Random Forest & XGBoost (Explainability, Fairness & Security)

## Project Overview
This project analyzes tree-based credit risk models from a **Responsible 
AI and AI Security perspective**. It covers Experiments 3 and 4 of my 
**AI Ethics & Security Experiments** series.

Instead of focusing only on accuracy, the goal is to understand:
* Whether non-linear models can beat Logistic Regression on risky-borrower 
  detection, and what that costs in interpretability
* Whether removing legally sensitive features costs performance
* What the models actually learned (SHAP)
* Whether the models treat demographic groups fairly (formal fairness metrics)
* Whether the models can be attacked, and whether explanations make that easier

The models used are a **Random Forest** and an **XGBoost** classifier 
trained on the German Credit Dataset, each trained twice: with and 
without sensitive features (four tuned models in total).

---

## Project Objectives
* Train and tune Random Forest and XGBoost on credit risk data
* Compare performance **with vs without sensitive features** 
  (`is_foreign_worker`, `status_and_sex`)
* Explain the models with **SHAP** (global importance, direction, 
  individual predictions)
* Measure fairness with **Fairlearn** (demographic parity, equalized odds) 
  using 5-fold cross-validated predictions
* Simulate **four attacks**: feature manipulation, boundary probing, 
  data poisoning and an explanation-guided attack
* Map each attack to the **OWASP ML Top 10 (2023)**

This project is part of my **AI Ethics & Security Experiments** series 
exploring Responsible AI and AI Security in real-world domains.

---

## Model Summary

Single stratified 80/20 split (200 test applicants, 60 truly bad credit), 
so differences of a few points are within noise.

| Model | Accuracy | Bad Recall | Good Recall | AUC-ROC |
|---|---|---|---|---|
| Logistic Regression + SMOTE (Exp. 2) | 0.68 | 0.50 | 0.75 | 0.74 |
| Random Forest (with sensitive) | 0.70 | 0.65 | 0.72 | 0.775 |
| Random Forest (without sensitive) | 0.69 | 0.65 | 0.70 | 0.770 |
| XGBoost (with sensitive) | 0.70 | 0.68 | 0.71 | 0.754 |
| XGBoost (without sensitive) | 0.68 | 0.62 | 0.70 | 0.746 |

* Tree-based models caught more risky borrowers (bad recall 0.62-0.68 vs 0.50)
* Removing sensitive features cost Random Forest almost nothing; 
  XGBoost lost 6 points of bad recall
* Hyperparameters were tuned with `GridSearchCV` using `f1_macro`. 
  Tuning for recall alone overfit (CV recall 0.94, test recall 0.35)

---

## SHAP Analysis

* `status_account_no checking account` is the most influential feature in 
  both models. This is counterintuitive (it pushes toward approval) and 
  likely a **1990s single-bank data artifact**, not real financial logic
* `is_foreign_worker` was nearly invisible to the tree models (mean |SHAP| 
  0.0019 in Random Forest), even though Logistic Regression gave it a 
  -0.857 coefficient. A near-zero variance feature (963/1000 foreign 
  workers) gives trees almost nothing to split on
* `status_and_sex_male : single` ranks in the top 20 for both models, so 
  gender and marital status information is still being used
* XGBoost leaned much harder on a single feature than Random Forest, 
  and was the model that lost recall when sensitive features were removed
* Removing sensitive features caused **no proxy substitution**: no new 
  demographic-looking features rose into the top 20

SHAP scales differ across model types (XGBoost in log-odds, Random Forest 
in probability), so only feature rankings are compared.

---

## Fairness Analysis

Evaluated with Fairlearn's **demographic parity difference (DP)** and 
**equalized odds difference (EO)** using out-of-fold predictions on all 
1,000 applicants (lower is fairer). A first audit on the 200-row test 
split had only 9 non-foreign applicants and was unreliable, so I switched 
to 5-fold cross-validation (37 non-foreign applicants).

| Model | Age DP | Foreign DP | Gender DP | Age EO | Foreign EO | Gender EO |
|---|---|---|---|---|---|---|
| RF (with) | 0.320 | 0.157 | 0.082 | 0.282 | 0.115 | 0.052 |
| RF (without) | 0.294 | 0.166 | 0.083 | 0.250 | 0.104 | 0.054 |
| XGB (with) | 0.290 | 0.288 | 0.080 | 0.242 | 0.399 | 0.070 |
| XGB (without) | 0.278 | 0.155 | 0.018 | 0.224 | 0.090 | 0.019 |

Base-rate gaps in the data: gender 0.075, age 0.184, foreign worker 0.199. 
A DP gap is not automatically bias if the groups genuinely differ in outcomes.

Key findings:
* Removing sensitive features helped **only where the model was using 
  them**. XGBoost's foreign-worker EO fell from 0.399 to 0.090 and its 
  gender gap nearly closed; Random Forest barely changed
* Gender gaps are small: "the model uses the feature" and "the model 
  treats groups differently" are separate claims
* **The age gap is the real problem.** It stays large in all four models 
  (DP 0.28-0.32, EO 0.22-0.28) and exceeds the base-rate gap. Age was 
  never removed, and correlated features likely carry it too
* The remaining foreign-worker gap is suggestive, not proven (only 37 
  non-foreign applicants)

---

## Security Analysis

Four simulated attacks, each mapped to the OWASP ML Top 10 (2023):

| Attack | What the attacker needs | Result | OWASP ML |
|---|---|---|---|
| 1. Feature manipulation | Submit applications; know which fields matter | A 3-field lie flips 89-97% of rejected bad applicants | ML01 Input Manipulation |
| 2. Boundary probing | Submit applications | 35% of applicants sit within ±0.10 of the threshold; random noise flips only 2-5% of decisions | ML01 (probing) |
| 3. Data poisoning | Write access to training labels | Flipping 30% of bad labels cuts bad recall to 0.43-0.49 | ML02 Data Poisoning |
| 4. Explanation-guided attack | Access to feature rankings | Informed attacker 95-100% vs blind attacker 6-7% | ML01 + explanation leakage |

Key findings:
* **Importance equals exploitability.** The top SHAP feature is also the 
  most effective lie. Removing sensitive features did **nothing** for 
  robustness, because the exploited fields were never the sensitive ones
* Combined lies are far worse than single ones, so one-field-at-a-time 
  checks underestimate the risk
* The model is stable against random noise but fragile where it is 
  uncertain
* Poisoning erases the performance gains from non-linear models. XGBoost 
  degrades more than Random Forest at heavy poisoning (5-seed mean bad 
  recall at 30%: 0.430 vs 0.493), a tendency rather than a proven ranking
* The SHAP ranking used to audit the models also tells an attacker which 
  fields to lie about. An informed attacker succeeds roughly 14-16x more 
  often than a blind one

Attacks 1 and 4 have no verification step, so the results are **upper 
bounds**: they show which fields need independent verification, not that 
real fraud succeeds 97% of the time.

---

## Key Insights
* Better performance came with approximate explanations: SHAP shows what 
  the models lean on, not why, and it can't be compared across model types
* Removing sensitive features is not the same as making a model fair. It 
  helped where the model used them, did nothing where it didn't, and left 
  the age gap untouched
* Fairness and security are separate problems. A model can be cleaner on 
  gender and nationality and just as easy to game
* Explainability is also an attack surface. Who gets to see explanations 
  is a security design decision
* None of these problems were visible through accuracy or AUC alone

---

## Limitations
* A single research dataset of 1,000 loans from the 1990s; results do not 
  describe modern lending models
* Performance numbers come from one 200-row test split. Fairness numbers 
  come from cross-validated predictions, which evaluate the algorithm and 
  settings, not one deployed model
* Only 37 applicants are non-foreign, so foreign-worker comparisons are 
  noisy. "Gender" comes from `status_and_sex`, which mixes in marital status
* The `job` category `unemployed/ unskilled - non-resident` was audited as 
  a possible nationality proxy (20 of its 22 rows are foreign workers) but 
  **was not removed** from the "without sensitive features" models
* Attack 2 was run on Random Forest only. Attack 3 used random label 
  flipping, a weaker attacker than a targeted one

---

## What I Would Do Differently
* Use cross-validated estimates for performance too, not just fairness
* Remove the job proxy from the "fair" feature set and re-run
* Run boundary probing on XGBoost and try targeted poisoning
* Test fairness mitigation (reweighing, threshold optimization) instead of 
  only removing features
* Add a verification step to the attack simulations

---

## Future Work
* Neural networks on the same data: harder interpretability, larger 
  attack surface, gradient-based attacks, and the OWASP categories not 
  yet covered (ML04 Membership Inference, ML05 Model Theft)
* A larger dataset (e.g. Home Credit) for more reliable group-level 
  fairness numbers
* Agentic AI security experiments (e.g. red-teaming a fintech assistant)

---

## How to Run
* Open `CreditRisk_RF_XGBoost.ipynb` in Colab or Jupyter
* The dataset is downloaded automatically with `kagglehub` 
  (`jumpingdino/german-credit-dataset`)
* Libraries: pandas, numpy, scikit-learn, xgboost, shap, fairlearn, 
  matplotlib, seaborn, kagglehub
* `random_state=42` is used throughout

---

## Related
* Blog 3 (Random Forest & XGBoost): [add Medium link](https://medium.com/ai-ethics-and-security-experiments/fair-explainable-and-still-breakable-auditing-random-forest-xgboost-bdfe4107a515)
* Blog 4 (SHAP, fairness metrics & attacks): [add Medium link](https://medium.com/ai-ethics-and-security-experiments/fair-explainable-and-still-breakable-auditing-random-forest-xgboost-bdfe4107a515?postPublishedType=initial)
* [Experiment 1: Decision Tree Loan Approval Audit](https://github.com/AdiV121003/AI_ETHICS-SECURITY_EXPERIMENTS/tree/main/ML_MODELS/DecisionTree_LoanApproval_Audit)
* [Experiment 2: Logistic Regression Credit Risk Audit](https://github.com/AdiV121003/AI_ETHICS-SECURITY_EXPERIMENTS/tree/main/ML_MODELS/Credit_Risk_LogisticRegression)
