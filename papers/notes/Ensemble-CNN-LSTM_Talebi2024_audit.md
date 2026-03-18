# OULAD Audit: Ensemble models based on CNN and LSTM for dropout prediction in MOOC

**NOTE: This paper uses the KDD Cup 2015 dataset (XuetangX), NOT the OULAD dataset.**

## Metadata
- **Authors:** Kowsar Talebi, Zeinab Torabi, Negin Daneshpour
- **Year:** 2024 (Available online 12 August 2023)
- **Venue:** Expert Systems With Applications 235 (2024) 121187
- **Task:** Classification (Binary)
- **Prediction Target:** Dropout (binary: 0 = active, 1 = dropped out)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** Week 1 through Week 5 (end of each week)
- **Is cutoff clearly defined?** Yes
- **Quote:** "In this research, students' behaviors have been studied in five consecutive weeks. According to the definition provided in (Zheng et al., 2020); If a student does not show any behavior for ten consecutive days, he or she is considered to have dropped out." (p. 4)

### Train/Test Split
- **Split method:** Random split with fixed random state
- **Split ratio:** 80% train / 20% test
- **Is student-level grouping used?** [UNCLEAR] - No explicit mention of student-level grouping
- **Cross-validation:** Yes, 10-fold
- **Quote:** "Finally, 80% of input data is considered as train data and 20% as test data." (p. 7) and "This selection is done with setting random_state equals to 42. We use 10-fold cross validation to compare the results." (p. 9)

### Courses Used
- **Which modules?** All 39 courses from KDD Cup 2015 (XuetangX platform)
- **Which presentations?** Data collected over 30 days
- **How handled:** Separate models per course, then results averaged
- **Quote:** "KDD Cup 2015 dataset includes 39 courses, 79186 students and 120542 registered students. 8,157,277 records have been collected in this dataset during thirty days." (p. 7)

---

## Feature Engineering

### VLE Features (Behavioral Log Features)
- [x] **Temporal filtering applied?** Yes, data structured by day and week
- [x] **Aggregation method:** Count per day, organized into matrices
- [x] **Feature list provided?** Yes - 7 behavioral event types
- **Quote:** "Navigate, access, problem, discussion, page close, video, and wiki are the only events used for prediction to improve accuracy." (p. 7)

### Input Data Structure
- **Quote:** "For each student, a matrix is made in the form of Equation (10)... In this matrix, t represents the days of the period, which starts from the first day of the period and continues until the thirtieth day. Xi_t represents the number of behaviors of type i on day t by this id." (p. 7)

### Assessment Features
- [ ] **Only past assessments used?** N/A - No assessment scores used
- [ ] **Score vs submission used?** N/A
- [ ] **TMA/CMA distinction made?** N/A
- **Quote:** N/A - This study uses only behavioral clickstream data, not assessment data

### Demographic Features
- [ ] **Which fields used?** None - only behavioral data used
- [ ] **final_result excluded from features?** N/A
- **Quote:** N/A - Demographics not mentioned as features

### Registration Features
- [ ] **unregistration_date used?** No
- [ ] **date_registration used?** No
- **Quote:** N/A - Registration dates not used as features

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| Random split may leak student patterns | Medium | "80% of input data is considered as train data and 20% as test data" with random_state=42 (p. 7, 9) - no mention of student-level grouping |
| Label definition based on future behavior | Low | Dropout defined as "no behavior for ten consecutive days" which is computed post-hoc (p. 4) |

### Unclear/Missing Information
- [x] Whether train/test split respects student boundaries (same student could appear in both splits across different enrollments)
- [x] How the 10-day "no behavior" window is computed relative to prediction point
- [x] Whether courses with different durations were normalized

### Overall Leakage Risk Rating
**[x] Medium** - Some ambiguity, minor concerns

The paper uses temporal prediction (week-by-week) which is appropriate, but the random train/test split without explicit student-level grouping could cause mild leakage. The dropout label definition is reasonable but computed retrospectively.

---

## Reproducibility

- [ ] Code available? Not mentioned
- [x] Preprocessing steps detailed enough to replicate? Yes - matrix construction explained
- [x] Exact features listed? Yes - 7 event types clearly listed
- [x] Random seeds specified? Yes - random_state=42

---

## Reported Results

### Performance Metrics (All Courses Average - Week 5)
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| Bagging LSTM-LSTM | 0.94282 | - | 0.96578 | 0.94601 | 0.98668 | Best proposed |
| Bagging CNN-LSTM | 0.91513 | - | 0.94938 | 0.92302 | 0.97765 | |
| Bagging CNN-CNN | 0.90646 | - | 0.94475 | 0.91327 | 0.97888 | |
| CNN | 0.87123 | - | 0.92485 | 0.88642 | 0.96799 | Base model |
| LSTM | 0.88529 | - | 0.93322 | 0.90601 | 0.96247 | Base model |
| CNN-LSTM | 0.88744 | - | 0.93329 | 0.90378 | 0.96517 | Hybrid base |
| SVM | 0.86021 | - | 0.91703 | 0.89417 | 0.94170 | |

### Average Results Across All Weeks (Table 22, p. 12)
| Model | Avg Accuracy |
|-------|-------------|
| Bagging LSTM-LSTM | 0.91990 |
| Bagging CNN-LSTM | 0.89251 |
| Bagging CNN-CNN | 0.88339 |
| Voting CNN-LSTM | 0.86784 |
| CNN-LSTM | 0.86850 |
| LSTM | 0.86528 |
| CNN | 0.85831 |

### Experimental Conditions
- **Prediction task:** Binary dropout prediction (active vs. dropped out)
- **Evaluation point:** End of weeks 1, 2, 3, 4, and 5 (30 days total)
- **Class balance:** Not explicitly reported, but high dropout rate implied
- **Metrics on which split?** Test set (20%) with 10-fold cross-validation
- **Quote:** "The data has a high number of dropouts, so the model may overfit and label most of the data as one." (p. 8)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Active (0) vs. Dropout (1)
- **Withdrawn students:** N/A - different dataset structure
- **Distinction students:** N/A
- **Sample size after exclusions:** 120,542 registered students across 39 courses
- **Quote:** "The student is assigned a label of '0' if they are active during a specific period in the course, and '1' if they are not. The final objective is to predict the learner's label more accurately." (p. 2)

### Results Plausibility Flags
- [x] **Accuracy > 95%** on early prediction? No - Week 1 best is 88.7% (Bagging LSTM-LSTM)
- [ ] **Large gap vs baselines** without clear methodological advantage? No - improvements are incremental and explained by ensemble benefits
- [ ] **Perfect or near-perfect metrics** on any class? No

---

## Key Quotes (Verbatim)

> "If a student does not show any behavior for ten consecutive days, he or she is considered to have dropped out." (p. 4)

> "For each student, a matrix is made... In this matrix, t represents the days of the period, which starts from the first day of the period and continues until the thirtieth day. Xi_t represents the number of behaviors of type i on day t by this id." (p. 7)

> "Finally, 80% of input data is considered as train data and 20% as test data. This selection is done with setting random_state equals to 42. We use 10-fold cross validation to compare the results." (p. 7, 9)

> "The results show that Bagging LSTM-LSTM has the highest accuracy, precision, recall, and F1 score among all models. This model's average accuracy of 0.91990 in all weeks is an improvement compared to previous researches." (p. 12)

> "The experimental results on the KDD Cup 2015 dataset (representing XuetangX, a MOOC platform in China with 39 courses, 79,186 students, and 120,542 registered students, with 8,157,277 records collected over 30 days)" (p. 1)

---

## Notes

1. **Dataset Mismatch**: This paper uses KDD Cup 2015 (XuetangX), NOT OULAD. Results are NOT directly comparable to OULAD studies.

2. **Methodology Strengths**:
   - Clear temporal structure (week-by-week prediction)
   - Multiple ensemble approaches compared systematically
   - Comprehensive comparison across all 39 courses
   - Results grouped by course population size (Tables 16-20)

3. **Methodology Concerns**:
   - No explicit mention of student-level train/test grouping
   - Dropout definition (10 days no activity) is somewhat arbitrary
   - High recall values (>96-98%) suggest possible class imbalance issues

4. **Model Architecture Details**:
   - CNN: 7 layers (2 conv, 2 max-pool, 1 flatten, 2 FC), kernel size 3
   - LSTM: 3 layers (128, 64, 32 units), dropout 0.3, batch norm
   - Bagging: 6 bags, 0.8 sample size each

5. **Input Dimensions by Week** (Table 5, p. 8):
   - Week 1: 7x7, Week 2: 14x7, Week 3: 21x7, Week 4: 28x7, Week 5: 30x7

6. **Runtime**: Bagging LSTM-LSTM takes ~0.97 seconds average (Table 21, p. 11)
