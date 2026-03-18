# OULAD Literature: Data Leakage & Results Synthesis

## File Reference

| Method | Authors | File Name | Audit |
|--------|---------|-----------|-------|
| TransformerEncoder | Kusumawardani & Alfarozi | `TransformerEncoder_Kusumawardani2023.pdf` | `TransformerEncoder_Kusumawardani2023_audit.md` |
| MTAPSP | Shou et al. | `MTAPSP_Shou2024.pdf` | `MTAPSP_Shou2024_audit.md` |
| ESN-MAXOUT | Shaik et al. | `ESN-MAXOUT_Shaik2025.pdf` | `ESN-MAXOUT_Shaik2025_audit.md` |
| CATBoost | Alruwais & Zakariah | `CATBoost_Engagement_Alruwais2023.pdf` | `CATBoost_Engagement_Alruwais2023_audit.md` |
| APP-DGNN | Huang & Zeng | `APP-DGNN_Huang2024.pdf` | `APP-DGNN_Huang2024_audit.md` |
| APP-TGN | Huang & Chen | `APP-TGN_HuangChen2024.pdf` | `APP-TGN_HuangChen2024_audit.md` |
| CustomNN+XAI | Ujkani et al. | `CustomNN_XAI_Ujkani2024.pdf` | `CustomNN_XAI_Ujkani2024_audit.md` |
| RandomForest | Balabied & Eid | `RandomForest_Balabied2023.pdf` | `RandomForest_Balabied2023_audit.md` |
| Hybrid2DCNN | Poudyal et al. | `Hybrid2DCNN_Poudyal2022.pdf` | `Hybrid2DCNN_Poudyal2022_audit.md` |
| SMFSOP | Hassan et al. | `SMFSOP_Hassan2023.pdf` | `SMFSOP_Hassan2023_audit.md` |
| RNN-LSTM-ML | Kukkar et al. | `RNN-LSTM-ML_Kukkar2024.pdf` | `RNN-LSTM-ML_Kukkar2024_audit.md` |
| HDL | Masood et al. | `HDL_Masood2024.pdf` | `HDL_Masood2024_audit.md` |
| ANN-LSTM | Al-azazi & Ghurab | `ANN-LSTM_Al-azazi2023.pdf` | `ANN-LSTM_Al-azazi2023_audit.md` |
| Study-GNN | Li et al. | `Study-GNN_Li2022.pdf` | `Study-GNN_Li2022_audit.md` |

---

## Papers Reviewed

| Paper | Year | Task | Leakage Risk | Best Acc | Key Leakage Issue |
|-------|------|------|--------------|----------|-------------------|
| Kusumawardani & Alfarozi (Transformer Encoder) | 2023 | Binary (W-PD, F-PD, WF-PD) | **Medium** | 93-98% (end) | Student overlap possible |
| Shou et al. (MTAPSP) | 2024 | Binary + Multiclass | **Medium** | 99.08% (W-PD), 74% (4-class) | 91% at 20% is suspicious |
| Shaik et al. (ESN-MAXOUT) | 2025 | 4-class | **HIGH** | 99.12% | Uses `date_unregistration` + `final_score` |
| Alruwais & Zakariah (CATBoost) | 2023 | Binary engagement | **HIGH** | 92.23% | No temporal cutoff, circular label |
| Huang & Zeng (APP-DGNN) | 2024 | Binary (P/F, P/W) | **HIGH** | 90.18% | Uses `final_result` as feature! |
| Huang & Chen (APP-TGN) | 2024 | Binary (P/F, P/W) | **Medium** | 83.22% | Random split without student grouping |
| Ujkani et al. (Custom NN) | 2024 | Binary + 4-class | **HIGH** | 94% | Uses `date_unregistration` |
| Balabied & Eid (Random Forest) | 2023 | Binary | **HIGH** | 90% | No temporal cutoff defined |
| Poudyal et al. (Hybrid 2D CNN) | 2022 | Binary | **HIGH** | 88% | No temporal cutoff, features unlisted |
| Hassan et al. (SMFSOP) | 2023 | Binary | **HIGH** | 92% | No OULAD preprocessing details |
| Kukkar et al. (RNN+LSTM+ML) | 2024 | Binary | **HIGH** | 96.78% | Uses `unregistration_date` + excludes Withdrawn |
| Masood et al. (HDL) | 2024 | 4-class | **HIGH** | 95.67% | No explicit temporal filtering |
| Al-azazi & Ghurab (ANN-LSTM) | 2023 | 4-class | **Medium** | 72% (end) | Student grouping unclear |
| Li et al. (Study-GNN) | 2022 | Binary (P/F, P/W) | **HIGH** | 85-92% | No temporal filtering for early prediction |

**Summary:** 11 of 14 papers have HIGH leakage risk. 3 papers (Transformer Encoder, APP-TGN, ANN-LSTM) have Medium risk with reasonably documented methodology.

---

## Results Comparison

### Cross-Paper Performance by Leakage Risk

| Risk Level | Papers | Typical Accuracy | Notes |
|------------|--------|------------------|-------|
| **HIGH** | 11 papers | 85-99% | Results likely inflated |
| **Medium** | 3 papers | 72-93% | More plausible results |
| **Reference (own)** | - | 64-93% (binary), 56-74% (multiclass) | No leakage, student-grouped |

### Multiclass (4-class: Pass/Fail/Withdrawn/Distinction)

| Paper | Method | Accuracy | F1 | Leakage Risk | Plausible? |
|-------|--------|----------|-----|--------------|------------|
| Shou et al. | MTAPSP | 74% | 73% | Medium | Yes - matches reference |
| Ujkani et al. | Custom NN | 94% | 0.92-0.99 | HIGH | **No** - uses unregistration_date |
| Shaik et al. | ESN-MAXOUT | 99.12% | 99.02% | HIGH | **No** - impossible without leakage |
| Masood et al. | HDL | 95.67% | 93.78% | HIGH | **No** - no temporal filtering |
| Al-azazi & Ghurab | ANN-LSTM | 72% | ~65% | Medium | Yes - plausible results |
| **Reference (Week 38)** | LSTM/Transformer | 72-74% | 66-68% | Low | Baseline |

### Binary Classification (Pass vs Fail/Withdrawn)

| Paper | Method | Pred Point | Accuracy | Leakage Risk | Plausible? |
|-------|--------|------------|----------|--------------|------------|
| Kusumawardani | Transformer | 20% | 77-84% | Medium | Yes |
| Kusumawardani | Transformer | 100% | 93-98% | Medium | Yes |
| Shou et al. | MTAPSP | 20% | 91-96% | Medium | **Suspicious** |
| Huang & Chen | APP-TGN | Semester | 77-83% | Medium | Yes |
| Huang & Zeng | APP-DGNN | Semester | 84-90% | HIGH | Uses `final_result` |
| Kukkar et al. | RNN+LSTM+RF | End | 96.78% | HIGH | **No** - uses unregistration |
| **Reference (Week 38)** | LSTM/Transformer | ~100% | 93% | Low | Baseline |

### Plausibility Assessment

| Paper | Reported Perf | Expected Range | Flag | Notes |
|-------|---------------|----------------|------|-------|
| ESN-MAXOUT (Shaik) | 99.12% | 70-85% | **SEVERE** | Near-perfect impossible |
| RNN+LSTM+RF (Kukkar) | 96.78% | 70-85% | **SEVERE** | Excludes Withdrawn + uses unreg date |
| HDL (Masood) | 95.67% | 70-85% | **SEVERE** | No temporal filtering documented |
| Custom NN (Ujkani) | 94% | 70-85% | **SEVERE** | Uses date_unregistration |
| CATBoost (Alruwais) | 92.23% | 70-85% | HIGH | Circular label definition |
| SMFSOP (Hassan) | 92% | 70-85% | HIGH | No preprocessing details |
| MTAPSP (Shou) early | 91-92% | 60-75% | HIGH | Too high for 20% data |
| APP-DGNN (Huang) | 90.18% | 75-85% | HIGH | Uses final_result as feature |
| Random Forest (Balabied) | 90% | 70-85% | HIGH | No temporal cutoff |
| Hybrid 2D CNN (Poudyal) | 88% | 70-85% | MODERATE | No temporal cutoff |
| APP-TGN (Huang & Chen) | 83.22% | 75-85% | OK | Reasonable |
| Transformer (Kusumawardani) | 77-84% early | 70-80% | OK | Reasonable |
| ANN-LSTM (Al-azazi) | 43-72% | 40-75% | OK | Reasonable day-wise progression |

---

## Common Data Leakage Patterns Found

### 1. Using `unregistration_date` as Feature (CRITICAL)
**Found in:** ESN-MAXOUT, Custom NN (Ujkani), RNN+LSTM+ML (Kukkar)

This is the most egregious error. The unregistration date is only known **after** a student withdraws. Using it to predict withdrawal is circular reasoning.

### 2. Using `final_result` as Feature (CRITICAL)
**Found in:** APP-DGNN (Huang & Zeng)

The prediction target itself was listed as an input feature in Table 3.

### 3. No Temporal Cutoff Specified
**Found in:** CATBoost, Random Forest, Hybrid 2D CNN, SMFSOP, HDL

Papers claim "early prediction" but never define when during the course predictions are made, or how features are filtered.

### 4. Circular Label Definitions
**Found in:** CATBoost (Alruwais)

"Engagement" label derived from final outcomes (distinction, pass, fail) without temporal separation.

### 5. Excluding Withdrawn Students
**Found in:** RNN+LSTM+ML (Kukkar)

Excluding the hardest-to-predict students artificially inflates accuracy.

### 6. Random Train/Test Split Without Student Grouping
**Found in:** Most papers (10/12)

Same student appearing in multiple presentations could leak information.

---

## Methodological Comparison

### Best Practices Observed

1. **Kusumawardani & Alfarozi (Transformer Encoder)**
   - Clear temporal cutoffs via attention masking
   - Multiple binary task definitions (W-PD, F-PD, WF-PD)
   - Intentionally excluded demographics to avoid bias
   - Code mentioned as available

2. **Huang & Chen (APP-TGN)**
   - Explicitly mentions avoiding future information leakage
   - Statistical significance testing (p-values)
   - Acknowledged limitations

3. **Al-azazi & Ghurab (ANN-LSTM)**
   - Day-wise temporal approach with clear cutoffs
   - Plausible accuracy progression (43% at Day 1 → 72% at Day 270)
   - Compares against multiple baselines
   - Results match expected ranges

### Worst Practices Found

1. **Shaik et al. (ESN-MAXOUT)**
   - SHAP analysis reveals `date_unregistration` as 2nd most important feature
   - `final_score` as top feature (likely target leakage)
   - 99%+ accuracy is implausible

2. **Huang & Zeng (APP-DGNN)**
   - `final_result` explicitly listed as input feature
   - All results are invalid

3. **Most papers**
   - No code availability
   - No random seeds
   - Insufficient preprocessing details

---

## Expected Performance Ranges (Reference Baseline)

Based on our implementation with proper temporal filtering and student-grouped splits:

| Prediction Point | Binary Accuracy | Binary F1 | Multiclass Accuracy | Multiclass F1 |
|------------------|-----------------|-----------|---------------------|---------------|
| Week 0 (start) | 64% | 64% | 56% | 37-39% |
| Week 10 | 81-84% | 81-84% | 64-65% | 55% |
| Week 20 | 87-90% | 87-90% | 68-69% | 59-61% |
| Week 30 | 92% | 92% | 71-72% | 62-67% |
| Week 38 (end) | 93% | 93% | 72-74% | 66-68% |

**Interpretation Guide:**
- Early prediction (weeks 0-10): 60-75% typical
- Mid-course (weeks 10-20): 75-85% reasonable
- Late prediction (weeks 20-30): 80-90% achievable
- End of course: 85-95% possible without leakage
- **>95% accuracy: Almost certainly indicates data leakage**

---

## Suspicious Patterns Identified

- [x] Paper with highest accuracy (ESN-MAXOUT, 99%) has most severe leakage
- [x] Papers claiming >95% accuracy universally have HIGH leakage risk
- [x] Simple baselines often outperformed by "complex" models by implausible margins (ESN-MAXOUT 99% vs documented baselines ~85%)
- [x] Results not reproducible - no code provided for 11/12 papers
- [x] Methodological details missing in papers with highest claims

---

## Recommendations for Your Implementation

Based on this review:

1. **Exclude `unregistration_date` from features** - This is a post-hoc variable that directly leaks the target.

2. **Implement strict temporal filtering:**
   - VLE clicks: Only include clicks before prediction cutoff day
   - Assessments: Only include assessments with `due_date < cutoff_day`
   - Submission dates: Only include submissions with `date_submitted < cutoff_day`

3. **Use student-level train/test splits** - Ensure no student appears in both train and test sets across any course presentation.

4. **Include Withdrawn students** - Excluding them inflates accuracy and defeats the purpose of early warning systems.

5. **Report at multiple prediction points** - Show how accuracy changes over time (e.g., 0%, 20%, 40%, 60%, 80%, 100%).

6. **Be skeptical of >90% accuracy claims** for early prediction - These likely involve methodological issues.

7. **Document your preprocessing explicitly** - List every feature, how it's aggregated, and what temporal filtering is applied.

---

## Confidence Assessment

**How reliable is this synthesis?**
- [x] All papers reviewed for same dataset (OULAD)
- [ ] All papers used same task definition (varies: binary vs multiclass, different class groupings)
- [ ] Prediction points aligned across papers (varies widely)
- [x] Enough detail available in most papers to identify leakage
- [x] Results variance is explained by methodology differences + leakage

**Limitations of this assessment:**
- Cannot verify implementations without running code (most unavailable)
- Publication bias toward positive results
- Our reference baseline is one implementation, not ground truth
- Some papers may have additional undocumented preprocessing

---

## Key Takeaways

1. **Most OULAD papers have serious methodological flaws.** 11 of 14 reviewed papers have HIGH data leakage risk.

2. **Accuracy >95% on OULAD almost certainly indicates leakage.** Our properly-controlled implementation achieves ~93% at end of course, ~65% at start.

3. **The most common leakage source is `unregistration_date`.** This variable directly reveals dropout timing.

4. **Reproducibility is extremely poor.** Only 1 paper mentions code availability.

5. **Three papers stand out as methodologically reasonable:**
   - Kusumawardani & Alfarozi (2023) - Transformer Encoder
   - Huang & Chen (2024) - APP-TGN
   - Al-azazi & Ghurab (2023) - ANN-LSTM

6. **Trust your own results over literature.** If your properly-controlled implementation shows lower accuracy than published papers, your results are more likely correct.
