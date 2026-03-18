# OULAD Audit: Course Success Prediction and Early Identification of At-Risk Students Using Explainable Artificial Intelligence

## Metadata
- **Authors:** Berat Ujkani, Daniela Minkovska, Nikolay Hinov
- **Year:** 2024
- **Venue:** Electronics (MDPI), Volume 13, Issue 21, Article 4157
- **Task:** Classification
- **Prediction Target:** Pass/Fail (binary at-risk prediction) and Four-class grade classification (Pass, Fail, Withdrawn, Distinction)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** [UNCLEAR] - No specific week or percentage through course is explicitly stated
- **Is cutoff clearly defined?** No
- **Quote:** "Initial filtering of assessments and VLE interactions based on predetermined deadlines was performed." (p. 9) - However, the specific deadlines/cutoffs are not defined in the paper.

### Train/Test Split
- **Split method:** [UNCLEAR] - Not explicitly stated whether random, temporal, or by student
- **Split ratio:** Train/Validation/Test (ratio not specified)
- **Is student-level grouping used?** [UNCLEAR] - Not explicitly addressed
- **Cross-validation:** No (based on methodology description)
- **Quote:** "...data splitting in train, validation, and test sets for model training, optimization, and testing." (p. 8)

### Courses Used
- **Which modules?** All 7 modules (AAA, BBB, CCC, DDD, EEE, FFF, GGG)
- **Which presentations?** All presentations (2013B, 2013J, 2014B, 2014J)
- **How handled:** Pooled - features include encoded module codes ('code_module_AAA' to 'code_module_GGG') and presentation years ('code_presentation_2013B' to 'code_presentation_2014J')
- **Quote:** "The foundation of this research is a dataset sourced from the Open University Learning Analytics Dataset [21], encompassing data on 32,593 students over a 9-month course period from 2014 to 2015." (p. 4)

---

## Feature Engineering

### VLE Features
- [x] **Temporal filtering applied?** Claimed but cutoff not specified: "Initial filtering of assessments and VLE interactions based on predetermined deadlines was performed." (p. 9)
- [x] **Aggregation method:** Sum of clicks aggregated at module presentation level
- [x] **Feature list provided?** Yes - 'total_clicks' is the main VLE feature
- **Quote:** "VLE interaction data were aggregated at the module presentation level. A quantifiable measure of student engagement was obtained by calculating the number of clicks." (p. 9)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Filtering mentioned but specific temporal logic not detailed
- [x] **Score vs submission used?** Both - 'score', 'date_submitted', 'weight' included
- [ ] **TMA/CMA distinction made?** Yes, as features ('assessment_type_TMA', 'assessment_type_CMA')
- **Quote:** "Initial filtering of assessments and VLE interactions based on predetermined deadlines was performed." (p. 9)

### Demographic Features
- [x] **Which fields used?** gender, region, highest_education, imd_band, age_band, disability
- [x] **final_result excluded from features?** Yes - used as target variable only
- **Quote:** "Encoded categorical features: ... demographic information (gender, region, highest education, IMD band, age band, disability)" (p. 9)

### Registration Features
- [x] **unregistration_date used?** YES (POTENTIAL LEAKAGE)
- [x] **date_registration used?** Yes
- **Quote:** "Identifiers and numerical features: 'id_student', 'num_of_prev_attempts', 'studied_credits', 'date_registration', 'date_unregistration', 'id_assessment', 'date_submitted', 'is_banked', 'score', 'date', 'weight', 'total_clicks', 'module_presentation_length'." (p. 9)

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| **date_unregistration used as feature** | **High** | "date_unregistration" listed as numerical feature (p. 9). Unregistration date is only known AFTER a student withdraws - using this as a feature for predicting withdrawal/failure is direct leakage. |
| **Unclear temporal cutoff for VLE/assessment data** | **High** | "Initial filtering of assessments and VLE interactions based on predetermined deadlines" (p. 9) - deadlines never specified. May include future data. |
| **id_assessment as feature** | **Medium** | Using assessment ID as a predictive feature (p. 19) suggests model may learn which assessments exist, potentially revealing course progress. |
| **score feature without temporal filtering clarity** | **Medium** | Assessment scores included but unclear if only past assessments before prediction point are used. |
| **No student-level train/test grouping mentioned** | **Medium** | Same student could appear in both train and test if they took multiple modules, causing data leakage through student-specific patterns. |

### Unclear/Missing Information
- [x] Exact prediction timepoint (when in the course is prediction made?)
- [x] How "predetermined deadlines" for filtering were defined
- [x] Whether train/test split respects student boundaries
- [x] Whether temporal ordering of data is preserved in splits
- [x] Sample sizes for train/validation/test sets

### Overall Leakage Risk Rating
**[x] High** - Likely leakage, results may be inflated

**Rationale:** The use of `date_unregistration` as a feature is a critical leakage issue - this information is only available after the outcome (withdrawal) has occurred. Additionally, the lack of clearly defined temporal cutoffs for VLE and assessment data, combined with the absence of student-level grouping in train/test splits, creates significant risk that future information is being used to predict past outcomes.

---

## Reproducibility

- [ ] Code available? Not mentioned
- [ ] Preprocessing steps detailed enough to replicate? No - "predetermined deadlines" for filtering not specified
- [x] Exact features listed? Yes (p. 9)
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics

**Grade Classification (4-class: Fail, Withdrawn, Pass, Distinction):**

| Model | Accuracy | AUC | F1 (Fail) | F1 (Withdrawn) | F1 (Pass) | F1 (Distinction) |
|-------|----------|-----|-----------|----------------|-----------|------------------|
| First Custom NN | 94% | - | 0.92 | 0.88 | 0.95 | 0.99 |
| Random Forest | 84% | - | 0.78 | 0.75 | 0.91 | 0.99 |
| Gradient Boosting | 65% | - | 0.51 | 0.56 | 0.67 | 0.99 |
| k-NN | 79% | - | 0.74 | 0.72 | 0.82 | 0.90 |
| MLP | 85% | - | 0.66 | 0.65 | 0.76 | 0.99 |

**At-Risk Prediction (Binary: Pass vs Fail):**

| Model | Accuracy | AUC | F1 (Pass) | F1 (Fail) | Precision (Fail) | Recall (Fail) |
|-------|----------|-----|-----------|-----------|------------------|---------------|
| Second Custom NN | 93% | - | 0.85 | 0.96 | 0.95 | 0.97 |
| Random Forest | 86% | - | 0.61 | 0.91 | 0.86 | 0.97 |
| CNN | 86% | - | 0.65 | 0.91 | 0.87 | 0.95 |
| XGBoost | 86% | - | 0.64 | 0.91 | 0.87 | 0.96 |
| MLP | 85% | - | 0.65 | 0.91 | 0.88 | 0.94 |
| k-NN | 82% | - | 0.54 | 0.89 | 0.84 | 0.94 |
| Gradient Boosting | 81% | - | 0.47 | 0.89 | 0.83 | 0.96 |
| LSTM | 81% | - | 0.52 | 0.88 | 0.84 | 0.92 |

### Experimental Conditions
- **Prediction task:** Binary pass/fail (at-risk) AND 4-class grade classification
- **Evaluation point:** [UNCLEAR] - not specified when in course
- **Class balance:** Not explicitly reported; visual from Figure 4 shows class imbalance
- **Metrics on which split?** Test set

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Pass vs Fail (for at-risk prediction)
- **Withdrawn students:** Merged with Fail for at-risk prediction
- **Distinction students:** Merged with Pass for at-risk prediction (implied)
- **Sample size after exclusions:** [UNCLEAR] - "early withdrawn students were filtered out" (p. 9) but final N not stated
- **Quote:** "For the prediction of 'at-risk', the data were categorized into two categories: pass and fail. The pass category is considered safe while the fail category represents at-risk. Both fail and withdrawn categories are combined as the fail category for at-risk prediction." (p. 15)

### Results Plausibility Flags
- [x] **Accuracy > 95%** on early prediction? 94% grade classification accuracy is suspiciously high given unclear temporal cutoffs
- [x] **Large gap vs baselines** without clear methodological advantage? Custom NN at 94% vs next best at 85%
- [x] **Perfect or near-perfect metrics** on any class? F1 = 0.99 for Distinction class across multiple models

---

## Key Quotes (Verbatim)

> "Identifiers and numerical features: 'id_student', 'num_of_prev_attempts', 'studied_credits', 'date_registration', 'date_unregistration', 'id_assessment', 'date_submitted', 'is_banked', 'score', 'date', 'weight', 'total_clicks', 'module_presentation_length'." (p. 9)

> "Initial filtering of assessments and VLE interactions based on predetermined deadlines was performed." (p. 9)

> "To maintain the dataset's relevance, early withdrawn students were filtered out." (p. 9)

> "Both fail and withdrawn categories are combined as the fail category for at-risk prediction." (p. 15)

> "The customized models achieve up to 94% accuracy for the designed tasks, outperforming traditional approaches." (p. 1, Abstract)

> "Conversely, 'date unregistration' was a significant negative predictor, where an unregistration event could suggest a decreased likelihood of course completion, thereby predicting failure." (p. 18)

---

## Notes

1. **Critical Leakage Issue:** The paper explicitly states that `date_unregistration` is used as a feature and is identified by SHAP as "a significant negative predictor" (p. 18). This is severe data leakage because the unregistration date is only known after a student has already withdrawn - it cannot be used to predict withdrawal/failure in a realistic early warning system.

2. **Vague Temporal Filtering:** While the paper mentions "predetermined deadlines" for filtering VLE and assessment data, these deadlines are never specified. This makes it impossible to assess whether the prediction is truly "early" or whether it uses data from the entire course.

3. **No Cross-Validation:** The paper uses a single train/validation/test split without cross-validation, which may lead to optimistic results depending on the split.

4. **Feature Importance Concerns:** SHAP analysis shows `total_clicks` and `date_unregistration` as top features (p. 18). The latter being so predictive strongly suggests the model is learning from leaked future information.

5. **Sample Size Ambiguity:** While the paper mentions 32,593 students, it's unclear how many remain after filtering "early withdrawn students" and how the data expands when considering multiple assessments per student.

6. **Comparison Difficulty:** Without knowing the exact prediction timepoint and data cutoffs, it is impossible to fairly compare these results to other OULAD studies.

7. **Hyper-parameter Tuning:** Tables 1-2 (p. 12) show extensive tuning of custom NN models, but it's unclear if this was done on validation set only or if test set was involved, potentially leading to overfitting to the specific dataset.
