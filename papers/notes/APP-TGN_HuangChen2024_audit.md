# OULAD Audit: Enhancing academic performance prediction with temporal graph networks for massive open online courses

## Metadata
- **Authors:** Qionghao Huang, Jili Chen
- **Year:** 2024
- **Venue:** Journal of Big Data
- **Task:** Classification
- **Prediction Target:** Pass/Fail and Pass/Withdrawn (binary classification)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** Whole semester for main experiments; Weeks 5, 10, 15, 20 for early prediction experiments
- **Is cutoff clearly defined?** Partially - week-based cutoffs for early prediction, but no explicit day-level cutoff definition
- **Quote:** "The task in the experiments for the evaluated models is to exploit students' learning logs of the whole semester to predict their academic performances in the course" (p. 14); "Following a similar experimental setting except for the duration (weeks 5, 10, 15, and 20) of learning logs for training and testing." (p. 16)

### Train/Test Split
- **Split method:** Random split (no indication of student-level or temporal grouping)
- **Split ratio:** 80% training, 20% testing; training further split 90/10 for hyperparameter tuning
- **Is student-level grouping used?** [UNCLEAR] - Not explicitly stated
- **Cross-validation:** No - single train/test split
- **Quote:** "We partition the dataset, allocating 80% of the samples for training purposes and reserving the remaining 20% for testing. The training set undergoes further partitioning. Here, 90% of the samples form the training set, while the remaining portion aids in the process of identifying optimal hyper-parameters and model configurations." (p. 13)

### Courses Used
- **Which modules?** Only code-Module FFF
- **Which presentations?** 2013B and 2013J
- **How handled:** Pooled together
- **Quote:** "A subset of the Open University Learning Analytics dataset (OULA) [21], specifically code-Module FFF (2013B, 2013J), is chosen for evaluation. The refined data encompasses academic records of 3897 students" (p. 12)

---

## Feature Engineering

### VLE Features
- [x] **Temporal filtering applied?** For early prediction experiments (weeks 5, 10, 15, 20), but details on exact filtering mechanism unclear
- [x] **Aggregation method:** Dynamic graphs constructed with 6-day window; nodes represent learning activities, edges represent transitions within a day
- [x] **Feature list provided?** Yes - 7 activity types listed
- **Quote:** "we choose the learning materials (denoted as id_site in the dataset) as the nodes... We cannot build a directed edge between nodes because each learning activity has no fine-grained timestamps. We suppose the materials or nodes used within a day have a non-directional edge between them. The raw features for a node are a tuple (site_id, sum_click, date)." (p. 13); Table 1 lists: Homepage, Subpage, Url, Forumng, Oucontent, Resource, Quiz (p. 13)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Assessment data not explicitly mentioned as a feature
- [ ] **Score vs submission used?** [UNCLEAR]
- [ ] **TMA/CMA distinction made?** [UNCLEAR]
- **Quote:** No explicit mention of assessment features in the methodology

### Demographic Features
- [x] **Which fields used?** Gender, Region, Disability, Highest_education mentioned as examples for global sampling module
- [ ] **final_result excluded from features?** [UNCLEAR] - Not explicitly stated
- **Quote:** "We use the notation at(i, 1) to denote the ith chosen attribute (e.g., Gender, Region, Disability, Highest_education, etc.) from learning management systems." (p. 8); "Specifically, Fa(L) is generated only from the training dataset, not all the raw data from LMS, through which the problem of predicting the current states with possible future information can be avoided." (p. 8)

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - Not mentioned
- [ ] **date_registration used?** [UNCLEAR] - Not mentioned
- **Quote:** No explicit mention of registration features

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| Random train/test split without student grouping | Medium | "We partition the dataset, allocating 80% of the samples for training purposes" (p. 13) - no mention of ensuring same student doesn't appear in both sets |
| Unclear temporal cutoff for VLE features | Medium | For whole-semester prediction, unclear if all VLE interactions are used or only those before a specific point |
| Global sampling from training data only | Low (mitigated) | "Fa(L) is generated only from the training dataset" (p. 8) - authors aware of this concern |
| Pooling two presentations without temporal split | Medium | 2013B and 2013J pooled together without temporal train/test consideration |

### Unclear/Missing Information
- [ ] Whether students appearing in both presentations are handled
- [ ] Exact mechanism of temporal filtering for VLE features
- [ ] Whether assessment scores/submissions are used and how they are filtered
- [ ] Whether unregistration_date is excluded (potential leakage if used)
- [ ] Whether final_result label is properly excluded from demographic features

### Overall Leakage Risk Rating
**[x] Medium** - Some ambiguity, minor concerns

The paper shows awareness of temporal issues (mentioning "the problem of predicting the current states with possible future information" p. 8), but critical details about data preprocessing and temporal cutoffs are not fully specified. The random train/test split without clear student-level grouping is a concern.

---

## Reproducibility

- [ ] Code available? Not mentioned
- [ ] Preprocessing steps detailed enough to replicate? Partially - graph construction described but some details missing
- [x] Exact features listed? Yes for VLE activities (Table 1)
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| **APP-TGN (Pass/Fail)** | 83.22% | - | 73.11% | - | 90.21% | - |
| **APP-TGN (Pass/Withdrawn)** | 77.06% | - | 79.70% | - | 82.43% | - |
| APP-TGN1 (Pass/Fail) | 82.66% | - | 71.23% | - | 87.85% | - |
| APP-TGN1 (Pass/Withdrawn) | 75.13% | - | 77.21% | - | 78.25% | - |
| AP-GT (Pass/Fail) | 80.38% | - | 70.18% | - | 79.55% | - |
| AP-GT (Pass/Withdrawn) | 73.21% | - | 76.48% | - | 74.03% | - |
| MTGNN (Pass/Fail) | 80.21% | - | 69.89% | - | 73.53% | - |
| MTGNN (Pass/Withdrawn) | 72.63% | - | 76.03% | - | 71.40% | - |
| CNN-LSTM (Pass/Fail) | 80.10% | - | 67.92% | - | 73.15% | - |
| CNN-LSTM (Pass/Withdrawn) | 72.26% | - | 75.94% | - | 70.12% | - |
| HRNs (Pass/Fail) | 79.29% | - | 65.74% | - | 64.38% | - |
| HRNs (Pass/Withdrawn) | 71.71% | - | 72.65% | - | 68.34% | - |
| ProbSAP (Pass/Fail) | 77.80% | - | 65.41% | - | 63.11% | - |
| ProbSAP (Pass/Withdrawn) | 70.50% | - | 72.02% | - | 67.53% | - |
| OMLP (Pass/Fail) | 76.60% | - | 64.98% | - | 60.47% | - |
| OMLP (Pass/Withdrawn) | 69.36% | - | 71.81% | - | 50.62% | - |

### Early Prediction Results (Week 20)
| Model | Pass/Fail ACC | Pass/Withdrawn ACC |
|-------|---------------|-------------------|
| APP-TGN | 81.65% | 75.13% |
| APP-TGN1 | 79.11% | 72.08% |
| AP-GT | 76.91% | 70.01% |
| MTGNN | 76.33% | 69.56% |

### Experimental Conditions
- **Prediction task:** Binary classification (Pass/Fail and Pass/Withdrawn as separate tasks)
- **Evaluation point:** End of semester (whole logs) and weeks 5, 10, 15, 20 for early prediction
- **Class balance:** Reported in Figure 2 - Pass: 1877, Fail: 934, Withdrawn: 1086 (N=3897 total)
- **Metrics on which split?** Test set (20% holdout)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Two separate binary tasks: (1) Pass vs Fail, (2) Pass vs Withdrawn
- **Withdrawn students:** Treated as separate class in Pass/Withdrawn task; excluded from Pass/Fail task
- **Distinction students:** Merged with Pass
- **Sample size after exclusions:** 3897 students total for module FFF
- **Quote:** "For the sake of simplicity in our study, students were categorized into three groups: Pass (encompassing Pass and Distinction), Withdrawn, and Fail" (p. 12)

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? No - results are in reasonable range (77-83%)
- [ ] **Large gap vs baselines** without clear methodological advantage? Modest improvements (~3-6% over baselines)
- [ ] **Perfect or near-perfect metrics** on any class? No
- [x] **High recall (90.21%)** on Pass/Fail task warrants scrutiny but may be due to class imbalance

---

## Key Quotes (Verbatim)
> "A subset of the Open University Learning Analytics dataset (OULA) [21], specifically code-Module FFF (2013B, 2013J), is chosen for evaluation. The refined data encompasses academic records of 3897 students, encapsulating student details, online learning interaction logs, and academic performance." (p. 12)

> "We partition the dataset, allocating 80% of the samples for training purposes and reserving the remaining 20% for testing." (p. 13)

> "we choose the learning materials (denoted as id_site in the dataset) as the nodes. Not all the learning materials or learning activities are employed in the graph construction" (p. 13)

> "We suppose the materials or nodes used within a day have a non-directional edge between them. The raw features for a node are a tuple (site_id, sum_click, date)." (p. 13)

> "APP-TGN achieves the best performance at a window size of 6 days." (p. 18)

> "Specifically, Fa(L) is generated only from the training dataset, not all the raw data from LMS, through which the problem of predicting the current states with possible future information can be avoided." (p. 8)

---

## Notes

1. **Single Module Only**: The study uses only module FFF from OULAD, limiting generalizability claims. The OULAD dataset contains 7 modules, but results here only apply to one.

2. **Graph Construction Detail**: The paper constructs temporal graphs from VLE interactions where nodes are activity types and edges represent same-day co-occurrence. This is a novel approach but means fine-grained temporal ordering within a day is lost.

3. **No Assessment Features**: Unlike many OULAD studies, this paper does not appear to use assessment scores as features, focusing primarily on VLE clickstream data.

4. **Class Imbalance**: The dataset has imbalanced classes (Pass: 1877, Fail: 934, Withdrawn: 1086). The high recall values on Pass/Fail (90.21%) may reflect this imbalance.

5. **Window Size Sensitivity**: The optimal 6-day window for graph construction is an important hyperparameter. Performance degrades with larger windows, suggesting temporal locality is important.

6. **Two Separate Binary Tasks**: The paper frames this as two separate binary classification problems rather than a single multi-class problem, which is a valid but specific experimental design choice.

7. **Statistical Significance**: Results marked with asterisk (*) indicating p < 0.001 via two-sided t-test, showing the improvements are statistically significant.

8. **Limitations Acknowledged**: Authors acknowledge limitations including limited course interactions, inability to learn incrementally, ethical considerations, and generalizability concerns (p. 22).
