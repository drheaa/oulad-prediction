# OULAD Audit: Utilizing random forest algorithm for early detection of academic underperformance in open learning environments

## Metadata
- **Authors:** Shikah Abdullah Albriki Balabied and Hala F. Eid
- **Year:** 2023
- **Venue:** PeerJ Computer Science
- **Task:** Classification
- **Prediction Target:** At-risk students (Pass/Fail binary classification)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** [UNCLEAR] - The paper mentions "early prediction" and "early detection" but does not specify a concrete prediction point (e.g., Week X, % through course)
- **Is cutoff clearly defined?** No
- **Quote:** "The purpose of this study is to predict student performance early on in order to prevent dropouts and improve the online learning experience through timely interventions and support." (p. 12) - No specific temporal cutoff is defined.

### Train/Test Split
- **Split method:** Random (implied, no explicit mention of temporal or student-level grouping)
- **Split ratio:** 80% training / 20% testing
- **Is student-level grouping used?** [UNCLEAR] - Not explicitly mentioned
- **Cross-validation:** No (single train/test split)
- **Quote:** "The dataset was divided into training and testing sets, with 80% of the data allocated for training and 20% for testing." (p. 10)

### Courses Used
- **Which modules?** All 7 (AAA, BBB, CCC, DDD, EEE, FFF, GGG)
- **Which presentations?** [UNCLEAR] - Paper mentions data from 22 modules but does not specify which presentations
- **How handled:** Pooled (all data merged together)
- **Quote:** "The dataset includes seven modules named AAA, BBB, CCC, DDD, EEE, FFF, and GGG, and the courses were offered in February and October, represented by B and J respectively." (p. 4)

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** [UNCLEAR] - No mention of filtering VLE interactions by any temporal cutoff
- [ ] **Aggregation method:** Number of clicks (total counts), clicks before/after course start
- [ ] **Feature list provided?** Partial - mentions "number of clicks" and "clicks before course starts"
- **Quote:** "The number of clicks made before the course starts could be a significant factor in predicting a student's performance. As a result, we will calculate the number of clicks that each student made both before and after the course started." (p. 7)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - No temporal filtering mentioned
- [ ] **Score vs submission used?** Both - scores and late submission indicator used
- [ ] **TMA/CMA distinction made?** Yes - paper distinguishes TMA, CMA, and Exam types
- **Quote:** "One of the indicators utilized for identifying student failure is determining if students submit assessments on time or late. There are three types of assessments include Tutor Marked Assessment (TMA), Computer Marked Assessment (CMA), and Exams." (p. 6-7)

### Demographic Features
- [ ] **Which fields used?** Age band, highest education, studied credits, imd_band (Index of Multiple Deprivation)
- [ ] **final_result excluded from features?** [UNCLEAR] - Not explicitly stated whether final_result was excluded during feature preparation
- **Quote:** "After analyzing data on individuals who have earned credits, it was discovered that those with a lower number of credits have a greater probability of passing..." (p. 9); "Figure 6 displays the connection between age and result category." (p. 9); "Based on Fig. 7, it is apparent that individuals with no formal education or education lower than level education have higher rates of failure and withdrawal" (p. 9)

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - The studentRegistration table is mentioned as being merged but no explicit statement about whether unregistration_date was used as a feature
- [ ] **date_registration used?** [UNCLEAR]
- **Quote:** "The 'studentRegistration' relation records the registration and unregistration dates of a course presentation." (p. 4)

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| No temporal cutoff for VLE features | High | Paper calculates total clicks without specifying prediction point - may include future data |
| No temporal cutoff for assessment features | High | Late submission analysis uses all assessments without temporal filtering |
| Possible use of unregistration_date | Medium | studentRegistration table merged with data; unregistration_date is a known leakage source if used |
| Random split without student grouping | Medium | "80% of the data allocated for training and 20% for testing" (p. 10) - no mention of student-level split |
| final_result potentially accessible | Medium | Not explicitly stated that final_result was excluded from features |

### Unclear/Missing Information
- [x] Specific prediction point/cutoff week not defined
- [x] Whether VLE interactions were filtered by time
- [x] Whether assessment scores were filtered by due_date
- [x] Whether student-level grouping was used in train/test split
- [x] Whether unregistration_date was used as a feature
- [x] Whether final_result was properly excluded from feature set
- [x] Exact list of features used in the model

### Overall Leakage Risk Rating
**[x] High** - Likely leakage, results may be inflated

**Rationale:** The paper does not specify any temporal cutoff for prediction, does not describe filtering VLE or assessment data by time, and uses a simple random train/test split without mentioning student-level grouping. The methodology describes merging multiple tables including studentRegistration (which contains unregistration_date) without clarifying what features were ultimately used. The lack of a defined prediction point makes it impossible to determine if future information was excluded.

---

## Reproducibility

- [ ] Code available? No (not mentioned, though raw data supplemental file referenced)
- [ ] Preprocessing steps detailed enough to replicate? No - missing temporal filtering details
- [ ] Exact features listed? No - only general categories described
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| Random Forest (Class 0) | - | - | 0.90 | 0.85 | 0.95 | Support: 3,077 |
| Random Forest (Class 1) | - | - | 0.90 | 0.95 | 0.85 | Support: 3,442 |
| Random Forest (Overall) | 0.90 | - | 0.90 (macro/weighted avg) | 0.90 | 0.90 | Total Support: 6,519 |

### Experimental Conditions
- **Prediction task:** Binary classification (at-risk vs not at-risk / Pass vs Fail)
- **Evaluation point:** [UNCLEAR] - No specific evaluation point defined
- **Class balance:** Relatively balanced - Class 0: 3,077 (47.2%), Class 1: 3,442 (52.8%)
- **Metrics on which split?** Test set (20% of data)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Pass (including Distinction) vs Fail (including Withdrawn) - implied but not explicitly stated
- **Withdrawn students:** [UNCLEAR] - Analysis shows 4 categories (Distinction, Pass, Fail, Withdrawn) but final model is binary
- **Distinction students:** [UNCLEAR] - Likely merged with Pass based on binary classification
- **Sample size after exclusions:** N=32,593 students total in dataset; test set N=6,519
- **Quote:** "It includes demographic information on 32,593 students in addition to their assessment results and interactions with the virtual learning environment (VLE)" (p. 4); "The proposed approach classifies them as a group due to the binary nature of the problem." (p. 12)

### Results Plausibility Flags
- [x] **Accuracy > 95%** on early prediction? No - 90% accuracy reported
- [ ] **Large gap vs baselines** without clear methodological advantage? No baselines compared in this paper
- [ ] **Perfect or near-perfect metrics** on any class? No - metrics range from 0.85-0.95

**Note:** While 90% accuracy is not implausibly high on its own, the lack of a defined prediction point raises questions. If all course data (including end-of-course assessments and VLE interactions) was used, the task becomes much easier and results are not comparable to true early prediction studies.

---

## Key Quotes (Verbatim)

> "The dataset was divided into training and testing sets, with 80% of the data allocated for training and 20% for testing." (p. 10)

> "The purpose of this study is to predict student performance early on in order to prevent dropouts and improve the online learning experience through timely interventions and support." (p. 12)

> "Early performance is evaluated based on two criteria: academic performance, which is measured by student scores, and academic engagement, which is measured by the frequency of clicks on course content." (p. 12)

> "The number of clicks made before the course starts could be a significant factor in predicting a student's performance. As a result, we will calculate the number of clicks that each student made both before and after the course started." (p. 7)

> "The proposed approach classifies them as a group due to the binary nature of the problem. This means that the model treats all students who are at risk of failure as a single group" (p. 12)

> "The model may have been trained on a particular dataset i.e., OULAD, and its accuracy may not generalize well to other contexts or populations." (p. 13)

---

## Notes

1. **Major methodological gap:** The paper claims to do "early prediction" but never defines what "early" means in terms of a specific time point during the course. This is a critical omission that makes it impossible to compare results with other OULAD studies.

2. **Feature engineering unclear:** While the paper describes various exploratory analyses (clicks vs performance, age vs outcome, education level vs outcome), it does not clearly specify which features were ultimately used in the random forest model.

3. **No baseline comparisons:** The paper does not compare its random forest approach against any baseline methods or prior OULAD studies, making it difficult to contextualize the 90% accuracy result.

4. **Hyperparameter tuning mentioned but not detailed:** The paper mentions using "grid search or random search" for hyperparameter tuning but does not provide the final hyperparameters used.

5. **Binary classification from multi-class data:** The original OULAD data has 4 outcome classes (Distinction, Pass, Fail, Withdrawn). The paper uses binary classification but does not explicitly state how the 4 classes were mapped to 2.

6. **Potential for severe data leakage:** Without temporal filtering, the model may have access to:
   - VLE interactions from the entire course
   - Assessment scores from all assessments including final exams
   - Late submission patterns for all assessments
   - Potentially unregistration_date (which directly reveals withdrawal)

7. **Sample size discrepancy:** The paper mentions 32,593 students but the test set has 6,519 samples. If 20% test split, this implies ~32,595 total samples, which aligns. However, it's unclear if these are student-course registrations or unique students.
