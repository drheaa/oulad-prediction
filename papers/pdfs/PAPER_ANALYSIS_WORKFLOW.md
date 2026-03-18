# Paper Analysis Workflow: OULAD Data Leakage Audit

## Purpose
Systematically evaluate how papers using the OULAD dataset handle experimental setup and preprocessing, with specific focus on identifying potential data leakage.

---

## OULAD Dataset Overview
The Open University Learning Analytics Dataset contains:
- **studentInfo.csv** - demographics, final_result (target)
- **studentAssessment.csv** - scores, submission dates
- **assessments.csv** - assessment metadata, due dates
- **studentVle.csv** - daily VLE interactions (clicks)
- **vle.csv** - VLE activity types
- **studentRegistration.csv** - registration/unregistration dates
- **courses.csv** - course metadata

---

## Common Data Leakage Vectors in OULAD

| Leakage Type | Description | Red Flag |
|--------------|-------------|----------|
| **Temporal** | Using VLE data from after prediction cutoff | "All VLE interactions" without date filtering |
| **Target Leakage** | Features derived from final_result | Withdrawal date, final assessment scores |
| **Student Overlap** | Same student in train/test | Random split without student grouping |
| **Assessment Leakage** | Using scores for assessments due after cutoff | Not filtering by assessment due date |
| **Registration Leakage** | Using unregistration_date | Reveals withdrawal before it happens |

---

## Reference Baseline (Own Implementation)

> **Caveat:** These results are from our own implementation and are **not infallible**.
> Use as a rough sanity check, not ground truth. Methodological differences (features used,
> split strategy, class definitions) will cause legitimate variation.

**Our implementation details:**
- **Binary classes:** Pass+Distinction vs Fail+Withdrawn (all students included)
- **Multiclass:** 4 classes (Pass, Distinction, Fail, Withdrawn)
- **Features:** VLE clickstream + assessments + demographics
- **Split:** By student (no student overlap between train/test)
- **Code:** See `oulad.ipynb` and `pytorch_models (3).ipynb`

### Binary Classification (Pass vs Fail)
| Week | LSTM Acc | LSTM F1 | Transformer Acc | Transformer F1 |
|------|----------|---------|-----------------|----------------|
| 0    | 64.4%    | 64.2%   | 64.2%           | 64.1%          |
| 10   | 83.9%    | 83.9%   | 81.1%           | 81.0%          |
| 20   | 89.6%    | 89.6%   | 87.2%           | 87.2%          |
| 30   | 91.8%    | 91.8%   | 92.3%           | 92.3%          |
| 38   | 93.0%    | 93.0%   | 93.4%           | 93.4%          |

### Multiclass Classification (Pass/Fail/Withdrawn/Distinction)
| Week | LSTM Acc | LSTM F1 | Transformer Acc | Transformer F1 |
|------|----------|---------|-----------------|----------------|
| 0    | 56.5%    | 37.0%   | 56.0%           | 39.0%          |
| 10   | 65.4%    | 54.7%   | 64.2%           | 55.4%          |
| 20   | 68.9%    | 60.6%   | 68.7%           | 59.0%          |
| 30   | 71.4%    | 61.8%   | 72.1%           | 66.6%          |
| 38   | 72.5%    | 65.7%   | 74.1%           | 67.9%          |

### Important Notes for Comparison

**Binary vs Multiclass:**
- Binary is substantially easier (~93% vs ~74% at week 38)
- Multiclass F1 lags accuracy due to class imbalance
- Papers reporting only binary may appear stronger

**Binary Class Definitions Vary:**
- Some papers: Pass vs Fail (excludes Withdrawn)
- Some papers: Pass vs Not-Pass (includes Withdrawn in negative class)
- Some papers: Exclude Withdrawn entirely from dataset
- **Excluding Withdrawn can inflate accuracy** - these are often the hardest to predict

**When comparing to literature, check:**
- [ ] Which classes are included in binary?
- [ ] Is Withdrawn treated as Fail, separate class, or excluded?
- [ ] What is the reported class balance?

---

## Workflow Steps

### IMPORTANT: Execution Strategy

> **WARNING: Background agents are currently broken** (2026-01-12)
> Background agents (`run_in_background: true`) crash silently with exit code 1.
> The `TaskOutput` status shows "completed" but output files are 0 bytes.
> Use **foreground execution** until this is fixed.
> See: https://github.com/anthropics/claude-code/issues

**USE FOREGROUND AGENTS** - Launch Task agents sequentially (one at a time) or in small parallel batches without `run_in_background`.

### Step 1: Run Audits for All Papers
For EACH paper in the list below, launch an agent with this prompt:

```
Read the PDF at papers/<filename>.pdf

Using the audit template in papers/PAPER_ANALYSIS_WORKFLOW.md, extract:
1. Methodology and experimental setup
2. Data leakage risk assessment
3. Reported results

Save the completed audit to: papers/notes/<filename>_audit.md

Focus on these paper sections (in order of priority):
- Methods / Methodology / Experimental Setup
- Data / Dataset / Preprocessing
- Results / Experiments
- Abstract (for quick overview)

If information is missing, mark as [UNCLEAR] - do not guess.
Quote directly with page numbers for all claims.
```

**Launch agents** using Task tool calls with:
- `subagent_type: "general-purpose"`
- **DO NOT use `run_in_background: true`** (broken - agents crash silently)

**Output file naming:** `papers/notes/<pdf_filename_without_extension>_audit.md`

### Step 2: Verify Audits Complete
After each agent returns, verify the audit file was created in `papers/notes/`. Proceed to synthesis once all audits exist.

### Step 3: Run Synthesis (Main Context)
**Trigger:** Run synthesis after ALL individual audits are complete.

Read all audit files in `papers/notes/` and create `papers/notes/SYNTHESIS.md` using the synthesis template below.

Compare results across papers, flag suspicious patterns, and provide recommendations.
Reference the baseline results in this workflow file for plausibility checks.

---

### Audit Extraction Template

```markdown
# OULAD Audit: [Paper Title]

## Metadata
- **Authors:**
- **Year:**
- **Venue:**
- **Task:** [Classification/Regression/Survival Analysis]
- **Prediction Target:** [Pass/Fail, Dropout, Grade, etc.]

---

## Experimental Setup

### Prediction Point
- **When is prediction made?** [Week X / % through course / specific date]
- **Is cutoff clearly defined?** [Yes/No]
- **Quote:** "..." (p. X)

### Train/Test Split
- **Split method:** [Random / Temporal / By student / By course presentation]
- **Split ratio:**
- **Is student-level grouping used?** [Yes/No/Unclear]
- **Cross-validation:** [Yes/No, K=?]
- **Quote:** "..." (p. X)

### Courses Used
- **Which modules?** [All 7 / Subset]
- **Which presentations?** [All / Specific years]
- **How handled:** [Pooled / Separate models / Transfer learning]

---

## Feature Engineering

### VLE Features
- [ ] **Temporal filtering applied?** Only interactions before cutoff?
- [ ] **Aggregation method:** [Sum/Mean/Sequence per day/week]
- [ ] **Feature list provided?**
- **Quote:** "..." (p. X)

### Assessment Features
- [ ] **Only past assessments used?** Filtered by due_date < cutoff?
- [ ] **Score vs submission used?**
- [ ] **TMA/CMA distinction made?**
- **Quote:** "..." (p. X)

### Demographic Features
- [ ] **Which fields used?**
- [ ] **final_result excluded from features?**
- **Quote:** "..." (p. X)

### Registration Features
- [ ] **unregistration_date used?** (LEAKAGE if yes)
- [ ] **date_registration used?**
- **Quote:** "..." (p. X)

---

## Data Leakage Assessment

### Identified Leakage Risks
| Risk | Severity | Evidence |
|------|----------|----------|
|      | High/Med/Low | Quote + page |

### Unclear/Missing Information
- [ ] [What's not specified that should be?]

### Overall Leakage Risk Rating
**[ ] Low** - Clear temporal cutoffs, proper student grouping
**[ ] Medium** - Some ambiguity, minor concerns
**[ ] High** - Likely leakage, results may be inflated

---

## Reproducibility

- [ ] Code available?
- [ ] Preprocessing steps detailed enough to replicate?
- [ ] Exact features listed?
- [ ] Random seeds specified?

---

## Reported Results

### Performance Metrics
| Model | Accuracy | AUC | F1 | Precision | Recall | Other |
|-------|----------|-----|----|-----------| -------|-------|
| Proposed method |  |  |  |  |  |  |
| Baseline 1 |  |  |  |  |  |  |
| Baseline 2 |  |  |  |  |  |  |

### Experimental Conditions
- **Prediction task:** [Binary pass/fail / Multiclass / Dropout timing]
- **Evaluation point:** [End of week X / % through course]
- **Class balance:** [Reported? What ratio?]
- **Metrics on which split?** [Test / Validation / CV average]

### Class Definition (Critical for Comparison)
- **If binary, what classes?** [Pass vs Fail / Pass vs Not-Pass / Other]
- **Withdrawn students:** [Excluded / Merged with Fail / Separate class]
- **Distinction students:** [Merged with Pass / Separate class]
- **Sample size after exclusions:** [N=?]
- **Quote:** "..." (p. X)

### Baseline Comparisons
- **Which baselines used?** [LR, RF, SVM, LSTM, etc.]
- **Are baselines properly tuned?** [Yes/No/Unclear]
- **Source of baseline results:** [Re-implemented / Cited from other papers]

### Results Plausibility Flags
- [ ] **Accuracy > 95%** on early prediction? (Suspicious for noisy task)
- [ ] **Large gap vs baselines** without clear methodological advantage?
- [ ] **Perfect or near-perfect metrics** on any class?
- [ ] **Results inconsistent** with leakage risk level?

---

## Key Quotes (Verbatim)
> "Preprocessing..." (p. X)
> "Features were..." (p. X)
> "Train/test split..." (p. X)

---

## Notes
[Additional observations, questions, contradictions]
```

---

## Synthesis Template (After All Papers Audited)

```markdown
# OULAD Literature: Data Leakage & Results Synthesis

## Papers Reviewed
| Paper | Year | Task | Leakage Risk | Best Acc | Best AUC |
|-------|------|------|--------------|----------|----------|

---

## Results Comparison

### Cross-Paper Performance (Comparable Conditions Only)
Only compare papers with SAME: prediction point, task definition, evaluation method

| Paper | Method | Prediction Point | Accuracy | AUC | Leakage Risk |
|-------|--------|------------------|----------|-----|--------------|

### Plausibility Assessment
| Paper | Reported Perf | Expected Range* | Flag | Notes |
|-------|---------------|-----------------|------|-------|

*Expected ranges (rough heuristics - verify against literature):
- Early prediction (weeks 1-4): 60-75% accuracy typical
- Mid-course (weeks 5-15): 70-85% accuracy typical
- Late prediction (weeks 16+): 80-90% accuracy reasonable
- End of course with all data: 85-95% possible without leakage
- >95% accuracy: Requires scrutiny - likely leakage or trivial task

### Suspicious Patterns
- [ ] Paper with highest accuracy also has highest leakage risk?
- [ ] Simple baseline outperformed by complex model by implausible margin?
- [ ] Results not reproducible (no code, vague methodology)?
- [ ] Claimed SOTA but methodology unclear?

---

## Methodological Comparison

### Common Issues Found
1.
2.

### Best Practices Observed
1.
2.

---

## Recommendations for Your Implementation
Based on this review:
1.
2.
3.

---

## Confidence Assessment

**How reliable is this synthesis?**
- [ ] All papers used same task definition (comparable)
- [ ] Prediction points aligned across papers
- [ ] Enough detail to verify methodology
- [ ] Results variance explainable by methodology differences

**Limitations of this assessment:**
- Relative comparison only (no ground truth benchmark)
- Cannot verify implementations without running code
- Publication bias toward positive results
- Expected ranges are heuristics, not verified baselines
```

---

## Anti-Hallucination Rules

1. **Quote directly** for all methodology claims
2. **Mark as [UNCLEAR]** if paper doesn't specify
3. **Re-read preprocessing section** before completing audit
4. **Page numbers required** for all evidence
5. **Absence of information is a finding** - note what's missing

---

## OULAD Papers (14 total)
- [x] TransformerEncoder_Kusumawardani2023.pdf (audit complete)
- [x] MTAPSP_Shou2024.pdf (audit complete)
- [x] ESN-MAXOUT_Shaik2025.pdf (audit complete)
- [x] CATBoost_Engagement_Alruwais2023.pdf (audit complete)
- [x] APP-DGNN_Huang2024.pdf (audit complete)
- [x] APP-TGN_HuangChen2024.pdf (audit complete)
- [x] CustomNN_XAI_Ujkani2024.pdf (audit complete)
- [x] RandomForest_Balabied2023.pdf (audit complete)
- [x] Hybrid2DCNN_Poudyal2022.pdf (audit complete)
- [x] SMFSOP_Hassan2023.pdf (audit complete)
- [x] RNN-LSTM-ML_Kukkar2024.pdf (audit complete)
- [x] HDL_Masood2024.pdf (audit complete)
- [x] ANN-LSTM_Al-azazi2023.pdf (audit complete)
- [x] Study-GNN_Li2022.pdf (audit complete)

## Non-OULAD Papers (4 total)
- [x] ProbSAP_Wang2023.pdf - Ocean University of China dataset (OULAD secondary)
- [x] Ensemble-CNN-LSTM_Talebi2024.pdf - KDD Cup 2015 (XuetangX)
- [x] CLGT_Peng2023.pdf - Custom Beihang University GitLab dataset
- [x] MLP-GOA_Michira2023.pdf - KCA University Kenya dataset

**Synthesis complete:** See `papers/notes/SYNTHESIS.md`
