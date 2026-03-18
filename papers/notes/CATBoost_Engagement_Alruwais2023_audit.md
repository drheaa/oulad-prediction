# OULAD Audit: Student-Engagement Detection in Classroom Using Machine Learning Algorithm

## Metadata
- **Authors:** Nuha Alruwais, Mohammed Zakariah
- **Year:** 2023
- **Venue:** Electronics (MDPI), Volume 12, Issue 3, Article 731
- **Task:** Classification
- **Prediction Target:** Student engagement level (High engagement vs. Low engagement)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** [UNCLEAR] - No specific temporal cutoff or prediction point is defined
- **Is cutoff clearly defined?** No
- **Quote:** The paper does not specify when during the course the prediction is made. It uses aggregated VLE interaction data without specifying a temporal boundary.

### Train/Test Split
- **Split method:** [UNCLEAR] - Not explicitly stated
- **Split ratio:** [UNCLEAR] - Not explicitly stated
- **Is student-level grouping used?** [UNCLEAR]
- **Cross-validation:** Yes, mentioned but details unclear
- **Quote:** "On our data, we ran a number of machine learning (ML) classification algorithms, and we assessed each one using cross-validation methods and many helpful indicators." (p. 1, Abstract)

### Courses Used
- **Which modules?** All 7 modules from OULAD
- **Which presentations?** [UNCLEAR] - Not specified
- **How handled:** Pooled (all data combined)
- **Quote:** "The dataset details seven selected modules (courses) and how students interacted with the virtual learning environment (VLE)." (p. 9)

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** [UNCLEAR] - No mention of temporal filtering
- [x] **Aggregation method:** Sum (sum_click - total interactions)
- [x] **Feature list provided?** Yes, partial list in Table 2
- **Quote:** "Sum_click - The quantity of interactions the student has with the material." (p. 11, Table 2)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Not specified
- [ ] **Score vs submission used?** [UNCLEAR] - Assessment scores mentioned but usage not detailed
- [ ] **TMA/CMA distinction made?** No
- **Quote:** "The assessment result, the end result, and the students' selection of VLE activities are the features in this case." (p. 17)

### Demographic Features
- [x] **Which fields used?** Gender, Region, Highest_education, Imd_band, Age_band, Disability, Num_of_prev_attempts, Studied_credits
- [ ] **final_result excluded from features?** [UNCLEAR] - Not explicitly stated, but final_result appears to be used to derive engagement label
- **Quote:** Table 2 (p. 11) lists all features used. The target variable is an "engineered variable that shows the engagement of the student" (p. 11)

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - Not mentioned
- [x] **date_registration used?** Yes
- **Quote:** "Date_registration - The date on which the student registered for the module presentation." (p. 11, Table 2)

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| No temporal cutoff for VLE features | High | Paper does not mention filtering VLE interactions to any specific time point. "Sum_click" appears to be total clicks without temporal restriction. |
| Engagement label derived from final_result | High | "This variable's value was 1 if the student has high engagement, and 0 if the student has low engagement... Distinction, qualification, and active participation during the course are the foundations of student engagement." (p. 11) - Using outcome-based labels without clear temporal separation. |
| Module_presentation_length as feature | Medium | This is a static course property, but inclusion suggests potential confusion about feature engineering |
| No clear train/test split methodology | Medium | Split method not specified - potential for data leakage through improper splitting |

### Unclear/Missing Information
- [x] No specification of temporal cutoff for feature extraction
- [x] No details on how engagement label was computed (exact criteria unclear)
- [x] No mention of whether VLE interactions were filtered by date
- [x] Train/test split methodology not described
- [x] No mention of student-level grouping to prevent same student in train and test
- [x] Whether assessment scores used are from completed or future assessments

### Overall Leakage Risk Rating
**[x] High** - Likely leakage, results may be inflated

**Justification:** The paper lacks any mention of temporal filtering for VLE features. The engagement label appears to be derived from final course outcomes (distinction, pass, fail, withdrawn) which would constitute target leakage if VLE interactions from the entire course are used as features. The extremely high performance (92%+ accuracy) on what should be a challenging early prediction task suggests potential information leakage.

---

## Reproducibility

- [ ] Code available? No mention of code availability
- [ ] Preprocessing steps detailed enough to replicate? Partial - some steps described but key details missing
- [x] Exact features listed? Yes, in Table 2 (p. 11)
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| CATBoost | 92.23% | 0.9626 | - | 94.64% | 93.3% | Log Loss: 0.2154 |
| LightGBM | 92.23% | 0.9624 | - | 94.40% | 93.21% | Log Loss: 0.21606 |
| XGBoost | 92.10% | 0.9623 | - | 94.58% | 93.2% | Log Loss: 0.2170 |
| Random Forest | 92.18% | 0.9606 | - | 93.9% | 92.78% | Log Loss: 0.2206 |
| MLP (Neural Network) | 91.75% | 0.9507 | - | 93.62% | 91.9% | Log Loss: 0.2424 |

**Quote:** "The results part of this paper indicates that the CATBoost model had an accuracy of approximately 92.23%, a precision of 94.40%, a recall of 100%, and an AUC score of 0.9624." (p. 1, Abstract) - Note: Table 3 (p. 17) shows different recall values than the abstract.

### Experimental Conditions
- **Prediction task:** Binary classification (High engagement vs. Low engagement)
- **Evaluation point:** [UNCLEAR] - No specific time point mentioned
- **Class balance:** Imbalanced - "approximately 72% of the students having low engagement, and 28% of the students being highly active" (p. 11)
- **Metrics on which split?** [UNCLEAR] - Test set performance assumed but not explicitly stated

### Class Definition (Critical for Comparison)
- **If binary, what classes?** High engagement (1) vs. Low engagement (0)
- **Withdrawn students:** [UNCLEAR] - Mentioned as one of four outcome categories but handling not specified
- **Distinction students:** [UNCLEAR] - Mentioned as contributing to "high engagement" but exact mapping not specified
- **Sample size after exclusions:** 32,593 observations
- **Quote:** "The final dataset contained 13 features and 32,593 observations" (p. 11); "Distinction, qualification, and active participation during the course are the foundations of student engagement. The findings show that high-engagement students are more likely to complete evaluations with high marks (excellent) or to pass final exams while participating actively in VLE courses (active)." (p. 11)

### Results Plausibility Flags
- [x] **Accuracy > 95%** on early prediction? No, but 92%+ without clear temporal cutoff is suspicious
- [x] **Large gap vs baselines** without clear methodological advantage? Comparison to [19] shows 92% vs 88.52% improvement
- [ ] **Perfect or near-perfect metrics** on any class? No

---

## Key Quotes (Verbatim)

> "The Open University Learning Analytics Dataset (OULAD)[41], which has been anonymised, was used for this investigation." (p. 6)

> "The final dataset contained 13 features and 32,593 observations, with 8 features being categorical and 5 being numerical." (p. 11)

> "The target for prediction was an engineered variable that shows the engagement of the student that was used in [19]. This variable's value was 1 if the student has high engagement, and 0 if the student has low engagement." (p. 11)

> "The dataset is slightly imbalanced, with approximately 72% of the students having low engagement, and 28% of the students being highly active." (p. 11)

> "Sum_click - The quantity of interactions the student has with the material." (p. 11, Table 2)

> "On our data, we ran a number of machine learning (ML) classification algorithms, and we assessed each one using cross-validation methods and many helpful indicators." (p. 1)

---

## Notes

1. **Critical Issue - Task Definition:** This paper does NOT predict pass/fail or dropout. Instead, it predicts "student engagement" which is an engineered binary variable. The exact definition of this variable is unclear - it appears to be derived from final course outcomes (distinction, pass, fail, withdrawn) combined with VLE activity levels.

2. **Not a Typical OULAD Prediction Study:** Unlike most OULAD papers that predict student success or dropout at a specific time point, this paper appears to use retrospective data to classify students by "engagement level." This makes temporal leakage almost certain.

3. **Inconsistency in Reported Results:** The abstract claims "recall of 100%" for CATBoost, but Table 3 and Table 5 show recall values around 92-93%. This inconsistency raises concerns about result reporting accuracy.

4. **Reference [19] Comparison:** The paper compares to Hussain et al. (2018) which also studied student engagement on OULAD. The comparison is questionable because both studies may have similar leakage issues.

5. **Feature Engineering Details Missing:** While features are listed, critical details about how VLE interactions (sum_click) were aggregated and whether any temporal filtering was applied are absent.

6. **No Early Prediction:** Unlike typical learning analytics studies that predict outcomes at specific points during a course (e.g., week 4, 25% through course), this paper makes no mention of prediction timing, suggesting it may use all available data including post-hoc information.

7. **Engagement vs. Performance:** The paper conflates "engagement" with course outcomes. High engagement is defined partly by getting high marks or passing exams, which means the model may simply be learning to predict outcomes from outcomes.
