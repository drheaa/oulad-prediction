# OULAD Audit: ANN-LSTM: A deep learning model for early student performance prediction in MOOC

## Metadata
- **Authors:** Fatima Ahmed Al-azazi, Mossa Ghurab
- **Year:** 2023
- **Venue:** Heliyon (Elsevier)
- **Task:** Multi-class Classification
- **Prediction Target:** Four-class: Distinction (D), Pass (P), Fail (F), Withdrawn (W)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** Day-wise predictions from Day 1 to Day 270 (entire course duration)
- **Is cutoff clearly defined?** Yes - predictions made daily using cumulative data
- **Quote:** "For each time step (a day of the course duration), the ANN-LSTM model was trained and evaluated using demographic and clickstream data in this day and all previous days." (p. 7)

### Train/Test Split
- **Split method:** Holdout (random split)
- **Split ratio:** 70% training, 30% testing, 20% of training for validation
- **Is student-level grouping used?** [UNCLEAR] - Not explicitly stated whether students are grouped to prevent same student appearing in train/test
- **Cross-validation:** No (holdout validation only)
- **Quote:** "Holdout validation was applied. Prepared data was split into approximately 30% for testing, and 70% for training, while 20% of training data was used as validation data." (p. 7)

### Courses Used
- **Which modules?** All 7 courses (course-agnostic model)
- **Which presentations?** All presentations (2013, 2014)
- **How handled:** Pooled - all courses combined into single dataset
- **Quote:** "Seven online courses are offered in four different semesters for students from different education levels and ages." (p. 4)

---

## Feature Engineering

### VLE Features
- [x] **Temporal filtering applied?** Yes - only interactions up to current day used
- [x] **Aggregation method:** Sum of clicks per activity per day, with each activity as separate column
- [x] **Feature list provided?** Partial - 20 VLE activity types mentioned but not enumerated
- **Quote:** "a query was built to extract the sum of students' clicks with all the activities in one row for each day with columns representing each activity" (p. 6)
- **Quote:** "before the course started clickstreams were ignored" (p. 7)

### Assessment Features
- [ ] **Only past assessments used?** N/A - Assessment data NOT used
- [ ] **Score vs submission used?** N/A
- [ ] **TMA/CMA distinction made?** N/A
- **Quote:** "The features which will be used to predict the class of student performance will be demographic and clickstream features." (p. 5)

### Demographic Features
- [x] **Which fields used?** [UNCLEAR] - specific fields not enumerated, but categorical features one-hot encoded
- [x] **final_result excluded from features?** Yes - used as target variable only
- **Quote:** "One-hot encoder using the 'get_dummies' method was applied to categorical demographic features to transform them into a binary vector while the 'LabelEncoder' method was applied to the final result column for the same purpose. The number of features after the encoder was 71." (p. 7)

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - Not explicitly mentioned
- [ ] **date_registration used?** [UNCLEAR] - Not explicitly mentioned
- **Quote:** [No direct quote available]

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| No student-level split grouping mentioned | Medium | "Holdout validation was applied. Prepared data was split into approximately 30% for testing, and 70% for training" (p. 7) - no mention of student grouping |
| Registration features unclear | Low | No explicit mention of whether unregistration_date (future information) was excluded |
| No temporal course split | Medium | All course presentations pooled and randomly split rather than using temporal splits (e.g., 2013 for train, 2014 for test) |

### Unclear/Missing Information
- [x] Whether same student can appear in both train and test sets
- [x] Exact list of demographic features used
- [x] Whether registration-related features are included
- [x] How withdrawn students' data is handled temporally (i.e., are their records truncated at withdrawal date?)

### Overall Leakage Risk Rating
**[x] Medium** - Some ambiguity, minor concerns
- Temporal cutoffs for VLE features appear properly implemented
- However, lack of student-level grouping in train/test split could lead to some information leakage
- No assessment data used, which removes one common source of leakage

---

## Reproducibility

- [x] Code available? Yes - https://github.com/FatimaAlazazi/ANN-LSTM-model
- [ ] Preprocessing steps detailed enough to replicate? Partial - general approach described but some details missing
- [ ] Exact features listed? No - total of 71 features after encoding but not enumerated
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 (Macro) | Precision (Macro) | Recall (Macro) | Other |
|-------|----------|-----|------------|-------------------|----------------|-------|
| ANN-LSTM (Day 270) | 72% | - | 66% | 82% | 56% | Weighted F1: 68% |
| RNN (Day 90) | 53% | - | 20-30% | - | - | - |
| GRU (Day 90) | 57% | - | 23-40% | - | - | - |
| DFFNN [Ref 4] | 63% | - | 45% | 64% | 48% | - |
| RF 'gini' [Ref 3] | 66% | - | 60% | 64% | 57% | - |
| RF 'entropy' [Ref 3] | 66% | - | 59% | 64% | 57% | - |
| AML [Ref 1] (Week 25) | 67.4% | - | 48.43% | 58% | 51.15% | - |

### Per-Class Results (ANN-LSTM at Day 270)
| Class | Precision | Recall | F1-score |
|-------|-----------|--------|----------|
| Distinction | 0.82 | 0.47 | 0.59 |
| Fail | 0.79 | 0.55 | 0.65 |
| Pass | 0.84 | 0.60 | 0.70 |
| Withdrawn | 0.82 | 0.62 | 0.70 |

### Experimental Conditions
- **Prediction task:** 4-class classification (Distinction, Pass, Fail, Withdrawn)
- **Evaluation point:** Day-wise from Day 1 to Day 270; reported metrics at Day 270
- **Class balance:** Not explicitly reported; OULAD known to be imbalanced
- **Metrics on which split?** Test set (30% holdout)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** N/A - 4-class classification
- **Withdrawn students:** Included as separate class
- **Distinction students:** Included as separate class
- **Sample size after exclusions:** 32,593 students across all courses
- **Quote:** "Open University Learning Analytics Dataset (OULAD) is one of the public Learning Analytics datasets containing data for 32,593 students studied in open online courses" (p. 4)

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? No - 43% on Day 1, 72% at end
- [ ] **Large gap vs baselines** without clear methodological advantage? Moderate gap (6-14% improvement) - justified by temporal modeling
- [ ] **Perfect or near-perfect metrics** on any class? No

---

## Key Quotes (Verbatim)

> "The accuracy obtained on the first day of the course was 43% in the testing data." (p. 8)

> "Per day 270 which represents the last day in the longest module (course), the accuracy reached 72%." (p. 8)

> "The accuracy obtained by ANN-LSTM was about 70% at the end of the third month of the course and outperforms RNN and GRU models which obtained 53% and 57%, respectively." (p. 1, Abstract)

> "The data set did not keep records for days with no interaction. So new records were added to represent which day each student did not interact." (p. 7)

> "student interaction with the virtual learning environments (VLE) before the course stating does not importantly affect their performance, before the course started clickstreams were ignored." (p. 7)

> "ANN-LSTM model obtained the best accuracy results with enhancement rates of about 6% when compared with the AML model, 9% when compared with the RF model, and 14% when compared with the DFFNN model at the end of the course duration." (p. 14)

---

## Notes

1. **Strength:** Day-wise granularity allows for early intervention - model can be evaluated at any point during course
2. **Strength:** Includes all four final_result classes, avoiding the common practice of excluding withdrawn/distinction students
3. **Strength:** Course-agnostic approach - trained on all courses together, avoiding overfitting to specific courses
4. **Weakness:** No assessment data used - could potentially improve predictions
5. **Weakness:** Random holdout split rather than temporal or student-grouped split
6. **Weakness:** Class imbalance not explicitly addressed (no SMOTE or class weighting reported)
7. **Note:** Performance improves significantly after Day 15 (56% accuracy), suggesting first two weeks have limited predictive power
8. **Note:** LSTM architecture justified as better at capturing temporal dependencies in sequential clickstream data
9. **Reproducibility:** Code and prepared dataset publicly available, enhancing reproducibility
10. **Comparison concern:** Baseline comparisons (DFFNN, RF, AML) use results from other papers, which may have different experimental setups
