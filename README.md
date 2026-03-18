# OULAD Student Performance Prediction Research

This repository contains a research project on predicting student success/failure in online university courses using the **Open University Learning Analytics Dataset (OULAD)**.

## Summary

1. **Literature Audit**: Systematic analysis of 14 OULAD papers revealing common data leakage issues
2. **Data Leakage Prevention**: Controlled implementation with explicit removal of leakage-prone features
3. **Multi-task Evaluation**: Binary (F-PD, W-PD, WF-PD) and multiclass (4-class) prediction tasks, tested across 6 architectitures.
4. **Temporal rolling Evalutation**: Tested 3 archtectitures over WF-PD and multiclass across 270 day period in weekly increments

---

## Directory Structure

```
Final_contents/
├── Datasets/
│   ├── raw/                    # Original OULAD CSV files (8 files)
│   └── processed/              # Preprocessed numpy arrays and configs
├── papers/
│   ├── pdfs/                   # 18 academic papers (PDFs)
│   │   └── PAPER_ANALYSIS_WORKFLOW.md  # Audit methodology
│   └── notes/                  # 18 audit markdown files
│       └── SYNTHESIS.md        # Literature synthesis and findings
├── results/
│   ├── EOY_results/            # End-of-year evaluation results
│   └── rolling_results/        # Temporal progression analysis
├── oulad_preprocessing_separate.ipynb  # Main preprocessing pipeline
├── oulad_processing_merged.ipynb       # Alternative preprocessing
└── models_and_evaluation.ipynb         # Results aggregation
```

---

## Dataset

### OULAD Overview

| Metric | Value |
|--------|-------|
| Total Students | 32,593 enrollments |
| Modules | 7 (AAA-GGG) |
| Presentations | 22 course runs |
| Assessments | 206 total |
| VLE Interactions | ~10.6 million records |
| Course Duration | Up to 270 days |

### Class Distribution

| Outcome | Count | Percentage |
|---------|-------|------------|
| Pass | 12,361 | 37.9% |
| Withdrawn | 10,156 | 31.2% |
| Fail | 7,052 | 21.6% |
| Distinction | 3,024 | 9.3% |

### Raw Data Files (`Datasets/raw/`)

| File | Description |
|------|-------------|
| `studentInfo.csv` | Student demographics and final outcomes |
| `studentVle.csv` | VLE click-stream data (~10.6M rows) |
| `studentAssessment.csv` | Assessment submissions and scores |
| `assessments.csv` | Assessment metadata (dates, weights, types) |
| `courses.csv` | Course presentation metadata |
| `studentRegistration.csv` | Registration/unregistration dates |
| `vle.csv` | VLE activity type definitions (20 types) |
| `OULAD.names` | Dataset documentation |

### Processed Data Files (`Datasets/processed/`)

| File | Shape | Description |
|------|-------|-------------|
| `X_unified.npy` | (32,593, 270, 46) | Combined feature tensor |
| `Y_classification.npy` | (32,593,) | Target labels (0-3) |
| `X_demographic.npy` | (32,593, 39) | One-hot encoded demographics |
| `X_vle.npy` | (32,593, 270, 20) | Daily VLE activity counts |
| `padding_mask.npy` | (32,593, 270) | Sequence padding mask |
| `causal_mask.npy` | - | Prevents future information leakage |
| `feature_config.json` | - | Feature index mapping |
| `categorical_mappings.json` | - | Categorical encodings |

---

## Preprocessing Pipeline

See [`oulad_preprocessing_separate.ipynb`](oulad_preprocessing_separate.ipynb) for the complete implementation.

### Feature Categories (46 total features)

| Category | Count | Features |
|----------|-------|----------|
| **VLE Activity** | 20 | Daily clicks per activity type (dataplus, forumng, quiz, etc.) |
| **Assessment Cumulative** | 8 | cumulative_score_weighted, submission_rate, avg_days_early, etc. |
| **Assessment Deadline** | 5 | is_deadline_today, is_overdue, total_overdue_days, etc. |
| **Assessment Event** | 4 | submission_event, submission_score, submission_days_early, etc. |
| **Demographics** | 9 | num_of_prev_attempts, studied_credits, gender, region, etc. |

### Data Leakage Prevention (Critical)

The following measures were implemented to prevent data leakage:

- **`date_unregistration` REMOVED**: This variable reveals withdrawal timing and is only known post-hoc
- **Temporal filtering**: VLE and assessment features filtered by prediction cutoff day, missing assignments dates imputed to end of year instead of 0
- **Excluded Exam assessments**: Only TMA and CMA assessments included

---

## Models Evaluated

Six models were evaluated across both proposed procedure and common literature approaches.

Literature approach: All module train-test split: Includes all modules AAA-GGG
- Additionally literature archtectiture implementations use the single merged dataset from oulad_processing_merged

Proposed approach: Leave one out cross-validation: For each module, train on other 6 modules and test on self
- Transformer implementations utilize dataset inputs from oulad_processing_merged

Proposed approach was applied to evaluation of full semester data, rolling results utilized literature approach due to time and compute limitations.


| Model | Description |
|-------|-------------|
| **transformerRoPE** | Transformer with Rotary Position Embeddings |
| **transformerSin** | Transformer with sinusoidal positional encoding |
| **transformerNoPE** | Transformer without positional encoding |
| **annlstmconcat** | ANN-LSTM with concatenated features |
| **mtapspconcat** | Multi-Task Attention-based Student Performance (MTAPSP) |
| **mHCtransformer** | manifold-Hyperconnection transformer wth RoPE |

### Prediction Tasks

| Task | Definition | Classes |
|------|------------|---------|
| **F-PD** | Fail vs (Pass + Distinction) | Binary |
| **W-PD** | Withdrawn vs (Pass + Distinction) | Binary |
| **WF-PD** | (Withdrawn + Fail) vs (Pass + Distinction) | Binary |
| **Multiclass** | All four outcomes | 4-class |

**Detailed results**: See [`results/EOY_results/`](results/EOY_results/) for full metrics across all methods and approaches using entire semsester data and [`results/rolling_results/`](results/rolling_results/) for temporal progression plots for WF-PD binary and multi-class classification.

---

## Literature Review: Main Findings
A systematic audit of 14 OULAD papers revealed significant methodological issues.

### Common Data Leakage Patterns

1. **Using `date_unregistration`**: Reveals withdrawal timing (circular reasoning)
2. **Using `final_result` as feature**: Direct target leakage
3. **No temporal cutoff**: Features not filtered by prediction point

Note the potential biases of the audit based on the `papers/pdfs/PAPER_ANALYSIS_WORKFLOW.md` file
---

## Key Files Quick Reference

| Purpose | File |
|---------|------|
| Main preprocessing | `oulad_preprocessing_separate.ipynb` |
| Results aggregation | `models_and_evaluation.ipynb` |
| End-of-year results | `results/EOY_results/results_EOY.ipynb` |
| Rolling window analysis | `results/rolling_results/result_rolling.ipynb` |
| Literature synthesis | `papers/notes/SYNTHESIS.md` |
| Audit methodology | `papers/pdfs/PAPER_ANALYSIS_WORKFLOW.md` |
| Feature configuration | `Datasets/processed/feature_config.json` |
| Individual paper audits | `papers/notes/*_audit.md` |

---

## Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook
- NumPy, Pandas
- Matplotlib (for visualization)

### Dataset Download

**Important:** The OULAD dataset files are not included in this repository and must be downloaded separately.

1. Visit the official OULAD download page: [https://analyse.kmi.open.ac.uk/open-dataset](https://analyse.kmi.open.ac.uk/open-dataset)
2. Download the dataset files
3. Extract and place all CSV files into the `Datasets/raw/` directory

### Running the Preprocessing

1. Ensure raw OULAD data is in `Datasets/raw/` (see Dataset Download above)
2. Open `oulad_preprocessing_separate.ipynb`
3. Run all cells to generate processed data in `Datasets/processed/`

### Viewing Results

1. Open `results/EOY_results/results_EOY.ipynb` for aggregated metrics
2. Open `results/rolling_results/result_rolling.ipynb` for temporal progression plots
3. Excel files in `results/EOY_results/` contain formatted comparison tables

---

## Notebook Execution Guide

### Preprocessing Notebooks (BOTH Required)

Run **both** notebooks to generate complete processed data for evaluation:

1. **`oulad_preprocessing_separate.ipynb`**
   - Creates: `X_demographic.npy`, `X_vle.npy`, `X_assessments.npy`
   - Creates: `vle_mask.npy`, `assessment_mask.npy`
   - Creates: `Y_classification.npy`

2. **`oulad_processing_merged.ipynb`**
   - Creates: `X_unified.npy` (270 x 46 combined tensor)
   - Creates: `padding_mask.npy`, `causal_mask.npy`

The evaluation notebook (`models_and_evaluation.ipynb`) requires outputs from **both** preprocessing notebooks.

### Evaluation Notebooks

Run in order after preprocessing:

1. `models_and_evaluation.ipynb` - Trains models and generates raw CSV results
2. `results/EOY_results/results_EOY.ipynb` - Creates formatted Excel files
3. `results/rolling_results/result_rolling.ipynb` - Creates temporal progression plots

---

## Results Interpretation

### Excel Formatting

In formatted Excel files (`*_formatted.xlsx`):
- **Bold** = Best result in that row
- _Underline_ = Second best result

### Model Name Mapping

| Short Name | Paper Reference |
|------------|-----------------|
| transformerRoPE | Rotary Position Embeddings (custom) |
| transformerSin | Sinusoidal positional encoding (custom) |
| transformerNoPE | Kusumawardani & Alfarozi (2023) - no positional encoding |
| annlstmconcat | Al-azazi & Ghurab (2023) ANN-LSTM |
| mtapspconcat | Shou (2024) MTAPSP |
| mHCtransformer | Manifold-Hyperconnection Transformer |

### Proposed vs Literature Approach

- **Proposed approach**: Leave-one-out cross-validation (train on 6 modules, test on 1)
- **Literature approach**: All modules pooled (random train-test split)

---

## Methodological Notes

### Self-conducted Performance Ranges 

Use these ranges to validate future implementations:

| Prediction Point | Binary Accuracy | Multiclass Accuracy |
|------------------|-----------------|---------------------|
| Course start (Week 0) | 64% | 56% |
| Week 10 | 81-84% | 64-65% |
| Week 20 | 87-90% | 68-69% |
| Week 30 | 92% | 71-72% |
| Course end (Week 38) | 93% | 72-74% |

### Leakage Prevention Checklist

- [ ] `date_unregistration` excluded from features
- [ ] Temporal filtering applied at prediction cutoff
- [ ] Causal masking in sequence models
- [ ] No features derived from final outcomes

---

## Papers Reviewed

See [`papers/notes/SYNTHESIS.md`](papers/notes/SYNTHESIS.md) for the complete audit of 14 OULAD papers. Papers implemented in evaluations: 

1. Kusumawardani & Alfarozi (2023) - Transformer Encoder without positional embedding
2. Shou (2024) - MTAPSP
3. Al-azazi & Ghurab (2023) - ANN-LSTM

---

## Glossary

| Term | Definition |
|------|------------|
| TMA | Tutor Marked Assessment - manually graded assignments |
| CMA | Computer Marked Assessment - automatically graded quizzes |
| VLE | Virtual Learning Environment - online learning platform |
| Causal masking | Attention mask preventing model from seeing future timesteps |
| F-PD | Binary task: Fail vs (Pass + Distinction) |
| W-PD | Binary task: Withdrawn vs (Pass + Distinction) |
| WF-PD | Binary task: (Withdrawn + Fail) vs (Pass + Distinction) |
| LOOCV | Leave-one-out cross-validation |
| IMD | Index of Multiple Deprivation - UK socioeconomic measure |
| EOY | End-of-year (full semester evaluation) |

---


## Final thoughts

General issues in current OULAD literature:
- no code repositories
- methods focus more on archtectiture vs data handling

Unclear processing elements in literature:
- how to merge distinct student assessments into daily VLE data (Our implementation tracks cumulative scores / weighting): 
- how missing assessment info is handled (how is date_submitted filled when dealing with non-submissions, default zero imputation causes leakage)
- whether manual marking periods are considered in assessments (actual mark may be delayed vs submission date)


Limitations in current processing approach
- Despite applying leave one out CV and directly omitting module info, assessment dates and weightings still implicitly encode module 
information -> future approaches should develop more generalizable approach to let model focus less on model-specific behaviours.

- It would be interesting training and testing models directly on single modules and comparing the performace against the CV approach (doesn't see module-specific data but larger quantity of training data), investigating degree of impact volume of learning data affects performance.