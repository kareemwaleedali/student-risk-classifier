# Predicting Student Academic Risk from Behavioural Data

Built an interpretable classifier that flags students at risk of poor academic performance using **only behavioural features** — no demographics, no prior grades — so it works as a genuine early-intervention tool rather than restating what schools already know.

---

## Headline results

- **Best model:** class-weight-balanced Random Forest — **69.75% accuracy**, 56.52% precision
- **Strongest predictor:** `absences`, by a clear margin
- **8 model configurations compared**; added complexity gave no gain over the balanced Random Forest
- **6 behavioural features** from 395 records / 33 source attributes

**The finding that matters:** absences dominated feature importance, pointing to absenteeism as the mechanism linking alcohol consumption to academic decline — and the single most actionable signal a school could intervene on.

---

## The design decision

The obvious way to raise accuracy here is to feed the model prior grades and demographics. That produces a better number and a useless tool: a model that says "students with bad grades will get bad grades" tells a school nothing it can act on.

So those columns were deliberately excluded. The feature set is restricted to six behavioural signals a school could plausibly observe and influence:

| Feature | |
|---|---|
| `studytime` | Weekly study time |
| `absences` | Number of school absences |
| `goout` | Frequency of going out with friends |
| `freetime` | Free time after school |
| `Dalc` | Weekday alcohol consumption |
| `Walc` | Weekend alcohol consumption |

69.75% on behavioural signals alone is a harder and more honest result than a higher number bought with leakage-adjacent features.

---

## Method

**Target.** Final grade `G3` binarised at the pass threshold (G3 < 10 = at risk).

**Class imbalance.** The at-risk class is the minority, so a model can score well by predicting "not at risk" for everyone. Handled two ways and compared: `class_weight='balanced'` and SMOTE oversampling. Class weighting won — SMOTE's synthetic minority samples added noise without improving recall.

**Models compared (8 configurations).**

| Model | Notes |
|---|---|
| Decision Tree | Baseline, default scikit-learn |
| Naive Bayes | Gaussian |
| Logistic Regression | With and without class weighting |
| Random Forest | With and without class weighting — **best** |
| Gradient Boosting | No improvement over RF |
| XGBoost | No improvement over RF |
| Hybrid RF + Logistic Regression | No improvement over RF |

**Evaluation.** Accuracy, precision, recall, F1 and confusion matrices — not accuracy alone, since accuracy is misleading under class imbalance.

---

## Why the extra models didn't help

Gradient Boosting, XGBoost and the hybrid all failed to beat a balanced Random Forest. With 395 records and 6 features, there isn't enough signal for higher-capacity models to exploit; they fit noise instead. Worth reporting rather than hiding — a negative result about model selection is still a result.

---

## Limitations

- **Small dataset.** 395 records limits how far any result generalises.
- **Approximate ceiling.** ~70% on behavioural features alone is consistent with comparable studies, but it is not a deployable accuracy for decisions about individual students. This flags cohorts worth attention, not verdicts.
- **Correlation, not causation.** The absences finding identifies a strong statistical relationship. It does not establish that reducing absences would raise grades.
- **Self-reported inputs.** Alcohol consumption and free-time measures come from student self-report.

---

## Repository contents

```
student_risk_classifier.ipynb    Full analysis: EDA, preprocessing,
                                 model comparison, feature importance
```

---

## Data

Student Alcohol Consumption dataset (`student-mat.csv`), UCI Machine Learning Repository — Portuguese secondary school mathematics students.

## Stack

Python 3 · scikit-learn · XGBoost · imbalanced-learn (SMOTE) · pandas · NumPy · matplotlib · seaborn · Google Colab

---

*Final-year capstone project, BSc (Hons) Information Systems (Data Analytics), Sunway University, 2026. Individual work.*
