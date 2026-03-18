# OULAD Audit: Study-GNN: A Novel Pipeline for Student Performance Prediction Based on Multi-Topology Graph Neural Networks

## Metadata
- **Authors:** Ming Li, Xiangru Wang, Yi Wang, Yuting Chen, Yixuan Chen
- **Year:** 2022
- **Venue:** Sustainability (MDPI), Volume 14, Article 7965
- **Task:** Classification (Semi-supervised node classification)
- **Prediction Target:** Pass/Fail, Pass/Withdrawal (Binary classification)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** Week 5, Week 10, Week 15, Week 20, and Complete (whole semester)
- **Is cutoff clearly defined?** No - temporal cutoff for features is not explicitly defined
- **Quote:** "We made predictions for at-risk students at weeks 5, 10, 15 and 20, respectively, which also helped us evaluate our models more comprehensively." (p. 14)

### Train/Test Split
- **Split method:** Random
- **Split ratio:** 80% training / 20% testing; training further split 90%:10% for validation
- **Is student-level grouping used?** No/Unclear - random split suggests no grouping
- **Cross-validation:** No (uses hold-out validation)
- **Quote:** "We randomly split the dataset, where 80% data samples are used for training and the other 20% is used for testing. For the purpose of optimizing the model's hyperparameters and configurations (e.g., the suitable structure of the used model, early-stopping to avoid over-fitting, etc.), we further split (randomly) the training set into 90%:10%, where the 10% samples are used as a validation dataset for evaluating the candidate models." (p. 12)

### Courses Used
- **Which modules?** Only CCC module
- **Which presentations?** [UNCLEAR - not specified which presentations]
- **How handled:** Single module only
- **Quote:** "We select the data of code-Mode CCC in the Open University Learning Analytics dataset (OULA)" (p. 11)

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** [UNCLEAR] - Not explicitly stated whether VLE interactions are filtered by prediction week cutoff
- [ ] **Aggregation method:** [UNCLEAR] - Aggregation method not specified; features appear to be total clicks per activity type
- [x] **Feature list provided?** Yes - Table 3 lists VLE features
- **Quote:** "Table 3 summarizes all the input and output attributes of the dataset." (p. 12) - Features include: forumng, homepage, oucollaborate, oucontent, page, quiz, resource, subpage, url (described as "clicks on..." various activities)

### Assessment Features
- [ ] **Only past assessments used?** [UNCLEAR] - Assessment scores not mentioned as features
- [ ] **Score vs submission used?** Not applicable - assessment features not used
- [ ] **TMA/CMA distinction made?** Not applicable
- **Quote:** N/A - Assessment data does not appear to be used as features

### Demographic Features
- [x] **Which fields used?** gender, region, highest_education, age_band, num_of_prev_attempts, studied_credits, disability
- [x] **final_result excluded from features?** Yes - final_result is the target variable, not used as feature
- **Quote:** Table 3 (p. 12) lists demographic features; final_result listed separately as "student's final result in the module-presentation"

### Registration Features
- [ ] **unregistration_date used?** [UNCLEAR] - Not mentioned
- [ ] **date_registration used?** [UNCLEAR] - Not mentioned
- **Quote:** N/A - Registration features not discussed

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| Temporal filtering unclear | High | No explicit statement that VLE clicks are filtered to only include data before prediction week cutoff. For early prediction (Week 5, 10, etc.), it's unclear if future data is excluded. |
| Random split without student grouping | Medium | "We randomly split the dataset" (p. 12) - same student could appear in both train and test if they took multiple presentations |
| Graph construction may use test data | High | Similarity-based graph construction uses all student features to build adjacency matrices. If test students are included in graph construction, information leakage occurs through graph edges. |
| Full semester data for early prediction unclear | High | For early prediction tasks, unclear if features are properly filtered. Only mentions "predictions for at-risk students at weeks 5, 10, 15 and 20" without describing feature filtering. (p. 14) |

### Unclear/Missing Information
- [x] Whether VLE click features are temporally filtered for early prediction tasks
- [x] Whether graph construction includes test set students (transductive vs inductive setting)
- [x] Which course presentations are used
- [x] How features are aggregated (total vs weekly)
- [x] Whether assessment scores are used at all

### Overall Leakage Risk Rating
**[x] High** - Likely leakage, results may be inflated

**Rationale:** The paper does not clearly describe temporal filtering of features for early prediction. The graph-based approach likely uses a transductive setting where test nodes are part of the graph during training (though their labels are masked). The random train/test split without considering student-level grouping is concerning. Most critically, there is no explicit statement that VLE features are filtered to only include clicks before the prediction week.

---

## Reproducibility

- [ ] Code available? Not mentioned
- [ ] Preprocessing steps detailed enough to replicate? No - aggregation method and temporal filtering unclear
- [x] Exact features listed? Yes - Table 3
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| **MTGNN (Pass/Fail, Complete)** | 84.98 | - | 73.65 | - | 68.46 | - |
| **MTGNN (Pass/Withdrawal, Complete)** | 91.95 | - | 92.59 | - | 97.60 | - |
| SVM (Pass/Fail) | 80.66 | - | 68.67 | - | 66.88 | - |
| SVM (Pass/Withdrawal) | 87.93 | - | 88.39 | - | 93.69 | - |
| LR (Pass/Fail) | 80.25 | - | 68.00 | - | 66.23 | - |
| LR (Pass/Withdrawal) | 87.78 | - | 88.08 | - | 92.11 | - |
| SLFNN (Pass/Fail) | 76.95 | - | 45.80 | - | 29.87 | - |
| SLFNN (Pass/Withdrawal) | 81.42 | - | 78.80 | - | 70.35 | - |
| GCN-Cosine (Pass/Fail) | 80.86 | - | 67.82 | - | 62.42 | - |
| GCN-Cosine (Pass/Withdrawal) | 88.08 | - | 88.06 | - | 88.47 | - |
| GCN-Pearson (Pass/Fail) | 81.48 | - | 68.75 | - | 63.03 | - |
| GCN-Pearson (Pass/Withdrawal) | 87.31 | - | 87.46 | - | 89.10 | - |

### Early Prediction Results (MTGNN Accuracy)
| Moment | Pass/Fail | Pass/Withdrawal |
|--------|-----------|-----------------|
| Week 5 | 76.22 | 72.20 |
| Week 10 | 78.39 | 76.40 |
| Week 15 | 79.24 | 77.67 |
| Week 20 | 80.72 | 82.30 |

### Experimental Conditions
- **Prediction task:** Binary classification (Pass/Fail or Pass/Withdrawal)
- **Evaluation point:** Week 5, 10, 15, 20, and Complete (whole semester)
- **Class balance:** Reported - Distinction: 498, Pass: 1179, Fail: 753, Withdrawal: 1553 (total 3983 students)
- **Metrics on which split?** Test set (20% hold-out)

### Class Definition (Critical for Comparison)
- **If binary, what classes?** Pass (including Distinction) vs Fail OR Pass (including Distinction) vs Withdrawal
- **Withdrawn students:** Treated as separate class for Pass/Withdrawal task; excluded from Pass/Fail task
- **Distinction students:** Merged with Pass
- **Sample size after exclusions:** N=3983 total; Pass/Fail task uses 1677+753=2430; Pass/Withdrawal uses 1677+1553=3230
- **Quote:** "For simplicity, in our experimental study we divided the students into three groups: Pass (Pass and Distinction), Withdrawal, Fail, and use different combinations of certain groups in various task" (p. 11)

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? No - highest is 82.30% at Week 20
- [ ] **Large gap vs baselines** without clear methodological advantage? MTGNN shows ~4% improvement over baselines, which is reasonable
- [ ] **Perfect or near-perfect metrics** on any class? Recall of 97.60% for Pass/Withdrawal is very high

---

## Key Quotes (Verbatim)

> "We select the data of code-Mode CCC in the Open University Learning Analytics dataset (OULA), which contains demographic data together with aggregated clickstream data of student interactions in the Virtual Learning Environment (VLE). After preprocessing the data, we obtained the academic data of 3983 students, including the basic information of students, online learning behavior data and learning evaluation data." (p. 11)

> "We randomly split the dataset, where 80% data samples are used for training and the other 20% is used for testing." (p. 12)

> "We made predictions for at-risk students at weeks 5, 10, 15 and 20, respectively, which also helped us evaluate our models more comprehensively." (p. 14)

> "For simplicity, in our experimental study we divided the students into three groups: Pass (Pass and Distinction), Withdrawal, Fail, and use different combinations of certain groups in various task" (p. 11)

> "For the characteristics of data values, we use the two similarity learning methods of the Cosine and Pearson coefficient to construct multiple graphs in the experiments." (p. 11)

---

## Notes

1. **Single Course Limitation:** Only uses CCC module, limiting generalizability to other OULAD courses.

2. **Graph Neural Network Approach:** The paper proposes using student similarity graphs for GNN-based prediction. Students are nodes, and edges are created based on feature similarity (Cosine or Pearson). This is a semi-supervised transductive learning setting.

3. **No Assessment Data:** Notably, assessment scores are not used as features despite being available in OULAD. Only VLE clickstream and demographic features are used.

4. **Temporal Feature Handling is Critical Gap:** The most significant methodological concern is the lack of clarity on how VLE features are filtered for early prediction. If Week 20 prediction uses all semester clicks, this constitutes severe data leakage.

5. **Transductive Learning Concern:** GNN approaches typically require all nodes (including test nodes) to be present in the graph during training. The paper does not clarify whether test students' features (but not labels) are used to construct the similarity graph, which would be a form of information leakage from test to training.

6. **Hyperparameters:** Learning rate = 0.05, weight decay = 5e-4, Adam optimizer, ReLU activation, similarity threshold epsilon between 0.78-0.88.

7. **Correlation Analysis:** Paper includes Spearman correlation analysis showing VLE features have significant positive correlation with performance (e.g., homepage: 0.523 for P/F, 0.729 for P/W).
