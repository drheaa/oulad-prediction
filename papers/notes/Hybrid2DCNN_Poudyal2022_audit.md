# OULAD Audit: Prediction of Student Academic Performance Using a Hybrid 2D CNN Model

## Metadata
- **Authors:** Sujan Poudyal, Mahnas J. Mohammadi-Aragh, John E. Ball
- **Year:** 2022
- **Venue:** Electronics (MDPI), 11, 1005
- **Task:** Classification
- **Prediction Target:** Pass/Fail (Binary classification)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** [UNCLEAR] - No specific temporal cutoff mentioned
- **Is cutoff clearly defined?** No
- **Quote:** No quote available - the paper does not specify when during the course the prediction is made. The model appears to use all available data without temporal constraints.

### Train/Test Split
- **Split method:** Random split
- **Split ratio:** 70% training, 30% test
- **Is student-level grouping used?** [UNCLEAR] - Not specified
- **Cross-validation:** No (single train/test split)
- **Quote:** "We split our dataset, with 70% as a training test and the remaining 30% as a test set. We also used the test data as the validation data." (p. 11)

### Courses Used
- **Which modules?** All modules pooled together
- **Which presentations?** Years 2013 and 2014
- **How handled:** Pooled - all courses combined into single dataset
- **Quote:** "It consists of the information of 32,593 students studying 22 Open University courses during the years 2013 and 2014." (p. 5)

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** [UNCLEAR] - Not specified whether interactions are filtered by any cutoff date
- [ ] **Aggregation method:** [UNCLEAR] - Not specified how VLE interactions are aggregated
- [ ] **Feature list provided?** No - only mentions "daily interaction with the university's VLE" but no specific features listed
- **Quote:** "We used the Python platform to process all the files and obtain a single .csv file containing student demographic information, daily interaction with the university's VLE, student assessment results, and final results of the students." (p. 7)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Not specified whether assessment filtering by date is applied
- [ ] **Score vs submission used?** [UNCLEAR] - Mentions "student assessment results" but no details
- [ ] **TMA/CMA distinction made?** [UNCLEAR] - Not mentioned
- **Quote:** "The results of the assessment are stored in the studentAssessment file" (p. 6)

### Demographic Features
- [ ] **Which fields used?** [UNCLEAR] - Mentions "student demographic information" but no specific fields listed
- [ ] **final_result excluded from features?** [UNCLEAR] - Not explicitly stated, but final_result is used as the label
- **Quote:** "Student demographic information is available in the studentInfo file." (p. 6)

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - Not specified (POTENTIAL LEAKAGE if used)
- [ ] **date_registration used?** [UNCLEAR] - Not specified
- **Quote:** "StudentRegistration includes information related to the date students registered and unregistered for the courses." (p. 6) - Whether these fields were used as features is not stated.

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| No temporal cutoff specified | High | Paper does not mention any prediction point or temporal filtering of VLE/assessment data |
| Potential use of unregistration_date | High | Registration file mentioned as processed, unregistration dates could reveal dropout (p. 6) |
| No student-level train/test split | Medium | Random 70/30 split without mention of grouping by student ID - same student could appear in multiple presentations |
| Feature list not provided | Medium | Cannot verify whether future-looking features are excluded - only "37 features" mentioned (p. 2, 7) |

### Unclear/Missing Information
- [x] Prediction timing/cutoff point not specified
- [x] Exact features used not listed (only total count of 37)
- [x] Whether temporal filtering was applied to VLE interactions
- [x] Whether assessment scores are filtered by due date
- [x] Whether unregistration_date is used as a feature
- [x] Student-level grouping in train/test split

### Overall Leakage Risk Rating
**[x] High** - Likely leakage, results may be inflated

**Rationale:** The paper provides no evidence of temporal cutoffs for prediction. Without specifying when the prediction is made and filtering features accordingly, the model likely has access to future information (e.g., VLE interactions throughout the entire course, final assessment scores, unregistration dates). The lack of detailed feature documentation makes it impossible to verify data integrity.

---

## Reproducibility

- [ ] Code available? Not mentioned
- [ ] Preprocessing steps detailed enough to replicate? No - general description only
- [ ] Exact features listed? No - only "37 features" mentioned after one-hot encoding
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| Hybrid 2D CNN (Proposed) | 88% | - | - | - | - | Test Loss: 0.28 |
| Logistic Regression | 86.05% | - | - | - | - | - |
| Decision Tree | 83.80% | - | - | - | - | - |
| KNN | 79.13% | - | - | - | - | - |
| Naive Bayes | 78.73% | - | - | - | - | - |
| ANN | 73.35% | - | - | - | - | - |

### Experimental Conditions
- **Prediction task:** Binary pass/fail classification
- **Evaluation point:** [UNCLEAR] - Not specified
- **Class balance:** Reported - Pass: 15,385 (47.2%), Fail: 17,208 (52.8%)
- **Metrics on which split?** Test set (30% holdout)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Pass (Distinction + Pass) vs Fail (Fail + Withdrawn)
- **Withdrawn students:** Merged with Fail class
- **Distinction students:** Merged with Pass class
- **Sample size after exclusions:** N = 32,593 total
- **Quote:** "The final results of the students were categorized as Distinction (n = 3024), Pass (n = 12,361), Fail (n = 7052), and Withdraw (n = 10,156). To make the binary classification, we combined Distinction and Pass as Pass (n = 15,385) and Fail and Withdraw as Fail (n = 17,208)." (p. 7)

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? No - 88% reported
- [x] **Large gap vs baselines** without clear methodological advantage? Moderate gap (~2-5%) over baselines, but without temporal cutoffs the comparison may not be meaningful
- [ ] **Perfect or near-perfect metrics** on any class? Not reported per-class

---

## Key Quotes (Verbatim)

> "We split our dataset, with 70% as a training test and the remaining 30% as a test set. We also used the test data as the validation data." (p. 11)

> "The final results of the students were categorized as Distinction (n = 3024), Pass (n = 12,361), Fail (n = 7052), and Withdraw (n = 10,156). To make the binary classification, we combined Distinction and Pass as Pass (n = 15,385) and Fail and Withdraw as Fail (n = 17,208)." (p. 7)

> "After changing the categorical values to numerical values, we obtained a total of 37 numerical features." (p. 7)

> "It consists of the information of 32,593 students studying 22 Open University courses during the years 2013 and 2014." (p. 5)

> "We used the Python platform to process all the files and obtain a single .csv file containing student demographic information, daily interaction with the university's VLE, student assessment results, and final results of the students." (p. 7)

---

## Notes

1. **Major methodological concern:** The paper focuses primarily on the CNN architecture novelty (converting 1D tabular data to 2D images) but provides almost no detail about temporal aspects of the prediction task. This is a critical omission for educational data mining.

2. **Feature engineering opacity:** The paper mentions 37 features after one-hot encoding but never lists them. This makes it impossible to assess whether inappropriate features (like unregistration_date or future VLE activity) were included.

3. **Withdrawn students merged with Fail:** This is a common but potentially problematic choice. Withdrawn students may have very different characteristics (e.g., zero or minimal VLE activity after withdrawal) that could inflate model performance.

4. **No cross-validation:** Using a single 70/30 random split without cross-validation limits confidence in the reported results.

5. **Comparison with prior work:** Table 4 (p. 16) compares with other OULAD studies, but without knowing the prediction point and features used, these comparisons are not meaningful.

6. **The primary contribution is architectural:** The paper's main contribution is demonstrating that tabular data can be reshaped to 2D images for CNN processing, not advancing understanding of student success prediction. The machine learning methodology for educational prediction is weak.
