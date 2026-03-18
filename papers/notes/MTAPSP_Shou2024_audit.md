# OULAD Audit: Predicting Student Performance in Online Learning: A Multidimensional Time-Series Data Analysis Approach

## Metadata
- **Authors:** Zhaoyu Shou, Mingquan Xie, Jianwen Mo, Huibing Zhang
- **Year:** 2024
- **Venue:** Applied Sciences (MDPI)
- **Task:** Classification (Multi-classification and Binary)
- **Prediction Target:** Four categories: Distinction, Pass, Fail, Withdrawn (multi-class); Also binary tasks (WF-PD, F-PD, W-PD)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** Multiple prediction points at 20%, 40%, 60%, 80%, and 100% of course length (270 days standardized)
- **Is cutoff clearly defined?** Yes, course duration percentages are clearly stated
- **Quote:** "To verify the early prediction ability of the model, this paper divided the data by course time length into five segments of 20%, 40%, 60%, 80%, and 100% lengths and summarized the clickstream data and weekly average click volume for each segment as representative variables for the student's virtual learning environment (VLE) interaction." (p. 5)

### Train/Test Split
- **Split method:** Random split
- **Split ratio:** 80% training, 20% testing
- **Is student-level grouping used?** [UNCLEAR] - Not specified whether same student can appear in both train and test
- **Cross-validation:** No (not mentioned)
- **Quote:** "The dataset is randomly split into 80% training data and 20% testing data for experiments." (p. 9)

### Courses Used
- **Which modules?** All 7 modules (AAA, BBB, CCC, DDD, EEE, FFF, GGG)
- **Which presentations?** All 22 presentations from 2013-2014
- **How handled:** Pooled together
- **Quote:** "OULAD comprises detailed learning behavior log data of 32,593 students in seven courses during the 2013–2014 academic year" (p. 4)

---

## Feature Engineering

### VLE Features
- [x] **Temporal filtering applied?** Yes, data divided by percentage of course length
- [x] **Aggregation method:** Summarized clickstream data and weekly average click volume per segment
- [x] **Feature list provided?** Yes, 20 activity types listed (Table 2, p. 4-5)
- **Quote:** "...summarized the clickstream data and weekly average click volume for each segment as representative variables for the student's virtual learning environment (VLE) interaction." (p. 5)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Not explicitly stated whether assessments are filtered by due date relative to prediction cutoff
- [x] **Score vs submission used?** Assessment scores used
- [ ] **TMA/CMA distinction made?** Mentioned but not clear if distinction used in features
- **Quote:** "Students are evaluated on the Teacher-Marked Assessment (TMA), the Computer-Marked Assessment (CMA), and the Final Exam (Exam)" (p. 4)
- **Quote:** "Student assessment variables matrix, which has shape N x T x 3" (p. 9, Algorithm 1) - suggests 3 assessment-related features per timestep

### Demographic Features
- [x] **Which fields used?** 10 demographic features: code_module, code_presentation, gender, region, highest_education, imd_band, age_band, num_of_prev_attempts, studied_credits, disability (Table 3, p. 5)
- [x] **final_result excluded from features?** Yes, final_result is the target variable (not in feature list)
- **Quote:** "Demographics data matrix, N x T x 10" (p. 9, Algorithm 1)

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - Not explicitly mentioned; Table 3 lists student demographics but does not include unregistration_date
- [ ] **date_registration used?** [UNCLEAR] - Not explicitly mentioned in feature list
- **Quote:** "student information and student registration information is called demographic information" (p. 4) - but specific fields used are listed in Table 3 without registration dates

---

## Data Leakage Assessment

### Identified Leakage Risks

| Risk | Severity | Evidence |
|------|----------|----------|
| Student overlap in train/test | Medium-High | "randomly split into 80% training data and 20% testing data" (p. 9) - no mention of student-level grouping |
| Assessment score temporal filtering unclear | Medium | Assessment variables used but no explicit statement that only assessments before cutoff are included |
| Potential future VLE data leakage | Low | VLE data appears to be filtered by time percentage, but exact implementation unclear |

### Unclear/Missing Information
- [ ] Whether train/test split is at student level or record level
- [ ] Whether assessment scores are filtered by due date relative to prediction cutoff
- [ ] Whether unregistration_date is used (would be direct leakage)
- [ ] Exact preprocessing steps for assessment score features
- [ ] How missing data is handled

### Overall Leakage Risk Rating
**[x] Medium** - Some ambiguity, minor concerns

**Rationale:** The paper does not explicitly confirm student-level grouping for train/test split (potential student overlap). Assessment score temporal filtering is not clearly described. However, VLE data appears to be properly filtered by course time percentage, and the feature list does not obviously include target-leaking variables.

---

## Reproducibility

- [ ] Code available? Not mentioned
- [ ] Preprocessing steps detailed enough to replicate? Partially - general approach described but specific details missing
- [x] Exact features listed? Yes (20 VLE types, 10 demographics, 3 assessment variables)
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics

**Multi-classification (4 classes):**
| Model | Accuracy | F1 (Weighted) | Precision (Weighted) | Recall (Weighted) |
|-------|----------|---------------|---------------------|-------------------|
| MTAPSP (Proposed) | 74% | 73% | 73% | 74% |
| RF | 72% | 71% | 71% | 72% |
| DFFNN | 71% | 70% | 70% | 71% |
| SEPN | 70% | 65% | 66% | 70% |
| NB | 50% | 52% | 55% | 50% |

**Binary Classification (100% course length):**
| Model | Task | Accuracy | F1 |
|-------|------|----------|-----|
| MTAPSP (daily) | WF-PD | 94.63% | 94.63% |
| MTAPSP (daily) | F-PD | 92.71% | 92.55% |
| MTAPSP (daily) | W-PD | 99.08% | 99.08% |
| TEnc (daily) | WF-PD | 93.42% | 93.01% |
| TEnc (daily) | F-PD | 91.85% | 86.22% |
| TEnc (daily) | W-PD | 98.02% | 96.88% |

**Early Prediction (20% course length):**
| Model | Task | Accuracy | F1 |
|-------|------|----------|-----|
| MTAPSP (daily) | WF-PD | 91.79% | 91.80% |
| MTAPSP (daily) | F-PD | 91.38% | 91.18% |
| MTAPSP (daily) | W-PD | 95.73% | 95.71% |
| TEnc (daily) | WF-PD | 75.41% | 71.50% |
| TEnc (daily) | F-PD | 77.80% | 52.50% |
| TEnc (daily) | W-PD | 83.17% | 68.03% |

### Experimental Conditions
- **Prediction task:** Multi-classification (4 classes) and Binary (3 different binary tasks)
- **Evaluation point:** 20%, 40%, 60%, 80%, 100% of course length (270 days standardized)
- **Class balance:** Not explicitly reported
- **Metrics on which split?** Test set (20% holdout)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Three binary tasks defined:
  - WF-PD: (Distinction + Pass) vs (Fail + Withdrawn)
  - F-PD: (Distinction + Pass) vs Fail (Withdrawn excluded)
  - W-PD: (Distinction + Pass) vs Withdrawn (Fail excluded)
- **Withdrawn students:** Included in multi-class as separate class; varies by binary task
- **Distinction students:** Separate class in multi-class; merged with Pass in binary tasks
- **Sample size after exclusions:** 32,593 students total; varies by binary task (some exclude Fail or Withdrawn)
- **Quote:** "The WF-PD task, which categorizes 'Distinction' and 'Pass' as one category and 'Fail' and 'Withdrawn' as another... The F-PD task, which identifies students at risk of 'Fail' by placing 'Fail' in a separate category and 'Distinction' and 'Pass' in the same category, excluding dropouts... The W-PD task, with 'Withdrawn' in a separate category and 'Distinction' and 'Pass' combined in one category, excluding 'Fail' students." (p. 11)

### Baseline Comparisons
- **Which baselines used?** RF, NB, DFFNN, SEPN, TEnc
- **Are baselines properly tuned?** [UNCLEAR] - Hyperparameters for baselines not specified
- **Source of baseline results:** Re-implemented (implied, not explicitly stated)

### Results Plausibility Flags
- [x] **Accuracy > 95%** on early prediction? YES - W-PD task at 20% achieves 95.73% accuracy (suspicious for early prediction)
- [x] **Large gap vs baselines** without clear methodological advantage? YES - At 20%, MTAPSP achieves 91.79% vs TEnc 75.41% on WF-PD (16+ point gap)
- [ ] **Perfect or near-perfect metrics** on any class? No
- [x] **Results inconsistent** with leakage risk level? POSSIBLY - Very high early prediction accuracy (~92%) with only 20% of course data is unusual

---

## Key Quotes (Verbatim)

> "The dataset is randomly split into 80% training data and 20% testing data for experiments." (p. 9)

> "To verify the early prediction ability of the model, this paper divided the data by course time length into five segments of 20%, 40%, 60%, 80%, and 100% lengths and summarized the clickstream data and weekly average click volume for each segment" (p. 5)

> "First, samples with incorrect date fields were removed; then all course lengths were standardized to 270 days." (p. 5)

> "the clickstream data, assessment scores, and coded demographic data were concatenated to form the training data for the model." (p. 5)

> "In experiments on the Open University Learning Analytics Dataset (OULAD), the model achieved 74% accuracy and 73% F1 scores in a four-category prediction task and was able to achieve 99.08% accuracy and 99.08% F1 scores in an early risk prediction task." (p. 1, Abstract)

---

## Notes

1. **Suspiciously high early prediction performance:** The model achieves 91-92% accuracy at just 20% of course length on WF-PD and F-PD tasks. This is substantially higher than typical results reported in OULAD literature for early prediction and raises concerns about potential data leakage.

2. **Student overlap concern:** The paper uses random 80/20 split without mentioning student-level grouping. If the same student appears in both train and test sets (e.g., across different course presentations), this would inflate performance metrics.

3. **Assessment score handling unclear:** The paper mentions using assessment scores but does not explicitly state whether scores from assessments due after the prediction cutoff are excluded. This is a critical detail for preventing temporal leakage.

4. **W-PD task near-perfect performance:** Achieving 99.08% accuracy on withdrawn prediction at 100% course length and 95.73% at 20% is suspiciously high. Withdrawn students may have distinctive patterns (e.g., zero activity after withdrawal), but this should be explicitly addressed.

5. **Comparison with reference baseline:** The reported 74% accuracy and 73% F1 for 4-class classification is close to our reference baseline (~72-74% at week 38), suggesting reasonable multiclass results. However, the binary early prediction results are substantially higher than expected.

6. **Binary task definitions differ from standard:** The paper defines three different binary tasks with different class exclusions, making direct comparison to other papers difficult. The exclusion of Withdrawn from F-PD and Fail from W-PD may inflate results compared to papers that include all students.

7. **No cross-validation:** Using a single 80/20 split without cross-validation limits confidence in result stability.