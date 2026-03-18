# End-of-Year Evaluation Results

Results from full-semester evaluation using complete 270-day course data.

---

## CSV Files

### multi_task_cv_results.csv
Leave-one-out cross-validation results for **4-class multiclass** prediction.

| Column | Description |
|--------|-------------|
| task | Prediction task (multiclass) |
| model | Architecture name |
| fold | Test module (AAA-GGG) |
| accuracy | Classification accuracy |
| f1_macro | Macro-averaged F1 score |
| f1_weighted | Weighted F1 score |
| n_samples | Test set size |

### multi_task_cv_results_FPD.csv
Results for **Fail vs (Pass+Distinction)** binary task.

### multi_task_cv_results_WPD.csv
Results for **Withdrawn vs (Pass+Distinction)** binary task.

### multi_task_cv_results_WFPD.csv
Results for **(Withdrawn+Fail) vs (Pass+Distinction)** binary task.

---

## Excel Files

### proposed_approach_formatted.xlsx
Leave-one-out cross-validation results organized by prediction task.

**Sheets:** F-PD, W-PD, WF-PD, Multiclass

**Formatting:**
- **Bold** = Best result per row
- _Underline_ = Second best per row

### literature_approach_formatted.xlsx
Literature approach (all modules pooled) results.

Same sheet structure and formatting as proposed approach.

---

## Other Files

### lit_comparison.npy
NumPy array containing raw comparison data for literature approaches.

### results_EOY.ipynb
Jupyter notebook for generating formatted Excel files from raw CSV results.

---

## Models Evaluated

| Model | Description |
|-------|-------------|
| transformerRoPE | Transformer with Rotary Position Embeddings |
| transformerSin | Transformer with sinusoidal encoding |
| transformerNoPE | Transformer without positional encoding |
| annlstmconcat | ANN-LSTM architecture |
| mtapspconcat | MTAPSP architecture |
| mHCtransformer | Manifold-Hyperconnection Transformer |
