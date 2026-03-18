# OULAD Audit: A novel methodology using RNN+LSTM+ML for predicting student's academic performance

## Metadata
- **Authors:** Ashima Kukkar, Rajni Mohana, Aman Sharma, Anand Nayyar
- **Year:** 2024 (Published online: 6 January 2024)
- **Venue:** Education and Information Technologies (Springer)
- **Task:** Classification
- **Prediction Target:** Pass/Fail (Binary)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** Week-by-week predictions from week 5 to week 39
- **Is cutoff clearly defined?** Partially - uses data "before the nth week's deadlines"
- **Quote:** "The system utilises academic, demographics, and VLE data collected before the nth week's deadlines to evaluate the data before the nth week. Figure 11 illustrates the process of predicting utilising the test data spanning from 5 to 39 weeks." (p. 31/14395)

### Train/Test Split
- **Split method:** Temporal by course presentation (train on earlier presentations, test on later)
- **Split ratio:** 70:30 for general experiments; 80:20 for week-by-week experiments
- **Is student-level grouping used?** [UNCLEAR] - Not explicitly discussed
- **Cross-validation:** No - uses temporal train/test split by course presentation
- **Quote:** "In this paper, the student academic dataset is partitioned into separate sets of testing and training data with the ratio of 30:70 using the Sklearntrain_test_split library of Python" (p. 13/14377)
- **Quote (temporal split):** Table 4 shows training on e.g., "2013O" and testing on "2014F" for various modules (p. 32/14396)

### Courses Used
- **Which modules?** All 7 modules (AAA, BBB, CCC, DDD, EEE, FFF, GGG)
- **Which presentations?** 2013F, 2013O, 2014F, 2014O (varies by module)
- **How handled:** Pooled - trained iteratively on previous course presentations to predict current course
- **Quote:** "The objective of this study is to utilize historical data from previous courses to predict the academic performance of students in the present course. This procedure is carried out for each course, taking into account variations in course assessments and duration throughout different semesters." (p. 14/14378)

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** Partially described - VLE data is "grouped by week wise manner"
- [x] **Aggregation method:** Weekly aggregation - "total number of clicks for every category of VLE activity in a given week"
- [ ] **Feature list provided?** General categories mentioned (VLE-ID, DATE, SUM-CLICK, ACTIVITY-TYPE, WEEK-FROM, WEEK-TO) but exact engineered features not detailed
- **Quote:** "The VLE data is grouped by week wise manner, which means the total number of clicks for every category of VLE activity in a given week. Students who did not use the VLE for several weeks will receive a zero score and their interaction data will be updated for missing weeks." (p. 13-14/14377-14378)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Not explicitly stated how assessment temporal filtering is done
- [x] **Score vs submission used?** Score used; un-submitted assessments assigned zero
- [ ] **TMA/CMA distinction made?** Assessment type mentioned but distinction not discussed
- **Quote:** "Each student's un-submitted assessment is also entered to the evaluation chart and zero score is assigned if the number and type of assessments for each course are fixed." (p. 13/14377)

### Demographic Features
- [x] **Which fields used?** CODE-MODULE, CODE-PRESENTATION, STUDENT-ID, GENDER, REGION, HIGHEST-EDUCATION, IMD-BAND, AGE, NUM-PREV-ATTEM, STUDENT-CREDIT, DISABILITY, FINAL-RESULT, REGISTRATION-DATE, UNREGISTRATION-DATE (Table 1, p. 11-12/14375-14376)
- [ ] **final_result excluded from features?** FINAL-RESULT is listed as an attribute in Table 1 but is the target variable - unclear if properly excluded
- **Quote:** Table 1 lists "FINAL-RESULT" with meaning "Outcome of module presentation" under Demographic data type (p. 11/14375)

### Registration Features
- [x] **unregistration_date used?** Listed as a feature in Table 1 - **POTENTIAL LEAKAGE**
- [x] **date_registration used?** Listed as a feature in Table 1
- **Quote:** Table 1 includes "UNREGISTRATION-DATE" meaning "Module un-registration date" and "REGISTRATION-DATE" meaning "Module registration date" (p. 11/14375)

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| UNREGISTRATION_DATE used as feature | **High** | Table 1 lists UNREGISTRATION-DATE as a demographic feature (p. 11/14375). This reveals future dropout information. |
| FINAL_RESULT listed in feature table | **High** | Table 1 lists FINAL-RESULT under demographic attributes. If used as feature, this is target leakage. (p. 11/14375) |
| Unclear temporal filtering for assessments | **Medium** | Paper does not specify if assessment scores are filtered by due_date < prediction point |
| Withdrawn students excluded | **Medium** | "The labels 'distinction' and 'pass' were combined into 'pass' labels, while the occurrences of 'withdrawal' were excluded." (p. 14/14378) - reduces difficulty of prediction task |
| Self-created emotional dataset | **Medium** | OULADE dataset includes self-generated emotional features from "local survey conducted in schools" - unclear how this relates to OULAD temporal structure (p. 13/14377) |
| Random split mentioned | **Medium** | Uses sklearn train_test_split which may cause student overlap if same student in multiple presentations |

### Unclear/Missing Information
- [x] Whether student-level grouping prevents same student appearing in train and test
- [x] Exact temporal cutoff implementation for features (assessment due dates, VLE interactions)
- [x] How emotional dataset (OULADE) was temporally aligned with OULAD
- [x] Whether FINAL_RESULT is actually used as a feature or just listed in table
- [x] Sample sizes after exclusions for each experiment

### Overall Leakage Risk Rating
**[x] High** - Likely leakage, results may be inflated

**Justification:** The inclusion of UNREGISTRATION_DATE as a feature is a critical leakage issue - this date reveals when students dropped out, which is directly predictive of failure. Combined with the lack of clarity on temporal filtering for assessments and the exclusion of withdrawn students (making the task easier), the reported 97% accuracy is highly suspicious.

---

## Reproducibility

- [ ] Code available? Not mentioned
- [ ] Preprocessing steps detailed enough to replicate? Partially - general approach described but specific implementation unclear
- [ ] Exact features listed? No - general categories but not exact engineered features
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| RNN+LSTM+RF (Proposed) | 96.78% | - | 92.89% | 90.86% | 95.00% | - |
| RNN+LSTM+SVM | 90.67% | - | 87.66% | 84.56% | 90.99% | - |
| RNN+LSTM+NB | 86.45% | - | 82.34% | 88.90% | 76.68% | - |
| RNN+LSTM+DT | 84.42% | - | 78.66% | 82.16% | 75.45% | - |
| Vanilla-RNN+RF | - | - | 84.56% | 88.90% | 80.62% | - |
| CNN+RF | - | - | 72.44% | 68.78% | 76.51% | - |
| ANN+RF | - | - | 65.34% | 62.00% | 69.06% | - |
| Bi-LSTM+RF | - | - | 79.56% | 82.31% | 76.99% | - |
| GRU+RF | - | - | 82.99% | 85.12% | 80.96% | - |

### Experimental Conditions
- **Prediction task:** Binary pass/fail classification
- **Evaluation point:** Week 5 to Week 39 (incremental predictions)
- **Class balance:** Not explicitly reported
- **Metrics on which split?** Test set (30% for general; 20% for week-by-week)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Pass vs Fail
- **Withdrawn students:** Excluded from analysis
- **Distinction students:** Merged with Pass
- **Sample size after exclusions:** [UNCLEAR] - Original OULAD has 32,593 students mentioned
- **Quote:** "The labels 'distinction' and 'pass' were combined into 'pass' labels, while the occurrences of 'withdrawal' were excluded." (p. 14/14378)

### Results Plausibility Flags
- [x] **Accuracy > 95%** on early prediction? Yes - 96.78% reported, and ~52% at week 5 rising to 94% at week 39
- [x] **Large gap vs baselines** without clear methodological advantage? Yes - 6+ percentage points over next best method
- [ ] **Perfect or near-perfect metrics** on any class? Not reported per-class

---

## Key Quotes (Verbatim)

> "The proposed system with RNN+LSTM+RF techniques gained approximately 97% accuracy that is comparatively higher than RNN+LSTM+SVM, RNN+LSTM+NB and RNN+LSTM+DT i.e., 90.67%, 86.45% & 84.42% respectively." (p. 1/14365, Abstract)

> "The labels 'distinction' and 'pass' were combined into 'pass' labels, while the occurrences of 'withdrawal' were excluded." (p. 14/14378)

> "In this paper, a new dataset called OULADE is created. It contains both OULAD data and features that we propose, such as mental tension, preparation time, and Emotional Wellbeing, which are derived from a local survey conducted in schools." (p. 13/14377)

> "The VLE data is grouped by week wise manner, which means the total number of clicks for every category of VLE activity in a given week." (p. 13-14/14377-14378)

> "The dataset is separated into 20 percent for testing and 80 percent for training." (p. 31/14395, for week-by-week experiment)

> "At the 39-week, the RNN+LSTM+RF-based system gained average prediction accuracy of almost 94% percent." (p. 32-33/14396-14397)

---

## Notes

1. **Critical Issue - UNREGISTRATION_DATE:** The paper lists UNREGISTRATION_DATE as a demographic feature (Table 1). This is a severe data leakage issue as this date directly reveals when a student withdrew from the course, making it trivially predictive of the final outcome.

2. **Self-created Emotional Dataset:** The paper creates "OULADE" by combining OULAD with self-generated emotional data from a "local survey conducted in schools." This is problematic because:
   - The survey methodology is not detailed
   - How it maps to OULAD students is unclear
   - Temporal alignment is not explained

3. **Withdrawn Students Excluded:** By excluding withdrawn students, the paper artificially simplifies the prediction task. In practice, predicting dropouts is often the most important use case for early warning systems.

4. **Inconsistent Split Ratios:** The paper mentions both 70:30 and 80:20 splits in different sections, creating confusion about exact methodology.

5. **No Per-Class Metrics:** Despite having imbalanced classes (typical in OULAD), the paper does not report class-specific precision/recall, making it impossible to assess if the model simply predicts the majority class.

6. **Comparison with Prior Work:** The 97% accuracy claim is substantially higher than most published OULAD results, which typically achieve 70-85% accuracy with proper methodology. This discrepancy suggests methodological issues.

7. **Week-by-week Results:** Figure 11 shows accuracy rising from ~52% at week 5 to ~94% at week 39. The early-week performance is more reasonable, but the late-week performance is suspiciously high.
