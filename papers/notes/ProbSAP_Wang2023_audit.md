# OULAD Audit: ProbSAP: A comprehensive and high-performance system for student academic performance prediction

## Metadata
- **Authors:** Xinning Wang, Yuben Zhao, Chong Li, Peng Ren
- **Year:** 2023
- **Venue:** Pattern Recognition (Volume 137, 2023, 109309)
- **Task:** Regression
- **Prediction Target:** Course final mark prediction (continuous score 0-100)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** [UNCLEAR] - No specific temporal cutoff point is defined. The paper uses historical academic data and current semester behavior features.
- **Is cutoff clearly defined?** No
- **Quote:** "our work focuses on both chronology and comprehensiveness, that is, taking into account student performance in both the historical years and the current semester, as well as comprehensive characteristics that may influence academic performance." (p. 3)

### Train/Test Split
- **Split method:** Random split
- **Split ratio:** 80% training / 20% testing
- **Is student-level grouping used?** [UNCLEAR] - Not explicitly stated
- **Cross-validation:** [UNCLEAR] - Paper mentions "cross-validated instance set for model construction and adjustment" but does not specify K-fold details
- **Quote:** "In our experiment, training set means the cross-validated instance set for model construction and adjustment. and testing set means the varying instance set for model evaluation, accounting for 80% and 20% of the overall set respectively." (p. 11)

### Courses Used
- **Which modules?** Primary dataset is from a Chinese university (Ocean University of China), not OULAD. OULAD is only used for validation/benchmarking.
- **Which presentations?** For primary dataset: 2015-2018 (4420 students in Probability Statistics course)
- **How handled:** Single course prediction model (Probability Statistics as main example)

### OULAD Usage Note
- **OULAD is NOT the primary dataset** - It is only used as a benchmark dataset for validation in Section 5.2.5 (Table 9)
- **Quote:** "We use the standard educational dataset, student performance dataset (SPD) and open university learning analytics dataset (OULAD) in [5] to evaluate the performance of ProbSAP and validate our design through analysis of benchmark performance." (p. 18)

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** [UNCLEAR/NOT APPLICABLE] - Paper does not use VLE features in the traditional OULAD sense
- [ ] **Aggregation method:** N/A for primary dataset
- [ ] **Feature list provided?** Yes, for their primary dataset (Table 1, p. 5)
- **Quote:** N/A - Paper uses different data structure than OULAD VLE

### Assessment Features
- [ ] **Only past assessments used?** Uses historical course scores (ACS, ILAS, AMS I, AMS II, CFITS)
- [ ] **Score vs submission used?** Course scores used
- [ ] **TMA/CMA distinction made?** N/A - Different assessment structure
- **Quote:** "its output matrix Oij not only includes 7 basic features (e.g., SID, ACS, ILAS, AMSI, AMSII, CFITS, and AS), but also contains 10 calculated features in Table 1" (p. 6)

### Demographic Features
- [ ] **Which fields used?** Gender, age, hometown filtered out during preprocessing
- [ ] **final_result excluded from features?** N/A - Different dataset structure
- **Quote:** "To examine the extraction of the relevant features for mark prediction, we filter off gender, age, social security ID, telephone number, parent information, etc., through the filtering function fstudent" (p. 5)

### Registration Features
- [ ] **unregistration_date used?** N/A
- [ ] **date_registration used?** Enrollment time (ETIME) used for sorting/grouping
- **Quote:** "we sort student matrix by a portion of student ID such as department number and enrollment year" (p. 5)

### Behavioral Features (Primary Dataset - Not OULAD)
- **Features used:** Breakfast frequency (BF), Breakfast time (BT), Campus card spending (ASCC), Teacher average scores (ASPS)
- **Quote:** "ASPS, BF, BT, and ASCC represent average score of teachers in Probability Statistics, breakfast frequency, breakfast time, and the amount spent in campus card in current semester respectively" (p. 6)

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| Target variable timing unclear | Medium | No clear statement that behavioral features (BF, BT, ASCC) are collected before the exam period |
| Teacher score feature (ASPS) | High | "Average score of teachers in Probability Statistics" - unclear if this includes current cohort's scores which would leak information |
| No temporal split validation | Medium | Random 80/20 split without temporal consideration |
| OULAD-specific methodology unclear | High | Paper does not describe how OULAD data was preprocessed for their framework |

### Unclear/Missing Information
- [x] Exact temporal cutoff for "current semester" features
- [x] Whether ASPS (teacher average score) includes current cohort's scores
- [x] How OULAD dataset was adapted to their feature engineering pipeline
- [x] Student-level grouping in train/test split
- [x] Whether breakfast features are collected before or during exam period

### Overall Leakage Risk Rating
**[x] Medium** - Some ambiguity, minor concerns

**Rationale:** The paper primarily focuses on their own Chinese university dataset, not OULAD. For OULAD benchmarking, no details are provided about preprocessing or feature engineering, making it impossible to assess leakage risk for OULAD experiments specifically. The methodology description applies to their primary dataset only.

---

## Reproducibility

- [x] Code available? Yes - GitHub (https://github.com/mulanbenben/Student_academic_data) and Figshare (https://figshare.com/articles/dataset/Student_academic_data/21685748)
- [ ] Preprocessing steps detailed enough to replicate? Partially - detailed for primary dataset, unclear for OULAD
- [x] Exact features listed? Yes, for primary dataset (Table 1)
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics (OULAD Benchmark - Table 9, p. 18)
| Model | MAE | RMSE | MAPE | C | R2 | NASH | VAF | a10-index |
|-------|-----|------|------|---|----|----- |-----|-----------|
| **ProbSAP (Training)** | 1.9728 | 2.6814 | 0.0397 | 0.9796 | 0.9520 | 0.9498 | 93.0129 | 0.9499 |
| **ProbSAP (Testing)** | 3.0344 | 3.9108 | 0.0551 | 0.9573 | 0.9318 | 0.9041 | 90.8556 | 0.9215 |
| Catboost-SHAP (Training) | 3.9564 | 5.0130 | 0.0587 | 0.9598 | 0.9245 | 0.9046 | 89.9642 | 0.8929 |
| Catboost-SHAP (Testing) | 4.7928 | 5.4187 | 0.0725 | 0.9117 | 0.8964 | 0.7910 | 82.8540 | 0.8795 |
| AS-SAN (Training) | 3.8340 | 4.6259 | 0.0525 | 0.9613 | 0.9351 | 0.9289 | 90.2003 | 0.9043 |
| AS-SAN (Testing) | 4.4239 | 5.1560 | 0.0657 | 0.9248 | 0.8968 | 0.8816 | 85.4822 | 0.8857 |

### Performance Metrics (Primary Dataset - Probability Statistics Course)
| Model | MAE (Test) | RMSE (Test) | R2 (Test) | a10-index (Test) |
|-------|------------|-------------|-----------|------------------|
| **ProbSAP (K=4)** | 1.4219 | 1.8951 | 0.9807 | 0.9866 |
| CNN | 9.5665 | 12.6398 | 0.6029 | 0.5279 |
| SVR | 8.5740 | 11.8364 | 0.6271 | 0.5725 |
| RFR | 8.8146 | 10.4859 | 0.6182 | 0.5200 |
| XGBoost | 9.3280 | 11.2619 | 0.6061 | 0.5050 |
| Catboost-SHAP | 5.0989 | 6.9779 | 0.8494 | 0.7841 |
| AS-SAN | 4.2431 | 5.8716 | 0.8813 | 0.8170 |

### Experimental Conditions
- **Prediction task:** Regression (continuous score prediction 0-100)
- **Evaluation point:** End of semester (final mark prediction)
- **Class balance:** Imbalanced - approximately 20% failed (0-59) and 80% passed (60-100)
- **Metrics on which split?** Both training and testing sets reported separately

### Class Definition (Critical for Comparison)
- **Task type:** Regression, not classification
- **Score range:** 0-100 continuous scale
- **Pass/Fail threshold:** 60 points (mentioned in context, not used as classification target)
- **Sample size:** Primary dataset: 4420 students; OULAD: [UNCLEAR - not specified]
- **Quote:** "the student score dataset include approximately 20% failed cases ranging from 0 to 59 points and 80% passed cases ranging from 60 to 100 points" (p. 3)

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? N/A - This is regression task
- [x] **Large gap vs baselines** without clear methodological advantage? Yes - ProbSAP shows MAE of 1.42 vs next best AS-SAN at 4.24 (67% improvement)
- [ ] **Perfect or near-perfect metrics** on any class? R2 of 0.98 is very high but plausible for regression with good features

**Note:** The extremely large performance gap between ProbSAP and baselines (67-85% MAE reduction) warrants scrutiny. The improvement may be due to the clustering preprocessing which essentially creates separate models for different student groups.

---

## Key Quotes (Verbatim)

> "Note that SAP prediction indicates the course final mark prediction of college students." (p. 2)

> "The multi-dimensional distribution from Dean Office SQL database is used to construct an imbalanced classification and regression dataset, which contains approximately 108,034 college students, 206,314 examination score records, and more than 48 million campus consumption records" (p. 4)

> "We use the standard educational dataset, student performance dataset (SPD) and open university learning analytics dataset (OULAD) in [5] to evaluate the performance of ProbSAP" (p. 18)

> "The validation results based on SPD and OULAD demonstrate that the fusion mechanism of scalable metadata clustering and XGBoost-enhanced SAP prediction can be extended to effectively track student's multiple characteristics from other educational datasets." (p. 18)

> "training set means the cross-validated instance set for model construction and adjustment. and testing set means the varying instance set for model evaluation, accounting for 80% and 20% of the overall set respectively." (p. 11)

---

## Notes

### Key Methodology Points
1. **ProbSAP Framework Components:**
   - Collaborative data processing module
   - Scalable metadata clustering (K-means based, K=4-6)
   - XGBoost-enhanced SAP prediction with custom S-Huber loss function

2. **Primary Innovation:** Clustering students before prediction to handle class imbalance, then training separate XGBoost models per cluster.

3. **OULAD as Secondary Dataset:** OULAD is NOT the primary focus - it's only used for benchmark validation. The paper's methodology is designed for their Chinese university dataset with very different feature structures.

### Critical Assessment for OULAD Research
- **Limited OULAD-specific information:** The paper provides no details on how OULAD was preprocessed, which features were used, or how the framework was adapted.
- **Different task framing:** Their approach predicts continuous scores (regression), while most OULAD studies focus on classification (pass/fail, dropout).
- **Cannot directly compare:** Results on OULAD (Table 9) cannot be easily compared to other OULAD studies due to different task formulation and missing preprocessing details.

### Strengths
- Well-documented methodology for primary dataset
- Code and data availability
- Comprehensive evaluation metrics
- Multiple baseline comparisons

### Weaknesses
- OULAD preprocessing not documented
- No temporal validation strategy
- Potential feature leakage concerns (ASPS, behavioral timing)
- Very large performance gaps vs baselines suggest possible methodological issues
