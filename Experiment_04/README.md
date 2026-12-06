[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_04_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_04_Report.docx)

# Experiment 04: Noise Modeling and Removal Using Median and Adaptive Filters

![Domain](https://img.shields.io/badge/Domain-Non--Linear%20%26%20Adaptive%20Restoration-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Ultrasound%20·%20MRI%20·%20Corrupted%20Clinical%20Scans-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Linear low-pass filters fail catastrophically on **impulsive (salt-and-pepper) noise** and **multiplicative speckle**, smearing extreme outlier pixels into surrounding parenchyma. Order-statistic **Median** and **Adaptive Median Filters** reject high-density impulses while preserving sharp diagnostic boundaries and maintaining a high Edge Preservation Index (EPI).

### Core Mathematical Formulation
$$\hat{I}(x,y) = \operatorname{median}_{(s,t)\in S_{xy}} \{I(s,t)\}, \qquad \text{EPI} = \frac{\sum |\nabla \hat{I}|}{\sum |\nabla I_{\text{ref}}|}$$

*Non-linear spatial median estimator and Edge Preservation Index (EPI) quantifying structural fidelity.*

---

## 2. Visual Results Showcase

![Restoration of mixed-noise clinical scan comparing linear smoothing against median and adaptive filtering.](Figures/exp04_example_01_noise_filtering_py.png)
*Restoration of mixed-noise clinical scan comparing linear smoothing against median and adaptive filtering.*

![Adaptive Median Filter stress test under escalating impulse corruption densities.](Figures/exp04_task_4_4_adaptive_median_stress_py.png)
*Adaptive Median Filter stress test under escalating impulse corruption densities.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Noise Restoration Quality Metrics (`Tables/task_4_5_restoration_benchmark_summary.csv`)**

| Method | PSNR dB | SSIM | EPI | Background Noise Var | Status |
| --- | --- | --- | --- | --- | --- |
| Ground Truth Scan | ∞ | 1.0 | 1.0 | 0.09 | Reference |
| Mixed Noisy Baseline | 13.95 | 0.1393 | 0.0336 | 2126.91 | Clinical Failure |
| Linear Mean 5x5 | 23.91 | 0.4335 | 0.111 | 101.51 | Clinical Failure |
| Standard Median 3x3 | 33.68 | 0.8288 | 0.3785 | 7.67 | Good to Go |
| Adaptive Median AMF | 30.91 | 0.6585 | 0.2454 | 17.9 | Good to Go |

### Key Engineering Insights
- Under severe mixed corruption (**PSNR 13.95 dB, SSIM 0.139**), linear averaging smears impulses across tissue boundaries.
- **Adaptive Median Filtering** dynamically expands its window only around impulse pixels, preserving fine uncorrupted anatomy.
- Order-statistic filtering restores both structural similarity (SSIM) and high-frequency edge sharpness (EPI).

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_04_Report.pdf](Report/Experiment_04_Report.pdf) · [Experiment_04_Report.docx](Report/Experiment_04_Report.docx) |
| **Python Implementation** | [`example_01.py`](Python/example_01.py), [`experiment_04.py`](Python/experiment_04.py), [`run_all.py`](Python/run_all.py), [`task_4_1.py`](Python/task_4_1.py), [`task_4_2.py`](Python/task_4_2.py), [`task_4_3.py`](Python/task_4_3.py), [`task_4_4.py`](Python/task_4_4.py), [`task_4_5.py`](Python/task_4_5.py) |
| **MATLAB Implementation** | [`example_01.m`](MATLAB/example_01.m), [`experiment_04.m`](MATLAB/experiment_04.m), [`run_all.m`](MATLAB/run_all.m), [`task_4_1.m`](MATLAB/task_4_1.m), [`task_4_2.m`](MATLAB/task_4_2.m), [`task_4_3.m`](MATLAB/task_4_3.m), [`task_4_4.m`](MATLAB/task_4_4.m), [`task_4_5.m`](MATLAB/task_4_5.m) |
| **Quantitative Data (CSV)** | [`task_4_5_restoration_benchmark_summary.csv`](Tables/task_4_5_restoration_benchmark_summary.csv) |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_04.py`](Tests/test_experiment_04.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_04/` directory:

```bash
cd Experiment_04

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
# Run automated verification suite
python Tests/test_experiment_04.py
```

---

<p align="center">
  [← Experiment 03](../Experiment_03/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 05 →](../Experiment_05/README.md)
</p>
