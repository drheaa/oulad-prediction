# Rolling Window Evaluation Results

Temporal progression analysis over the 270-day course duration at weekly intervals.

This evaluation uses the **literature approach** (all modules pooled) due to computational constraints.

---

## CSV Files

Training logs for three architectures across binary (WF-PD) and multiclass tasks.

### Column Structure

| Column | Description |
|--------|-------------|
| day | Prediction cutoff day (1, 8, 15, ... up to 270) |
| accuracy | Test accuracy at that prediction point |
| f1_macro | Macro-averaged F1 score |
| f1_weighted | Weighted F1 score |

### Files

| File | Model | Task |
|------|-------|------|
| rolling_training_transformerRoPE_binary.csv | Transformer RoPE | WF-PD binary |
| rolling_training_transformerRoPE_multi.csv | Transformer RoPE | 4-class |
| rolling_training_annlstm_binary.csv | ANN-LSTM | WF-PD binary |
| rolling_training_annlstm_multi.csv | ANN-LSTM | 4-class |
| rolling_training_mtapsp_binary.csv | MTAPSP | WF-PD binary |
| rolling_training_mtapsp_multi.csv | MTAPSP | 4-class |

---

## Plot Files

### binary_plot.png
Accuracy progression for **WF-PD binary** classification across all three models.

### multi_plot.png
Accuracy progression for **4-class multiclass** classification across all three models.

### combined_accuracy_plot.png
Combined comparison showing all models and both task types.

---

## Notebook

### result_rolling.ipynb
Jupyter notebook for generating plots from rolling CSV results.

---

## Expected Accuracy Ranges

Based on controlled implementation:

| Prediction Point | Binary (WF-PD) | Multiclass |
|------------------|----------------|------------|
| Day 1 (Week 0) | ~64% | ~56% |
| Day 70 (Week 10) | 81-84% | 64-65% |
| Day 140 (Week 20) | 87-90% | 68-69% |
| Day 210 (Week 30) | ~92% | 71-72% |
| Day 266 (Week 38) | ~93% | 72-74% |
