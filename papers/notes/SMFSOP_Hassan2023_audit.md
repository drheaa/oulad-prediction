# OULAD Audit: SMFSOP: A semantic-based modelling framework for student outcome prediction

## Metadata
- **Authors:** Yomna M.I. Hassan, Abeer Elkorany, Khaled Wassif
- **Year:** 2023
- **Venue:** Journal of King Saud University - Computer and Information Sciences
- **Task:** Classification
- **Prediction Target:** Pass/Fail (binary classification of student passing status)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** [UNCLEAR] - No specific prediction point/week is mentioned
- **Is cutoff clearly defined?** No
- **Quote:** No quote available - the paper does not specify when during the course predictions are made

### Train/Test Split
- **Split method:** K-fold cross-validation
- **Split ratio:** 5-fold cross-validation with 3 repeats
- **Is student-level grouping used?** [UNCLEAR] - Not specified whether students are grouped to prevent leakage
- **Cross-validation:** Yes, K=5, r=3
- **Quote:** "Cross-validation is used to make sure the results are stable over multiple runs. Used values for repeated k-fold cross-validation are: k (partitions = 10 'for regression', partitions = 5 'for classification'), r(repeats)=3." (p. 9)

### Courses Used
- **Which modules?** Only "FFF" course
- **Which presentations?** [UNCLEAR] - Not specified which presentations/years
- **How handled:** Single course analysis
- **Quote:** "Classification of students' status (either pass or fail) in the 'FFF' course was utilized as a reference to compare the results of using the suggested framework for classification tasks." (p. 6)

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** [UNCLEAR] - Not specified
- [ ] **Aggregation method:** [UNCLEAR] - The paper focuses on semantic mapping of attribute names to CoI model, not on VLE feature engineering details
- [ ] **Feature list provided?** No - specific OULAD features used are not listed
- **Quote:** "Dataset 3 is different from the other datasets, as they didn't incorporate many features that can be easily mapped to the CoI model. However, selected attributes from the mapping were fairly similar to the selected attributes through standard feature selection in previous research (Raj and VG, 2022)." (p. 7)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Not specified
- [ ] **Score vs submission used?** [UNCLEAR]
- [ ] **TMA/CMA distinction made?** [UNCLEAR]
- **Quote:** No specific quote - assessment feature handling not described

### Demographic Features
- [ ] **Which fields used?** [UNCLEAR] - Not specified
- [ ] **final_result excluded from features?** [UNCLEAR] - Not explicitly stated
- **Quote:** No specific quote - demographic feature handling not described

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - Not specified (LEAKAGE RISK if yes)
- [ ] **date_registration used?** [UNCLEAR]
- **Quote:** No specific quote - registration feature handling not described

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| No temporal cutoff specified | High | Paper does not mention when predictions are made or how features are filtered temporally |
| K-fold CV without student grouping | Medium | "Used values for repeated k-fold cross-validation are: k...partitions = 5 'for classification'" (p. 9) - no mention of student-level grouping |
| Feature engineering details missing | High | No description of which OULAD features were used or how they were processed |
| Unregistration_date usage unknown | Medium | Registration features not discussed |

### Unclear/Missing Information
- [x] No prediction time point specified (critical for OULAD)
- [x] No description of which specific OULAD tables/features were used
- [x] No description of how VLE interactions were aggregated
- [x] No mention of temporal filtering for assessments or VLE data
- [x] Student-level grouping in cross-validation not specified
- [x] Sample size after preprocessing not provided
- [x] Class balance not reported

### Overall Leakage Risk Rating
**[x] High** - Likely leakage, results may be inflated

**Justification:** The paper provides almost no details about OULAD-specific preprocessing, temporal cutoffs, or feature engineering. The focus is entirely on the semantic mapping framework rather than careful handling of temporal data. Without knowing when predictions are made or how features are filtered, data leakage is likely.

---

## Reproducibility

- [ ] Code available? Not mentioned
- [ ] Preprocessing steps detailed enough to replicate? **No** - OULAD-specific preprocessing not described
- [ ] Exact features listed? **No** - Features used from OULAD not specified
- [ ] Random seeds specified? **No**

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| Without Clustering (baseline) | 85.43 | - | 0.87 | 86.5 | - | - |
| With (K-means/Path) | 87.12 | - | 0.85 | 86.8 | - | - |
| With (K-means/Bert) | 88.2 | - | 0.89 | 88.2 | - | - |
| With (DBSCAN/Path) | 80.9 | - | 0.8 | 81.2 | - | - |
| With (DBSCAN/BERT) | 85 | - | 0.82 | 87.304 | - | - |
| With (Kernel k-means/Path) | 89.9 | - | 0.932 | 92.23 | - | - |
| With (Kernel k-means/Bert) | **92** | - | **0.95** | **93.7** | - | - |
| Baseline Paper (Zhang et al., 2023) | 90.44 | - | 0.9352 | 90.58 | - | - |

**Source:** Table 3, p. 12

### Experimental Conditions
- **Prediction task:** Binary pass/fail classification
- **Evaluation point:** [UNCLEAR] - Not specified
- **Class balance:** Not reported
- **Metrics on which split?** 5-fold cross-validation average

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Pass vs Fail
- **Withdrawn students:** [UNCLEAR] - Not specified how handled
- **Distinction students:** [UNCLEAR] - Not specified how handled
- **Sample size after exclusions:** [UNCLEAR] - Not reported
- **Quote:** "Classification of students' status (either pass or fail) in the 'FFF' course was utilized as a reference" (p. 6)

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? No - highest is 92%
- [x] **Large gap vs baselines** without clear methodological advantage? The proposed method (92%) outperforms baseline (90.44%) by ~1.5%, which is modest
- [ ] **Perfect or near-perfect metrics** on any class? No

---

## Key Quotes (Verbatim)

> "OULAD is a publicly available dataset that contains educational data from a blended learning program at an online university. The OULAD dataset includes data on over 32,000 students enrolled in courses between 2013 and 2014." (p. 6)

> "Classification of students' status (either pass or fail) in the 'FFF' course was utilized as a reference to compare the results of using the suggested framework for classification tasks." (p. 6)

> "Regarding the classification task, earlier work conducted on the OULAD dataset have shown a variation in performance over the multiple courses existing in the dataset (Zhang et al., 2023). Best classification was achieved over the 'FFF' course, where SVC rbf reached an accuracy of 90.44%." (p. 3)

> "For the 'Open university learning Analytics dataset' (OULAD), accuracy is improved by 1.56%, F1-score enhanced by 0.014. Precision is enhanced by 3.1%." (p. 1, Abstract)

> "Dataset 3 is different from the other datasets, as they didn't incorporate many features that can be easily mapped to the CoI model." (p. 7)

---

## Notes

1. **Primary Focus Not OULAD:** This paper's primary contribution is the SMFSOP semantic mapping framework, not OULAD-specific analysis. OULAD is used as a third dataset to demonstrate generalizability of the approach for classification tasks (vs regression for the other two datasets).

2. **Limited OULAD Details:** The paper provides extensive detail about the StudentLife and Social Networks datasets but very limited information about OULAD preprocessing, feature selection, or temporal handling.

3. **Single Course (FFF):** Only the FFF course is used, which is noted in prior work as having the best classification performance. This limits generalizability claims.

4. **Comparison Baseline:** The comparison baseline is Zhang et al., 2023 which reports 90.44% accuracy on FFF course with SVC-rbf.

5. **Framework Focus:** The paper's contribution is semantic similarity-based attribute mapping to the Community of Inquiry (CoI) model, followed by clustering and per-cluster prediction. The specific ML handling of OULAD temporal structure is not the paper's concern.

6. **No Early Prediction Claim:** Unlike many OULAD papers, this paper does not claim to do early prediction - the prediction timing is simply not discussed.

7. **Results Interpretation:** The 92% accuracy achieved may not be comparable to other OULAD papers due to:
   - Unknown prediction point
   - Unknown feature set
   - Unknown class definitions (handling of Withdrawn/Distinction)
   - Unknown sample size
   - Single course (FFF) only
