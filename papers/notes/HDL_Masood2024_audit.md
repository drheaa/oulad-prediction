# OULAD Audit: A Hybrid Deep Learning Model to Predict High-Risk Students in Virtual Learning Environments

## Metadata
- **Authors:** Jafar Ali Ibrahim Syed Masood, N. S. Kalyan Chakravarthy, David Asirvatham, Mohsen Marjani, Dalia Abdulkareem Shafiq, Srinu Nidamanuri
- **Year:** 2024
- **Venue:** IEEE Access (Volume 12)
- **Task:** Classification
- **Prediction Target:** Four-class student performance (Withdrawn, Pass, Fail, Distinction)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** At six phases: start of the course, 20%, 40%, 60%, 80%, and 100% of the course studied
- **Is cutoff clearly defined?** Partially - percentages mentioned but specific temporal handling unclear
- **Quote:** "Performances of at-risk students were predicted using criteria related to student demographics, VLE engagement, and assessments at various percentages of the course length. Figure 1 depicts this workflow, which is divided into six phases: the start of the course, 20%, 40%, 60%, 80%, and 100% of the course studied." (p. 14)

### Train/Test Split
- **Split method:** [UNCLEAR] - Not explicitly specified
- **Split ratio:** [UNCLEAR] - Not provided
- **Is student-level grouping used?** [UNCLEAR] - Not mentioned
- **Cross-validation:** Yes, K=10
- **Quote:** "In practice, K=10 is a widely accepted choice, as it offers a good balance between computational efficiency and the reliability of the results." (p. 13)

### Courses Used
- **Which modules?** All 7 modules
- **Which presentations?** All 22 module presentations (2013-2014 data)
- **How handled:** [UNCLEAR] - Appears to be pooled, but not explicitly stated
- **Quote:** "A version of the OULAD with seven courses, twenty-two two module presentations with thirty-two thousand five hundred and ninety-three students' information gathered between 2013-14." (p. 6)

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** [UNCLEAR] - Not explicitly stated whether VLE interactions are filtered by prediction cutoff
- [ ] **Aggregation method:** Clickstream data mentioned but aggregation method not detailed
- [ ] **Feature list provided?** No specific VLE feature list provided
- **Quote:** "The student VLE table stores click stream data (number of clicks) that indicate students' daily activities and VLE interactions." (p. 6)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Not specified
- [ ] **Score vs submission used?** [UNCLEAR] - "Assessment Results: Continuous and final assessment scores measuring academic performance" mentioned but details lacking
- [ ] **TMA/CMA distinction made?** [UNCLEAR] - Not mentioned
- **Quote:** "Assessment Results: Continuous and final assessment scores measuring academic performance." (p. 6)

### Demographic Features
- [ ] **Which fields used?** Age and educational background mentioned
- [ ] **final_result excluded from features?** [UNCLEAR] - Not explicitly stated
- **Quote:** "Student Demographics: Age, educational background, and other personal details that offer insight into the diversity of the learner population." (p. 6)

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - Not mentioned
- [ ] **date_registration used?** [UNCLEAR] - Only mentioned that dates with N/A or nulls are handled
- **Quote:** "Since dates are critical variables in the early predictions, all date occurrences with N/A or nulls and replaced with missing values with the column mean values." (p. 7)

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| Unclear temporal filtering of VLE data | High | No explicit statement that VLE clicks are filtered to only include interactions before prediction cutoff. Quote: "Performances of at-risk students were predicted using criteria related to student demographics, VLE engagement, and assessments at various percentages of the course length." (p. 14) - but filtering mechanism not described |
| Unclear assessment filtering | High | No mention of filtering assessments by due_date relative to prediction point |
| Final outcomes potentially in features | Medium | "Final Outcomes: Course completion status is pivotal to classifying students as high-risk or successful." (p. 6) - unclear if this is only used as target or also as feature |
| K-fold CV without student grouping | Medium | K-fold cross-validation mentioned but no indication of student-level grouping to prevent same student appearing in train/test |
| Unregistration date handling | Medium | No mention of whether unregistration_date (which reveals future dropout) is used or excluded |

### Unclear/Missing Information
- [ ] Exact feature engineering pipeline not provided
- [ ] No specification of how temporal cutoffs are implemented for VLE and assessment data
- [ ] Train/test split ratio not specified
- [ ] Student-level grouping in cross-validation not mentioned
- [ ] How different course modules/presentations are handled (pooled vs separate)
- [ ] Random seeds not specified

### Overall Leakage Risk Rating
**[X] High** - Likely leakage, results may be inflated

**Rationale:** The paper lacks critical details about temporal filtering of features. There is no explicit statement that VLE interactions and assessment scores are filtered to only include data available before the prediction cutoff point. The methodology section describes preprocessing (min-max normalization) and feature selection (Butterfly optimization) but does not address temporal constraints. Given the claim of 95.67% accuracy, which is unusually high for early prediction tasks on OULAD, temporal leakage is a significant concern.

---

## Reproducibility

- [ ] Code available? No
- [ ] Preprocessing steps detailed enough to replicate? No - missing critical details on temporal filtering
- [ ] Exact features listed? No - only general categories mentioned
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| Proposed HDL (ECNN+ResNet) | 95.67% | - | 93.78% | 94.24% | 96.45% | p-value (ANOVA): 0.28725 |
| DFFNN | 93.9% | - | 91.62% | 91.23% | 89.75% | p-value (ANOVA): 0.00104 |
| MLP | 71.41% | - | 76.85% | 75.65% | 78.92% | p-value (ANOVA): 0.00012 |

### Experimental Conditions
- **Prediction task:** Four-class classification (Withdrawn, Pass, Fail, Distinction)
- **Evaluation point:** Multiple points (0%, 20%, 40%, 60%, 80%, 100% of course)
- **Class balance:** [UNCLEAR] - Not reported
- **Metrics on which split?** K-fold cross-validation average (K=10)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Not binary - four classes used
- **Withdrawn students:** Separate class (labeled as "students who were unable to complete the course")
- **Distinction students:** Separate class ("completed courses with excellent grades")
- **Sample size after exclusions:** 32,593 students total
- **Quote:** "To mimic OULAD, these algorithms were developed to divide student performance into four categories (students who were unable to complete the course), Pass (students who finished courses with passing grades), Fail (those who did not), and Distinction (those who did not) (completed courses with excellent grades)." (p. 14)

### Results Plausibility Flags
- [X] **Accuracy > 95%** on early prediction? Yes - 95.67% claimed, suspicious for early prediction
- [X] **Large gap vs baselines** without clear methodological advantage? Yes - 24% gap vs MLP without clear justification
- [ ] **Perfect or near-perfect metrics** on any class? Not reported per-class

---

## Key Quotes (Verbatim)

> "The HDL approach is evaluated using the OULAD (Open University Learning Analytics Dataset), which provides a comprehensive and reliable assessment of the model's performance. The hybrid DLT approaches, demonstrating superiority, exhibited greater prediction accuracy than the existing classifiers. Additionally, the models' accuracy increases by about 95.67%, higher than other approaches are DFFNN model (93.9%) and MLP model (71.41%)." (p. 1, Abstract)

> "To improve the prediction model's performance efficiencies, all occurrences of nulls or values with noises in OULAD were eliminated or replaced with mean values. Since dates are critical variables in the early predictions, all date occurrences with N/A or nulls and replaced with missing values with the column mean values." (p. 7)

> "Performances of at-risk students were predicted using criteria related to student demographics, VLE engagement, and assessments at various percentages of the course length." (p. 14)

> "From the experimental results, the proposed HDL model has an accuracy rate of 95.67%, which is higher when compared with the other existing works like the DFFNN model (93.9%) and the MLP model (71.41%)." (p. 15)

---

## Notes

1. **Methodological Concerns:** The paper focuses heavily on the novel architecture (ECNN + ResNet with Butterfly optimization for feature selection) but provides insufficient detail on how temporal constraints are handled in the educational prediction context. This is a critical omission for OULAD experiments.

2. **Unusual Application of CNNs:** The paper applies CNNs (designed for image data with spatial relationships) to tabular educational data. While they provide theoretical justification (p. 10), this is an unconventional choice for non-image data.

3. **Missing Baseline Comparisons:** The paper only compares against MLP and DFFNN. No comparison with standard OULAD baselines (Random Forest, Logistic Regression, LSTM) or prior OULAD literature results.

4. **No Per-Prediction-Point Results:** Although six prediction points are mentioned, results are not broken down by prediction timing, making it impossible to assess early vs. late prediction performance.

5. **Class Imbalance Not Addressed:** The paper mentions addressing class imbalance as a strength of HDL (p. 5) but does not report class distribution or how imbalance was handled.

6. **Information Criteria (AIC, SBIC, HQIC):** The paper mentions using these criteria (p. 8, Table 2) but does not provide the actual values, only mentions they were used for model selection.

7. **Suspiciously High Accuracy:** The 95.67% accuracy is very high for student performance prediction, especially at early prediction points. Most well-controlled OULAD studies report 70-85% accuracy for early prediction tasks. This raises significant concerns about potential data leakage.
