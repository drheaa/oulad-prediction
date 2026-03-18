# OULAD Audit: Transformer Encoder Model for Sequential Prediction of Student Performance Based on their Log Activities

## Metadata
- **Authors:** Sri Suning Kusumawardani, Syukron Abu Ishaq Alfarozi
- **Year:** 2023
- **Venue:** IEEE Access
- **Task:** Binary Classification (sequential prediction)
- **Prediction Target:** At-risk students (three binary tasks: W vs PD, F vs PD, WF vs PD)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** Sequential prediction at each day or week throughout the course
- **Is cutoff clearly defined?** Yes - results reported at 20%, 40%, 60%, 80%, 100% of course duration
- **Quote:** "The tasks were predicting at-risk students on each day or week, given all of the pass activities." (p. 2)

### Train/Test Split
- **Split method:** Stratified shuffle (random)
- **Split ratio:** 70:30 train:test, then 80:20 train:validation from training set
- **Is student-level grouping used?** [UNCLEAR] - Paper uses "stratified shuffle method" which suggests random split without student grouping
- **Cross-validation:** No (single train/val/test split)
- **Quote:** "the dataset was divided into two sets of data with a ratio of 7:3 using the stratified shuffle method, so we had a proportional sample ratio for each class." (p. 6)

### Courses Used
- **Which modules?** All 7 (AAA through GGG)
- **Which presentations?** All available (22 total presentations)
- **How handled:** Pooled together into single dataset
- **Quote:** "N = 29278 is the number of students" (p. 5)

---

## Feature Engineering

### VLE Features
- [x] **Temporal filtering applied?** Model uses causal masking to prevent seeing future activities
- [x] **Aggregation method:** Daily or weekly aggregation (sum of clicks per activity type)
- [x] **Feature list provided?** Yes - 20 VLE activity types, 4 features per type (is_banked, score, weight, sum_click)
- **Quote:** "we rearranged the table so that it can be formed as a multidimensional array with size (N, D, T, F) where N = 29278 is the number of students, D = 270 is the maximum number of days for each module, T = 23 is the number of activity type, and F = 4 is the number of features." (p. 5)

### Assessment Features
- [x] **Only past assessments used?** Uses date_submitted as timestamp, model masking prevents future
- [x] **Score vs submission used?** Both - score and weight combined as weight*score
- [x] **TMA/CMA distinction made?** Yes, assessment_type used as activity_type
- **Quote:** "the value of the weight attribute had been modified, such as weight = weight x score. We considered this modification due to the use of aggregate features." (p. 4)

### Demographic Features
- [x] **Which fields used?** None (intentionally excluded)
- [x] **final_result excluded from features?** Yes - only used as target label
- **Quote:** "most of these features were not used to minimize the bias related to demographic information" (p. 4)

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - Not explicitly mentioned as feature
- [ ] **date_registration used?** [UNCLEAR] - Not explicitly mentioned
- **Quote:** "we focused on the student interaction activity feature only, where student performance is predicted purely based on their interaction with the learning system." (p. 2)

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| Student overlap in train/test | Low-Medium | "stratified shuffle method" suggests random split; same student in multiple courses could appear in both sets (p. 6) |
| Temporal handling via model masking only | Low | Relies on attention masking rather than preprocessing cutoff, but masking is correctly implemented (p. 6) |
| Assessment submission dates | Low | Uses date_submitted which is actual submission, not due date - may include late submissions but this is reasonable |

### Unclear/Missing Information
- [ ] Whether same student appearing in multiple module presentations is handled
- [ ] Exact features from studentRegistration table
- [ ] Whether unregistration_date excluded from features

### Overall Leakage Risk Rating
**[x] Medium** - Some ambiguity, minor concerns
- Temporal handling is done correctly via model masking
- Student-level grouping across courses not addressed
- No obvious target leakage from demographic/registration features

---

## Reproducibility

- [x] Code available? Yes - mentioned "available in our repository" (p. 5)
- [x] Preprocessing steps detailed enough to replicate? Yes
- [x] Exact features listed? Yes (23 activity types x 4 features)
- [ ] Random seeds specified? Not mentioned

---

## Reported Results

### Performance Metrics (Weekly models, best configuration)

**W-PD Task (Withdrawn vs Pass-Distinction):**
| Model | Stage | Accuracy | F1 |
|-------|-------|----------|-----|
| Transformer Encoder | 20% | 83.79% | 70.63% |
| Transformer Encoder | 40% | 91.01% | 84.79% |
| Transformer Encoder | 60% | 95.51% | 92.61% |
| Transformer Encoder | 80% | 97.22% | 95.58% |
| Transformer Encoder | 100% | 98.14% | 97.10% |
| LSTM Baseline | 20% | 79.59% | 59.18% |
| LSTM Baseline | 100% | 98.46% | 97.61% |

**WF-PD Task (Withdrawn+Fail vs Pass-Distinction):**
| Model | Stage | Accuracy | F1 |
|-------|-------|----------|-----|
| Transformer Encoder | 20% | 76.76% | 73.37% |
| Transformer Encoder | 40% | 83.93% | 81.87% |
| Transformer Encoder | 60% | 88.96% | 87.62% |
| Transformer Encoder | 80% | 91.81% | 91.10% |
| Transformer Encoder | 100% | 93.57% | 93.21% |

**F-PD Task (Fail vs Pass-Distinction):**
| Model | Stage | Accuracy | F1 |
|-------|-------|----------|-----|
| Transformer Encoder | 20% | 78.53% | 55.68% |
| Transformer Encoder | 100% | 91.75% | 86.27% |

### Experimental Conditions
- **Prediction task:** Binary at-risk prediction (three variants)
- **Evaluation point:** Sequential at 20%/40%/60%/80%/100% of course
- **Class balance:** Reported (Table 2: W=7188, F=6706, P=12360, D=3024)
- **Metrics on which split?** Test set (30% of data)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Three different binary formulations:
  - W-PD: Withdrawn (7188) vs Pass+Distinction (15384) - excludes Fail
  - F-PD: Fail (6706) vs Pass+Distinction (15384) - excludes Withdrawn
  - WF-PD: Withdrawn+Fail (13894) vs Pass+Distinction (15384) - all students
- **Withdrawn students:** Either positive class (W-PD, WF-PD) or excluded (F-PD)
- **Distinction students:** Merged with Pass in all tasks
- **Sample size after exclusions:**
  - W-PD: 22,572
  - F-PD: 22,090
  - WF-PD: 29,278
- **Quote:** "Withdrawn-fail (WF) versus pass-distinction (PD), WF-PD task. This task indicates whether the student passed the course (PD) or not (WF)." (p. 7)

### Baseline Comparisons
- **Which baselines used?** LSTM
- **Are baselines properly tuned?** Yes - same training scheme applied
- **Source of baseline results:** Re-implemented by authors

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? No - early (20%) shows 77-84%
- [ ] **Large gap vs baselines** without clear methodological advantage? No - Transformer ~2-3% better, reasonable
- [ ] **Perfect or near-perfect metrics** on any class? Near-perfect at end of course (98%) but this includes all data
- [x] **Results inconsistent** with leakage risk level? No - results appear consistent with methodology

---

## Key Quotes (Verbatim)
> "the dataset was divided into two sets of data with a ratio of 7:3 using the stratified shuffle method" (p. 6)

> "we focused on the student interaction activity feature only, where student performance is predicted purely based on their interaction with the learning system." (p. 2)

> "the upper triangular matrix masking M was used to prevent the current position to see the future activities" (p. 6)

> "most of these features were not used to minimize the bias related to demographic information" (p. 4)

---

## Notes
- Paper focuses on comparing Transformer Encoder vs LSTM for sequential prediction
- Three different binary task formulations allow comparison across different definitions
- Ablation studies on positional encoding, aggregation methods, and weighted loss
- Found that positional encoding hurts performance (unusual finding)
- W-PD task shows highest accuracy likely because withdrawn students have distinct activity patterns (no activity after dropping)
- Results appear reasonable and methodology is well-documented
- Main uncertainty is whether students appearing in multiple course presentations could be in both train and test sets
