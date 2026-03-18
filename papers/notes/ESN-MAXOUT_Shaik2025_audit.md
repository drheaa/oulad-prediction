# OULAD Audit: ESN-MAXOUT: An Efficient Framework for Predicting Student's Academic Performance in Online Learning

## Metadata
- **Authors:** Sabiya Shaik, Suvarna suni Dasari, SreeVani Singala, Kalyani Mangalampalli, Balusupati Varalakshmi
- **Year:** 2025 (Accepted: 7 December 2025, Published online: 29 December 2025)
- **Venue:** SN Computer Science (2026) 7:55
- **Task:** Multi-class Classification
- **Prediction Target:** Pass/Fail/Distinction/Dropout (4 classes)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** Day-wise evaluation throughout the course (up to ~250-300 days based on figures)
- **Is cutoff clearly defined?** No - paper claims "day-wise" prediction but does not specify how features are filtered relative to prediction day
- **Quote:** "Analysis of student performance in online courses is done daily using the recommended method." (p. 11)

### Train/Test Split
- **Split method:** Random
- **Split ratio:** 80% training / 20% testing
- **Is student-level grouping used?** No/Unclear - no mention of ensuring same student doesn't appear in both sets
- **Cross-validation:** No - single train/test split only
- **Quote:** "To assess performance, the dataset is divided into two parts at random. A total of 80% of the dataset was designated for training purposes, while the balance of 20% was reserved for testing." (p. 10)

### Courses Used
- **Which modules?** [UNCLEAR] - paper mentions "seven online courses" but does not specify which modules
- **Which presentations?** [UNCLEAR] - mentions "four semesters" but no specific presentation codes
- **How handled:** [UNCLEAR] - appears to be pooled but not explicitly stated

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** [UNCLEAR] - No explicit mention of filtering VLE interactions by prediction day
- [ ] **Aggregation method:** [UNCLEAR] - mentions "sum_click" and "count_click" as features but no detailed aggregation description
- [ ] **Feature list provided?** Partial - SHAP plot (Fig. 4a) shows features including: final_score, date_unregistration, count_click, code_module_student_presentation, sum_click, code_presentation, code_module, id_student, date_registration, cohort, disability, studied_credits, num_of_prev_attempts, region, imd_band, age_band, code_module_presentation, highest_education, module_presentation_length, gender
- **Quote:** "According to Fig. 4(a), the 'date unregistration' is a major negative indicator, which means that an unregistration activity would suggest a lower probability of completing the course, which would suggest failure. Count_click and Sum_Clicks are also highly influential parameters" (p. 6)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Assessment features mentioned in dataset description but no temporal filtering specified
- [ ] **Score vs submission used?** [UNCLEAR] - "final_score" appears in SHAP plot but unclear if this is assessment score or final grade
- [ ] **TMA/CMA distinction made?** No mention
- **Quote:** Dataset description mentions "is_banked, date_submitted, score, id_student, id_assessment" (p. 9, Table 1)

### Demographic Features
- [ ] **Which fields used?** Based on SHAP plot: gender, age_band, imd_band, region, highest_education, disability, studied_credits, num_of_prev_attempts
- [x] **final_result excluded from features?** [CRITICAL CONCERN] - "final_score" appears as TOP feature in SHAP plot (Fig. 4a) - this may be the target variable or a highly correlated proxy
- **Quote:** "Notably, the model's predictions were significantly impacted by demographic characteristics like age, education level, and place of residence" (p. 6)

### Registration Features
- [x] **unregistration_date used?** YES - MAJOR LEAKAGE - "date_unregistration" is second most important feature
- [x] **date_registration used?** Yes - appears in feature list
- **Quote:** "According to Fig. 4(a), the 'date unregistration' is a major negative indicator, which means that an unregistration activity would suggest a lower probability of completing the course, which would suggest failure." (p. 6)

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| **date_unregistration used as feature** | **HIGH** | "date unregistration is a major negative indicator" (p. 6) - This is a post-hoc variable that directly indicates dropout/withdrawal |
| **final_score as top feature** | **HIGH** | SHAP plot (Fig. 4a, p. 7) shows "final_score" as most important feature - likely target leakage |
| **No temporal filtering specified** | **HIGH** | No mention of filtering VLE/assessment data to only include data before prediction point |
| **Random split without student grouping** | **MEDIUM** | "dataset is divided into two parts at random" (p. 10) - same student may appear in train and test |
| **No clear prediction cutoff** | **HIGH** | Claims "day-wise" prediction but no specification of how features are restricted per day |

### Unclear/Missing Information
- [ ] How VLE interactions are aggregated temporally for each prediction day
- [ ] Whether assessment scores used are only from completed assessments before prediction point
- [ ] Whether the same student can appear in both training and test sets
- [ ] Which specific course modules and presentations are included
- [ ] The exact feature engineering pipeline and temporal constraints

### Overall Leakage Risk Rating
**[X] High** - Likely leakage, results may be inflated

**Justification:** The use of `date_unregistration` as a feature is a critical data leakage issue - this variable is only known AFTER a student withdraws, making it impossible to use for early prediction. Additionally, `final_score` appearing as the top predictive feature strongly suggests target leakage. The paper provides no evidence of proper temporal filtering for "day-wise" prediction.

---

## Reproducibility

- [x] Code available? Yes - Data available at figshare (https://figshare.com/s/2417d04b21c4203865ef)
- [ ] Preprocessing steps detailed enough to replicate? No - missing critical temporal filtering details
- [ ] Exact features listed? Partial - SHAP plot shows features but no complete list with definitions
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| Proposed (ESN-MAXOUT) | 99.12% | 0.99 | 99.02% | 99.05% | 98.99% | - |
| LSTM-Random forest | 96.78% | - | 92.89% | 90.86% | 95% | - |
| Enhanced CNN | 95.67% | - | 93.78% | 94.24% | 96.45% | - |
| LSTM | 94.90% | - | 96.00% | - | - | - |
| LightGBM | 92.23% | - | - | 94.40% | 93.21% | - |
| SMFSOP | 92.00% | - | 95.00% | 93.70% | - | - |
| Dual graph neural network | 90.18% | - | 91.11% | - | - | - |
| Random forest | 90.00% | - | 90.00% | 90.00% | 90.00% | - |
| Hybrid 2D-CNN | 88.00% | - | - | - | - | - |
| XGBoost | 86.00% | - | 77.50% | 83.5% | 74.5% | - |
| Temporal graph networks | 83.22% | - | 73.11% | - | 90.21% | - |
| LSTM-ANN | 74.00% | - | 67.00% | 69.00% | 66.00% | - |

### Experimental Conditions
- **Prediction task:** Multi-class (Pass/Fail/Distinction/Dropout)
- **Evaluation point:** Day-wise throughout course (final results reported)
- **Class balance:** Original: Pass (12,361), Withdrawn (10,156), Fail (7,052), Distinction (3,024) - ACGAN used for augmentation
- **Metrics on which split?** Test set (20% hold-out)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** N/A - 4-class problem
- **Withdrawn students:** Separate class (Dropout)
- **Distinction students:** Separate class
- **Sample size after exclusions:** 32,593 students total
- **Quote:** "This dataset's learner performance is divided into four groups: Distinction (3,024), Pass (12,361), Fail (7,052), and Withdrawn (10,156)." (p. 8)

### Results Plausibility Flags
- [x] **Accuracy > 95%** on early prediction? Yes - 99.12% overall, claims >70% accuracy in first 20 days
- [x] **Large gap vs baselines** without clear methodological advantage? Yes - 2.34% improvement over next best (LSTM-RF at 96.78%)
- [ ] **Perfect or near-perfect metrics** on any class? Near-perfect across all classes (all >98.9%)

**Plausibility Assessment:** Results are implausibly high. The 99%+ accuracy across all 4 classes, combined with the identified data leakage (date_unregistration, final_score), strongly suggests the model is using information that would not be available at prediction time.

---

## Key Quotes (Verbatim)

> "According to Fig. 4(a), the 'date unregistration' is a major negative indicator, which means that an unregistration activity would suggest a lower probability of completing the course, which would suggest failure." (p. 6)

> "To assess performance, the dataset is divided into two parts at random. A total of 80% of the dataset was designated for training purposes, while the balance of 20% was reserved for testing." (p. 10)

> "We can anticipate the fail and dropout categories with more than 70% accuracy in the first 20 days of class." (p. 12)

> "For the OULAD dataset, the presented method attained 99.02% f1-score, 98.99% recall, 99.05% precision, and 99.12% accuracy." (p. 13)

> "Analysis of student performance in online courses is done daily using the recommended method." (p. 11)

---

## Notes

1. **Critical Data Leakage:** The paper explicitly identifies `date_unregistration` as a key predictive feature. This is a fundamental methodological error - unregistration date is only known after a student withdraws and cannot be used for prediction.

2. **Suspicious Top Feature:** The SHAP analysis shows `final_score` as the most important feature. In OULAD, `final_result` is the target variable. If `final_score` refers to assessment scores that include final exam results, this would constitute direct target leakage.

3. **No Temporal Integrity:** Despite claiming "day-wise" prediction, the paper never specifies:
   - How VLE click data is filtered to only include clicks before each prediction day
   - How assessment scores are filtered to only include submitted assessments before prediction day
   - Whether the feature aggregation respects temporal boundaries

4. **ACGAN Augmentation Concern:** The paper uses ACGAN to generate synthetic samples for class balancing. While this can help with imbalance, generating synthetic data and then evaluating on a random test split may lead to data leakage between synthetic training samples and real test samples if not handled carefully.

5. **Comparison with Literature:** The claimed 99.12% accuracy significantly exceeds published benchmarks on OULAD (typically 70-85% for early prediction). This gap is a strong indicator of methodological issues.

6. **Missing Critical Details:**
   - No specification of which OULAD modules/presentations are used
   - No description of how temporal features are constructed
   - No cross-validation to assess variance
   - No analysis by prediction time point (only aggregate results)

7. **Confusion Matrix Analysis:** The confusion matrix (Fig. 10, p. 14) shows very few misclassifications, with most errors between Pass/Dropout and Distinction/Fail boundaries. This level of separation is highly unusual for educational prediction tasks.
