[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_13_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_13_Report.docx)

# Experiment 13: Gray Level Co-occurrence Matrix (GLCM) Texture Feature Extraction

![Domain](https://img.shields.io/badge/Domain-Radiomics%20%26%20Quantitative%20Texture%20Analysis-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Brain%20MRI%20Tumor%20Radiomics%20·%20Chest%20X--Ray%20Rib%20Anisotropy-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

First-order intensity histograms ignore spatial arrangement — two tissues can share identical mean brightness yet possess radically different micro-architecture. **Haralick GLCM features** (Contrast, Homogeneity, Energy, Entropy, Correlation) quantify second-order spatial heterogeneity to differentiate malignant lesions from normal parenchyma and measure directional bone anisotropy.

### Core Mathematical Formulation
$$\text{Contrast} = \sum_{i,j}(i-j)^2 P(i,j), \quad \text{Homogeneity} = \sum_{i,j}\frac{P(i,j)}{1+|i-j|}, \quad H = -\sum_{i,j} P(i,j)\log_2 P(i,j)$$

*Core Haralick second-order radiomics descriptors computed from the symmetric normalized joint co-occurrence matrix $P(i,j)$.*

---

## 2. Visual Results Showcase

![Clinical Brain MRI radiomics contrasting Normal White Matter, Cortical Folding, and Heterogeneous Tumor.](Figures/Figure_13_2_Clinical_Characterization.png)
*Clinical Brain MRI radiomics contrasting Normal White Matter, Cortical Folding, and Heterogeneous Tumor.*

![Whole-brain 2-D sliding-window parametric texture maps of GLCM Contrast and Shannon Entropy.](Figures/exp13_task_13_5_texture_maps.png)
*Whole-brain 2-D sliding-window parametric texture maps of GLCM Contrast and Shannon Entropy.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Multi-ROI Clinical GLCM Radiomics Profile (`Tables/exp13_benchmark_features.csv`)**

| Tissue ROI | Contrast | Homogeneity | Energy | Entropy bits | Correlation |
| --- | --- | --- | --- | --- | --- |
| Normal White Matter ROI | 0.4903 | 0.8281 | 0.1522 | 3.4353 | 0.8362 |
| Cortical Folding ROI | 0.3923 | 0.8615 | 0.1537 | 3.3381 | 0.868 |
| Heterogeneous Tumor ROI | 4.2226 | 0.6211 | 0.0485 | 5.7556 | 0.8309 |

### Key Engineering Insights
- Heterogeneous tumor tissue exhibits an **8.6x increase in GLCM Contrast** and **+2.32 bits higher Entropy** relative to normal white matter.
- Chest X-Ray posterior ribs demonstrate **10.80x directional anisotropy** ($C_{90^\circ}/C_{0^\circ}$) vs. isotropic lung parenchyma (0.72x).
- Requantizing 8-bit scans to **$N_g = 16$–$32$ gray levels** prevents severe matrix sparsity (>95% zeros at $N_g = 256$).

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_13_Report.pdf](Report/Experiment_13_Report.pdf) · [Experiment_13_Report.docx](Report/Experiment_13_Report.docx) |
| **Python Implementation** | [`benchmark_glcm.py`](Python/benchmark_glcm.py), [`experiment_13.py`](Python/experiment_13.py), [`task_13_1_synthetic_glcm.py`](Python/task_13_1_synthetic_glcm.py), [`task_13_2_distance_sweep.py`](Python/task_13_2_distance_sweep.py), [`task_13_3_directional_anisotropy.py`](Python/task_13_3_directional_anisotropy.py), [`task_13_4_quantization_tradeoff.py`](Python/task_13_4_quantization_tradeoff.py), [`task_13_5_texture_maps.py`](Python/task_13_5_texture_maps.py) |
| **MATLAB Implementation** | [`experiment_13.m`](MATLAB/experiment_13.m), [`task_13_1_synthetic_glcm.m`](MATLAB/task_13_1_synthetic_glcm.m), [`task_13_2_distance_sweep.m`](MATLAB/task_13_2_distance_sweep.m), [`task_13_3_directional_anisotropy.m`](MATLAB/task_13_3_directional_anisotropy.m), [`task_13_4_quantization_tradeoff.m`](MATLAB/task_13_4_quantization_tradeoff.m), [`task_13_5_texture_maps.m`](MATLAB/task_13_5_texture_maps.m) |
| **Quantitative Data (CSV)** | [`exp13_benchmark_features.csv`](Tables/exp13_benchmark_features.csv), [`exp13_task_13_1_glcm_counts.csv`](Tables/exp13_task_13_1_glcm_counts.csv), [`exp13_task_13_1_glcm_normalized.csv`](Tables/exp13_task_13_1_glcm_normalized.csv), [`exp13_task_13_1_summary.csv`](Tables/exp13_task_13_1_summary.csv), [`exp13_task_13_2_distance_sweep.csv`](Tables/exp13_task_13_2_distance_sweep.csv), [`exp13_task_13_3_directional_anisotropy.csv`](Tables/exp13_task_13_3_directional_anisotropy.csv) *(+2 more in [`Tables/`](Tables/))*  |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_13.py`](Tests/test_experiment_13.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_13/` directory:

```bash
cd Experiment_13

# Execute Python pipeline
python Python/experiment_13.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/experiment_13.m')"
# Run automated verification suite
python Tests/test_experiment_13.py
```

---

<p align="center">
  [← Experiment 12](../Experiment_12/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 14 →](../Experiment_14/README.md)
</p>
