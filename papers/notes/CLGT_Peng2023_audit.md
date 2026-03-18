# OULAD Audit: CLGT: A Graph Transformer for Student Performance Prediction in Collaborative Learning

## Metadata
- **Authors:** Tianhao Peng, Yu Liang, Wenjun Wu, Jian Ren, Zhao Pengrui, Yanjun Pu
- **Year:** 2023
- **Venue:** arXiv preprint (arXiv:2308.02038v1), appears to target AAAI
- **Task:** Classification (node classification on interaction graph)
- **Prediction Target:** Weekly and final grades (A, B, C categories)

---

## CRITICAL NOTE: NOT AN OULAD STUDY

**This paper does NOT use the OULAD dataset.** The authors collected their own custom dataset from a software engineering graduate course at Beihang University using GitLab. This audit documents the methodology but notes that direct comparison with OULAD studies is not applicable.

> "The object of this work include teams of students from a software engineering graduate course conducted in Spring 2021. In this course, a GitLab-based website is selected to implement the CL platform." (p. 5)

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** Weekly predictions over 16 weeks
- **Is cutoff clearly defined?** Yes - data is divided into 16 weekly sections
- **Quote:** "As the course lasted for 16 weeks and the teacher graded each student weekly, we divide the acquired data into 16 sections." (p. 5-6)

### Train/Test Split
- **Split method:** [UNCLEAR] - not explicitly stated
- **Split ratio:** [UNCLEAR]
- **Is student-level grouping used?** [UNCLEAR]
- **Cross-validation:** [UNCLEAR] - results show standard deviations suggesting multiple runs but method not specified
- **Quote:** No explicit quote about train/test split methodology

### Dataset Description (Custom Dataset, NOT OULAD)
- **Data source:** GitLab-based collaborative learning platform
- **Duration:** 16 weeks (Spring 2021)
- **Sample size:** 75 students in 11 teams
- **Data collected:** 4,903 commit records and 862 issues
- **Quote:** "We acquire all the commits and issues available within the GitLab during the 16-week course. We obtain 4,903 commit records and 862 issues." (p. 5)

---

## Feature Engineering

### Interaction Graph Features
- [x] **Temporal filtering applied?** Yes - weekly interaction graphs generated
- [x] **Aggregation method:** Weekly aggregation with normalized interaction degrees
- [x] **Feature list provided?** Yes - document commits, code commits, issues
- **Quote:** "In each section, we generate an interaction graph and three corresponding matrices, namely addition, deletion, and issue matrices." (p. 5-6)

### Interaction Degree Definitions
- **Document revision:** Normalized lines added/deleted per week
- **Code revision:** Normalized lines added/deleted per week
- **Issues:** Normalized by severity rating per week
- **Quote:** "Since the number of lines of code and documentation in each commit vary considerably, and there is a need for quantifying the severity of raised issues, we divide them into three levels, i.e., minor, moderate, and severe levels." (p. 6)

### Graph Structure
- **Node features:** Student representations
- **Edge types:** Within-team interactions (document/code commits) and between-team interactions (issues)
- **Edge weights:** Normalized interaction degrees
- **Quote:** "Since there are multiple types of edges in an interaction graph and each edge type has multiple types of attributes, an interaction graph is a weighted heterogeneous graph." (p. 4)

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
| Label assignment timing unclear | Medium | Teacher assigns weekly grades - unclear if these are assigned before or after the week's activities are complete |
| Train/test split not specified | High | No description of how data is split for evaluation; potential for temporal leakage |

### Unclear/Missing Information
- [x] Train/test split methodology not described
- [x] Whether temporal ordering is preserved in evaluation
- [x] How the 16 weekly graphs are used (cumulative vs. single week)
- [x] Random seed information not provided

### Overall Leakage Risk Rating
**[x] Medium** - Some ambiguity, minor concerns

The paper does use temporal weekly data and appears to respect temporal ordering, but lacks explicit description of train/test methodology.

---

## Reproducibility

- [x] Code available? Yes - https://github.com/Tianhao-Peng/CLGT/
- [ ] Preprocessing steps detailed enough to replicate? Partially - interaction graph generation described
- [x] Exact features listed? Yes - three matrix types (addition, deletion, issue)
- [ ] Random seeds specified? No

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| CLGT (proposed) | 73.92±1.78 | 90.57±1.88 | 66.75±2.15 | - | - | - |
| Graph Trans | 72.46±2.08 | 86.21±1.73 | 59.04±1.84 | - | - | - |
| GTN | 73.37±2.32 | 78.84±1.12 | 62.79±2.25 | - | - | - |
| R-GCN | 64.81±2.13 | 76.54±2.60 | 52.64±1.83 | - | - | - |
| Ada Boost | 41.53±1.30 | 48.81±1.05 | 29.36±1.82 | - | - | - |

### Experimental Conditions
- **Prediction task:** Multi-class classification (A, B, C grades)
- **Evaluation point:** Weekly throughout 16-week course
- **Class balance:** [UNCLEAR] - not reported
- **Metrics on which split?** [UNCLEAR] - likely test set given standard deviations

### Class Definition
- **Classes:** Three grade categories (A, B, C)
- **Sample size:** 75 students, 11 teams
- **Quote:** "Each week, the teacher classified students' grades into three categories (A, B, C) based on the quality and quantity of documentation and code contributed in the software engineering project." (p. 5)

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? No - 73.92% accuracy
- [ ] **Large gap vs baselines** without clear methodological advantage? No - modest improvement over Graph Trans
- [ ] **Perfect or near-perfect metrics** on any class? No

Results appear plausible for the task.

---

## Model Architecture

### CLGT Framework
- **Base model:** Extended Graph Transformer (based on Graph Trans)
- **Key innovation:** Added weighted edge feature pipeline for heterogeneous graphs
- **Layers:** 10 graph transformer layers, 8 attention heads
- **Parameters:** 588k-855k trainable parameters
- **Training:** Learning rate decay strategy, stopped at LR = 1×10^-6
- **Quote:** "For the original graph trans model and the proposed CLGT model, we use 10 graph transformer layers, where each layer comprises 8 attention heads and arbitrary hidden dimensions." (p. 6)

### Explainer Module
- Based on PGM-Explainer
- Three stages: Data Generation, Variable Selection, Structure Learning
- Generates weighted graph showing student influence patterns

---

## Key Quotes (Verbatim)

> "In this work, we construct an interaction graph based on the activities of students grouped in various teams. Based on this student interaction graph, we present an extended graph transformer framework for collaborative learning (CLGT) for evaluating and predicting the performance of students." (p. 1)

> "The experimental results confirm that the proposed CLGT outperforms the baseline models in terms of performing predictions based on the real-world datasets." (p. 1)

> "The labels of each node include the weekly and final grades of the students in the published dataset. The weekly and final grades of students are assigned by the teacher based on the quality and quantity of documentation and code contributed in the software engineering project." (p. 6)

---

## Notes

1. **Not applicable for OULAD comparison:** This paper uses a completely different dataset (GitLab-based software engineering course) and prediction task (collaborative learning performance based on interaction graphs). Direct comparison with OULAD methods is not meaningful.

2. **Novel approach:** The graph-based modeling of student interactions is interesting for collaborative learning contexts but represents a fundamentally different data modality than OULAD's VLE clickstream data.

3. **Potential relevance:** The methodology could potentially be adapted for OULAD if student interaction data were available (e.g., forum posts), but OULAD primarily captures individual VLE activity, not peer interactions.

4. **Missing experimental details:** The paper lacks clear description of train/test splitting methodology, which is a significant gap for reproducibility and assessing potential data leakage.
