[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_03_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_03_Report.docx)

# Experiment 03: Image Smoothing of Medical Images Using Mean and Gaussian Filters

![Domain](https://img.shields.io/badge/Domain-Spatial--Domain%20Linear%20Denoising-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Brain%20MRI%20·%20Low--Dose%20CT-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Electronic thermal noise and low-dose photon starvation degrade contrast-to-noise ratio (CNR) in clinical scans. This module contrasts uniform **Box/Mean kernels** against isotropic **2-D Gaussian kernels** across kernel scales and boundary padding modes, quantifying the fundamental trade-off between background noise suppression and anatomical edge blurring.

### Core Mathematical Formulation
$$G_\sigma(x, y) = \frac{1}{2\pi\sigma^2}\exp\!\left(-\frac{x^2 + y^2}{2\sigma^2}\right), \qquad \text{CNR} = \frac{|\mu_{\text{signal}} - \mu_{\text{bg}}|}{\sigma_{\text{air}}}$$

*2-D isotropic Gaussian smoothing kernel and clinical Contrast-to-Noise Ratio (CNR) metric.*

---

## 2. Visual Results Showcase

![Spatial smoothing benchmark comparing noisy baseline, Mean filtering, and Gaussian filtering.](Figures/exp03_example_01_filtering_benchmark_py.png)
*Spatial smoothing benchmark comparing noisy baseline, Mean filtering, and Gaussian filtering.*

![1-D anatomical edge intensity profiles illustrating blur transition widths across filter kernels.](Figures/exp03_task_3_5_edge_profile_py.png)
*1-D anatomical edge intensity profiles illustrating blur transition widths across filter kernels.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Denoising Performance & Clinical CNR Benchmark (`Tables/task_3_4_smoothing_benchmark_summary.csv`)**

| Method | PSNR dB | SSIM | CNR | Signal Mean | Background Mean | Air Noise StdDev | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Noisy Baseline | 24.36 | 0.3372 | 0.72 | 23.67 | 7.11 | 10.29 | Needs Clinical Review |
| Mean Filter 5x5 | 30.29 | 0.6826 | 1.38 | 23.71 | 7.09 | 2.18 | Good to Go |
| Gaussian Filter 5x5 (sig=1.2) | 31.46 | 0.6848 | 1.27 | 23.71 | 7.11 | 2.68 | Good to Go |

### Key Engineering Insights
- Smoothing elevates **PSNR from 24.36 dB to >30 dB** and nearly doubles clinical **CNR (0.72 -> 1.38+)**.
- **Gaussian kernels** eliminate the directional ringing and blocky step artifacts introduced by uniform box averaging.
- Symmetric/replicate boundary padding prevents artificial dark borders along the field-of-view perimeter.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_03_Report.pdf](Report/Experiment_03_Report.pdf) · [Experiment_03_Report.docx](Report/Experiment_03_Report.docx) |
| **Python Implementation** | [`example_01.py`](Python/example_01.py), [`experiment_03.py`](Python/experiment_03.py), [`run_all.py`](Python/run_all.py), [`task_3_1.py`](Python/task_3_1.py), [`task_3_2.py`](Python/task_3_2.py), [`task_3_3.py`](Python/task_3_3.py), [`task_3_4.py`](Python/task_3_4.py), [`task_3_5.py`](Python/task_3_5.py) |
| **MATLAB Implementation** | [`example_01.m`](MATLAB/example_01.m), [`experiment_03.m`](MATLAB/experiment_03.m), [`run_all.m`](MATLAB/run_all.m), [`task_3_1.m`](MATLAB/task_3_1.m), [`task_3_2.m`](MATLAB/task_3_2.m), [`task_3_3.m`](MATLAB/task_3_3.m), [`task_3_4.m`](MATLAB/task_3_4.m), [`task_3_5.m`](MATLAB/task_3_5.m) |
| **Quantitative Data (CSV)** | [`task_3_4_smoothing_benchmark_summary.csv`](Tables/task_3_4_smoothing_benchmark_summary.csv) |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_03.py`](Tests/test_experiment_03.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_03/` directory:

```bash
cd Experiment_03

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
# Run automated verification suite
python Tests/test_experiment_03.py
```

---

<p align="center">
  [← Experiment 02](../Experiment_02/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 04 →](../Experiment_04/README.md)
</p>
