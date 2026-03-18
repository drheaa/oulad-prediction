# OULAD Audit: Improving academic performance predictions with dual graph neural networks

## Metadata
- **Authors:** Qionghao Huang, Yan Zeng
- **Year:** 2024
- **Venue:** Complex & Intelligent Systems (Springer)
- **Task:** Classification
- **Prediction Target:** Pass/Fail and Pass/Withdrawn (binary classification)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** Complete semester data OR partial data at Weeks 5, 10, 15, 20
- **Is cutoff clearly defined?** Yes, for early prediction experiments
- **Quote:** "Experimental settings were similar except for the duration (weeks 5, 10, 15, and 20) utilized for training and testing from learning logs." (p. 14/3570)

### Train/Test Split
- **Split method:** Random split (not explicitly stated to be by student or temporal)
- **Split ratio:** 80% training / 20% testing; training further split 90/10 for validation
- **Is student-level grouping used?** [UNCLEAR] - Not explicitly stated
- **Cross-validation:** No (single train/test split mentioned)
- **Quote:** "The dataset is allocated into two sections. The larger section, comprising 80% of the samples, is dedicated to training. The smaller section, containing the remaining 20%, is reserved for testing. The training section undergoes further division, where 90% of the samples are for training, and the remaining portion serves to assess potential models and determine optimal hyper-parameters and architectures." (p. 11/3567)

### Courses Used
- **Which modules?** Single module: CCC only
- **Which presentations?** [UNCLEAR] - Not specified which year presentations
- **How handled:** Single pooled model
- **Quote:** "In accordance with the research conducted by Li et al. [15], code-Module CCC from OULA was chosen for evaluation. Following pre-processing, academic data were gathered for 3983 students" (p. 11/3567)

---

## Feature Engineering

### VLE Features
- [x] **Temporal filtering applied?** Yes, for early prediction experiments (weeks 5, 10, 15, 20)
- [x] **Aggregation method:** Graph-based; nodes represent learning activities, edges connect activities occurring within same time window (6-day window optimal)
- [x] **Feature list provided?** Yes
- **Quote:** "Learning materials (denoted as id_site in the dataset) are chosen as nodes... it is assumed that materials or nodes used within a day have non-directional edges between them. The raw features for a node are a tuple (site_id, sum_click, date)." (p. 11/3567)

**Activities used (Table 2, p. 12/3568):**
- Homepage, Subpage, Url, Forumng, Oucontent, Resource, Quiz

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Assessment data not explicitly discussed as separate feature
- [ ] **Score vs submission used?** [UNCLEAR]
- [ ] **TMA/CMA distinction made?** [UNCLEAR]
- **Quote:** No direct quote about assessment handling

### Demographic Features
- [x] **Which fields used?** Listed in Table 3 (p. 12/3568): Highest_education, age_band, Studied_credits, Disability, Final_result, Gender, Region, Num_of_prev_attempts, plus VLE interaction summaries
- [ ] **final_result excluded from features?** NO - **CRITICAL LEAKAGE**: Final_result is explicitly listed as an attribute feature
- **Quote:** Table 3 lists "Final_result" with description "Outcome of student's module presentation" as an attribute for constructing attribute-based graphs (p. 12/3568)

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - Not mentioned
- [ ] **date_registration used?** [UNCLEAR] - Not mentioned
- **Quote:** N/A

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| Final_result used as feature | **HIGH** | Table 3 (p. 12/3568) explicitly lists "Final_result: Outcome of student's module presentation" as an attribute for attribute-based graph construction |
| No student-level train/test split mentioned | Medium | Paper states 80/20 split but doesn't specify if students are grouped to prevent same student appearing in train and test (p. 11/3567) |
| Unclear temporal filtering for full-semester prediction | Medium | For "complete online learning logs" experiment, unclear if any future data is used |

### Unclear/Missing Information
- [x] Whether train/test split respects student boundaries
- [x] Which course presentations (years) are used
- [x] How assessment scores are incorporated (if at all)
- [x] Whether withdrawn students' VLE data after withdrawal is excluded
- [x] Exact preprocessing steps for handling missing values

### Overall Leakage Risk Rating
**[x] High** - Likely leakage, results may be inflated

**Justification:** The explicit inclusion of "Final_result" as an attribute feature in Table 3 is a critical data leakage issue. The final_result IS the prediction target - using it as an input feature means the model has direct access to the label during training and inference. This alone would invalidate all reported results.

---

## Reproducibility

- [ ] Code available? No - "The authors have no permission to share the dataset." (p. 17/3573) - No mention of code availability
- [ ] Preprocessing steps detailed enough to replicate? Partially - graph construction described but some details missing
- [x] Exact features listed? Yes - Tables 2 and 3 provide feature lists
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy (Pass/Fail) | Accuracy (Pass/Withdrawn) | F1 (Pass/Fail) | F1 (Pass/Withdrawn) |
|-------|----------|-----|----|-----------|
| APP-DGNN (proposed) | 83.96% | 90.18% | 72.30% | 91.11% |
| AP-GT | 81.35% | 87.23% | 70.85% | 89.02% |
| MTGNN | 80.61% | 86.18% | 67.63% | 87.27% |
| GRU | 76.23% | 83.61% | 64.82% | 83.41% |
| MLP | 73.36% | 79.35% | 62.31% | 80.52% |
| LR | 71.14% | 76.27% | 61.05% | 77.12% |
| SVM | 71.29% | 76.51% | 61.30% | 77.47% |

### Early Prediction Results (Week 20)
| Model | Accuracy (Pass/Fail) | Accuracy (Pass/Withdrawn) |
|-------|----------|-----|
| APP-DGNN | 80.50% | 82.10% |
| AP-GT | 78.24% | 80.10% |
| MTGNN | 77.33% | 79.53% |

### Experimental Conditions
- **Prediction task:** Binary classification (Pass/Fail OR Pass/Withdrawn)
- **Evaluation point:** End of semester (complete logs) OR Weeks 5, 10, 15, 20 (early prediction)
- **Class balance:** Reported - Distinction: 498, Pass: 1179, Fail: 753, Withdrawal: 1553 (total 3983 students)
- **Metrics on which split?** Test set (20% holdout)

### Class Definition (Critical for Comparison)
- **If binary, what classes?**
  - Task 1: Pass (Pass + Distinction merged) vs Fail
  - Task 2: Pass (Pass + Distinction merged) vs Withdrawn
- **Withdrawn students:** Separate class (used in Pass/Withdrawn task only)
- **Distinction students:** Merged with Pass
- **Sample size after exclusions:** 3983 students total from CCC module
- **Quote:** "For the experimental study, the students were categorized into three groups: Pass (which comprised both Pass and Distinction), Withdrawal, and Fail. Various combinations of these groups were utilized for diverse tasks." (p. 11/3567)

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? No
- [x] **Large gap vs baselines** without clear methodological advantage? Yes - but may be explained by data leakage
- [ ] **Perfect or near-perfect metrics** on any class? No

---

## Key Quotes (Verbatim)

> "In accordance with the research conducted by Li et al. [15], code-Module CCC from OULA was chosen for evaluation. Following pre-processing, academic data were gathered for 3983 students, encompassing basic details, online learning behavior data, and learning evaluation data." (p. 11/3567)

> "The dataset is allocated into two sections. The larger section, comprising 80% of the samples, is dedicated to training. The smaller section, containing the remaining 20%, is reserved for testing." (p. 11/3567)

> "Directed edges between nodes cannot be built due to the lack of fine-grained timestamps for each learning activity, so it is assumed that materials or nodes used within a day have non-directional edges between them." (p. 11/3567)

> "APP-DGNN achieves the best performance at a window size of 6 days for both sub-tasks." (p. 15/3571)

> "The proposed APP-DGNN excels in comparison to other models in both sub-tasks, attaining prediction performance of 83.96% in Pass/Fail task and 90.18% in Pass/Withdrawn task." (p. 12/3568)

---

## Notes

1. **Critical Issue - Final_result Leakage:** Table 3 on page 12/3568 explicitly lists "Final_result" (described as "Outcome of student's module presentation") as one of the attributes used for constructing attribute-based graphs. This is the prediction target itself being used as an input feature, which represents severe data leakage. All reported results should be considered invalid due to this issue.

2. **Single Course Module:** Only CCC module is used, limiting generalizability claims. The authors follow Li et al. [15] in this choice but don't explain why only one module was selected.

3. **Graph Construction:** The interaction-based graph uses a 6-day window to connect learning activities. Nodes are learning materials (id_site), edges connect materials accessed within the same time window.

4. **Statistical Testing:** The paper includes t-tests comparing APP-DGNN to baselines with p-values reported, which is good practice. However, these statistical tests are meaningless if the underlying results are compromised by data leakage.

5. **No Code Availability:** Authors state they have no permission to share the dataset (which is public anyway - OULAD), but make no mention of code availability, hindering reproducibility.

6. **Ambiguous Split Method:** The paper describes an 80/20 train/test split but does not clarify whether this respects student boundaries. If samples are split randomly without grouping by student, there could be additional leakage if any student has multiple records.

7. **Window Size Sensitivity:** Table 7 shows performance varies with window size (2-12 days), with 6 days being optimal. This parameter sensitivity analysis is useful but doesn't address the fundamental leakage issue.
