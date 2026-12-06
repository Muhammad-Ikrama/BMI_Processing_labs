[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_02_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_02_Report.docx)

# Experiment 02: Histogram Computation and Equalization Techniques for Medical Image Contrast

![Domain](https://img.shields.io/badge/Domain-Intensity%20Transformations%20%26%20Contrast%20Enhancement-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Brain%20MRI%20·%20Chest%20X--Ray%20·%20Low--Contrast%20Radiography-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Raw diagnostic scans frequently occupy a narrow band of the available grayscale dynamic range due to acquisition dose limits or receiver coil sensitivity. **Global Histogram Equalization (GHE)** redistributes intensities via the cumulative distribution function (CDF), whereas **Contrast-Limited Adaptive Histogram Equalization (CLAHE)** enhances local soft-tissue boundaries while bounding background noise amplification.

### Core Mathematical Formulation
$$s_k = T(r_k) = (L - 1)\sum_{j=0}^{k} \frac{n_j}{M N}, \qquad p_{\text{clipped}}(k) = \min\!\left(p(k),\, \beta_{\text{clip}}\right) + \frac{E_{\text{excess}}}{L}$$

*Discrete CDF intensity mapping for Global Histogram Equalization and tile-wise clip-limit redistribution in CLAHE.*

---

## 2. Visual Results Showcase

![Head-to-head comparison of Original Scan, Global Histogram Equalization (GHE), and CLAHE.](Figures/example_02_ghe_vs_clahe_python.png)
*Head-to-head comparison of Original Scan, Global Histogram Equalization (GHE), and CLAHE.*

![CLAHE clip-limit sensitivity sweep balancing local anatomical contrast against noise floor.](Figures/task_2_4_clahe_clip_sensitivity_python.png)
*CLAHE clip-limit sensitivity sweep balancing local anatomical contrast against noise floor.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Quantitative Contrast Enhancement Benchmark (`Tables/task_2_5_contrast_benchmark_summary.csv`)**

| Metric | Original Scan | Global HE | CLAHE Clip20 |
| --- | --- | --- | --- |
| Mean_Brightness | 43.02 | 67.60 | 55.27 |
| RMS_Contrast | 47.66 | 83.46 | 61.89 |
| Information_Entropy_bits | 4.7026 | 4.6082 | 5.1594 |
| Background_Noise_Variance | 0.00 | 0.00 | 0.00 |
| Lung_ROI_Mean | 81.93 | 133.69 | 103.00 |
| Saturation_Percentage | 47.45 | 47.56 | 0.00 |

### Key Engineering Insights
- **GHE** maximizes global RMS contrast (47.66 -> 83.46) but over-brightens homogeneous background regions.
- **CLAHE** delivers balanced local contrast (RMS 61.89) without washing out fine cortical or pulmonary structures.
- Manual histogram and dual-axis CDF verification confirms exact bit-level agreement between MATLAB and Python pipelines.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_02_Report.pdf](Report/Experiment_02_Report.pdf) · [Experiment_02_Report.docx](Report/Experiment_02_Report.docx) |
| **Python Implementation** | [`example_01_histogram_cdf.py`](Python/example_01_histogram_cdf.py), [`example_02_ghe_vs_clahe.py`](Python/example_02_ghe_vs_clahe.py), [`experiment_02.py`](Python/experiment_02.py), [`run_all.py`](Python/run_all.py), [`task_2_1_manual_histogram.py`](Python/task_2_1_manual_histogram.py), [`task_2_2_dual_axis_cdf.py`](Python/task_2_2_dual_axis_cdf.py), [`task_2_3_global_histogram_equalization.py`](Python/task_2_3_global_histogram_equalization.py), [`task_2_4_clahe_clip_sensitivity.py`](Python/task_2_4_clahe_clip_sensitivity.py), [`task_2_5_multipanel_contrast_report.py`](Python/task_2_5_multipanel_contrast_report.py) |
| **MATLAB Implementation** | [`example_01_histogram_cdf.m`](MATLAB/example_01_histogram_cdf.m), [`example_02_ghe_vs_clahe.m`](MATLAB/example_02_ghe_vs_clahe.m), [`experiment_02.m`](MATLAB/experiment_02.m), [`run_all.m`](MATLAB/run_all.m), [`task_2_1_manual_histogram.m`](MATLAB/task_2_1_manual_histogram.m), [`task_2_2_dual_axis_cdf.m`](MATLAB/task_2_2_dual_axis_cdf.m), [`task_2_3_global_histogram_equalization.m`](MATLAB/task_2_3_global_histogram_equalization.m), [`task_2_4_clahe_clip_sensitivity.m`](MATLAB/task_2_4_clahe_clip_sensitivity.m), [`task_2_5_multipanel_contrast_report.m`](MATLAB/task_2_5_multipanel_contrast_report.m) |
| **Quantitative Data (CSV)** | [`task_2_5_contrast_benchmark_summary.csv`](Tables/task_2_5_contrast_benchmark_summary.csv) |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |


---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_02/` directory:

```bash
cd Experiment_02

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
```

---

<p align="center">
  [← Experiment 01](../Experiment_01/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 03 →](../Experiment_03/README.md)
</p>
