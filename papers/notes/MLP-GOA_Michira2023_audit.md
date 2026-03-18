# OULAD Audit: Improved Multilayer Perceptron Neural Networks Weights and Biases Based on The Grasshopper optimization Algorithm to Predict Student Performance on Ambient Learning

## Metadata
- **Authors:** Mercy K. Michira, Richard M. Rimiru, Waweru R. Mwangi
- **Year:** 2023
- **Venue:** ICMLSC 2023: 7th International Conference on Machine Learning and Soft Computing, Chongqing, China (ACM)
- **Task:** Classification
- **Prediction Target:** Pass/Fail (Binary classification)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** [UNCLEAR] - No specific prediction point mentioned; appears to be end-of-course prediction
- **Is cutoff clearly defined?** No
- **Quote:** "The students were assessed for the duration of a complete course and evaluation of the course outcome is done at the end of the semester." (p. 4)

### Train/Test Split
- **Split method:** [UNCLEAR] - Not explicitly stated (appears to be random)
- **Split ratio:** 70:25% (Note: this does not add up to 100%, likely a typo for 70:30 or 75:25)
- **Is student-level grouping used?** [UNCLEAR]
- **Cross-validation:** No mention of cross-validation
- **Quote:** "Training and testing dataset for the models was set to the ratio 70:25%." (p. 5)

### Courses Used
- **Which modules?** N/A - **This paper does NOT use OULAD dataset**
- **Which presentations?** N/A
- **How handled:** N/A
- **Quote:** "The dataset that was used in this study was obtained from the KCA University that offer different courses in the Ambient learning environment. The number of students enrolled in this course were 600 and they were able to complete their course." (p. 4)

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** [UNCLEAR]
- [ ] **Aggregation method:** Sum of clicks per day
- [ ] **Feature list provided?** Yes, partially
- **Quote:** "Sum of click - Total number of logins on course activity per day" (p. 4, Table 1)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR]
- [ ] **Score vs submission used?** Score used
- [ ] **TMA/CMA distinction made?** No
- **Quote:** Features include "Weighted grades - Assessment average per module", "Pass rate - Pass rate per module in all assessments", "Exam score - Final exam score after completion of a course" (p. 4, Table 1)

### Demographic Features
- [ ] **Which fields used?** [UNCLEAR] - Not explicitly listed
- [ ] **final_result excluded from features?** [UNCLEAR] - Final result listed as target variable
- **Quote:** "Final result - Final exam assessment at the end of course" (p. 4, Table 1)

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR]
- [ ] **date_registration used?** [UNCLEAR]
- **Quote:** N/A

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| Exam score used as feature | High | "Exam score - Final exam score after completion of a course" (p. 4, Table 1) - Using final exam score to predict final result is circular/leaky |
| No temporal cutoff specified | High | No indication that features are filtered to a point before the prediction target is known |
| Pass rate as feature | Medium | "Pass rate - Pass rate per module in all assessments" - Unclear if this is computed before or after final result |

### Unclear/Missing Information
- [x] No clear temporal cutoff for feature extraction
- [x] Student grouping in train/test split not specified
- [x] Whether exam score is a future-leaking feature (appears to be final exam which would leak target)
- [x] Data preprocessing details are minimal
- [x] Train/test split ratio stated as "70:25%" which is mathematically incorrect

### Overall Leakage Risk Rating
**[x] High** - Likely leakage, results may be inflated

**Rationale:** The use of "Exam score - Final exam score after completion of a course" as a feature to predict the final result is highly problematic. This appears to be circular reasoning where the outcome (final exam score) is used to predict another outcome (pass/fail). Additionally, no temporal filtering is described for any features.

---

## Reproducibility

- [ ] Code available? No
- [ ] Preprocessing steps detailed enough to replicate? No - minimal details provided
- [ ] Exact features listed? Partially - 7 features listed in Table 1
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| MLP-GOA (Pass) | 0.93 | - | 0.93 | 0.95 | 0.93 | RMSE: 0.1788 |
| MLP-GOA (Fail) | 0.93 | - | 0.90 | 0.94 | 0.92 | - |
| MLP-GA (Pass) | 0.91 | - | 0.90 | 0.93 | 0.91 | - |
| MLP-GA (Fail) | 0.91 | - | 0.91 | 0.92 | 0.90 | - |
| MLP-NN (Pass) | 0.84 | - | 0.82 | 0.87 | 0.84 | RMSE: 0.535 |
| MLP-NN (Fail) | 0.84 | - | 0.82 | 0.86 | 0.83 | - |

### Experimental Conditions
- **Prediction task:** Binary pass/fail
- **Evaluation point:** End of course/semester
- **Class balance:** [UNCLEAR] - Not reported
- **Metrics on which split?** Test set (based on 70:25 split mention)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Pass vs Fail
- **Withdrawn students:** [UNCLEAR] - Not mentioned
- **Distinction students:** [UNCLEAR] - Not mentioned
- **Sample size after exclusions:** N=600 students
- **Quote:** "The number of students enrolled in this course were 600 and they were able to complete their course." (p. 4)

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? No - 93% at end of course
- [x] **Large gap vs baselines** without clear methodological advantage? 9% gap between MLP-GOA (93%) and MLP-NN (84%)
- [ ] **Perfect or near-perfect metrics** on any class? No

---

## Key Quotes (Verbatim)
> "The dataset that was used in this study was obtained from the KCA University that offer different courses in the Ambient learning environment. The number of students enrolled in this course were 600 and they were able to complete their course." (p. 4)

> "Training and testing dataset for the models was set to the ratio 70:25%." (p. 5)

> "The MLP-GOA architecture implemented the input layer according to selected dataset features, 13 neurons in the hidden, and 3 neurons for output layer (6-13-2)" (p. 5)

> "MLP- GOA algorithm attained the highest precision value with a percentage of 95% and 94 % for pass, and fail respectively." (p. 5)

---

## Notes

**CRITICAL: This paper does NOT use the OULAD dataset.** It uses a proprietary dataset from KCA University in Kenya. This audit template was designed for OULAD papers, so many fields are not applicable.

**Key Concerns:**
1. The paper uses "Exam score - Final exam score after completion of a course" as a feature, which appears to directly leak the target variable (final result). Predicting pass/fail using the final exam score is essentially circular.

2. The dataset is very small (N=600) and from a single institution.

3. The train/test split is stated as "70:25%" which does not sum to 100%, suggesting either a typo or the existence of an unreported validation set.

4. The network architecture is described as "(6-13-2)" meaning 6 input features, 13 hidden neurons, and 2 output neurons, but Table 1 lists 7 features. This is inconsistent.

5. No cross-validation is mentioned, and with a small dataset, this raises concerns about result stability.

6. The primary contribution is the optimization algorithm (GOA) for training MLP weights, not a novel approach to student performance prediction per se.
