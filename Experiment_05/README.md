[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_05_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_05_Report.docx)

# Experiment 05: Edge Detection in Medical Images Using Sobel, Prewitt, and Canny Operators

![Domain](https://img.shields.io/badge/Domain-Gradient%20Analysis%20%26%20Boundary%20Detection-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Brain%20MRI%20·%20Cranial%20CT%20·%20Radiography-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Delimitating cortical boundaries, skeletal margins, and lesion perimeters is a prerequisite for morphometry and surgical planning. This experiment benchmarks first-order directional derivative kernels (**Prewitt**, **Sobel**) against the multi-stage **Canny** pipeline (Gaussian smoothing, Non-Maximum Suppression, and Hysteresis Thresholding) using **Pratt's Figure of Merit (FOM)**.

### Core Mathematical Formulation
$$|\nabla I| = \sqrt{G_x^2 + G_y^2}, \quad \theta = \operatorname{atan2}(G_y, G_x), \qquad \text{FOM} = \frac{1}{\max(N_I, N_A)}\sum_{i=1}^{N_A} \frac{1}{1 + \alpha d_i^2}$$

*Gradient magnitude/orientation field and Pratt's Figure of Merit (FOM) for quantitative edge localization accuracy.*

---

## 2. Visual Results Showcase

![Comparative edge maps from Prewitt, Sobel, and Canny operators on clinical anatomy.](Figures/exp05_example_01_benchmark_py.png)
*Comparative edge maps from Prewitt, Sobel, and Canny operators on clinical anatomy.*

![Step-by-step Non-Maximum Suppression (NMS) thinning thick gradient ridges to 1-pixel contours.](Figures/exp05_task_5_3_manual_nms_py.png)
*Step-by-step Non-Maximum Suppression (NMS) thinning thick gradient ridges to 1-pixel contours.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Edge Operator Localization & Thinning Benchmark (`Tables/task_5_5_edge_benchmark_summary.csv`)**

| Operator | Edge Pixels | Edge Density pct | Pratts FOM | Mean Skeleton Width px | Thinning Efficiency pct |
| --- | --- | --- | --- | --- | --- |
| Prewitt Operator | 67679 | 25.82 | 0.7963 | 4.2 | 0.0 |
| Sobel Operator | 68261 | 26.04 | 0.793 | 3.8 | 0.0 |
| Canny Edge Detector | 19266 | 7.35 | 0.9251 | 1.0 | 71.8 |

### Key Engineering Insights
- **Prewitt** and **Sobel** produce thick gradient ridges (mean skeleton width ~3.8–4.2 px) susceptible to noise false positives.
- **Non-Maximum Suppression (NMS)** + **dual-threshold hysteresis** in Canny collapses boundaries to continuous 1-pixel skeletons.
- Pre-smoothing with a calibrated Gaussian prior to differentiation is critical for stable clinical edge detection.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_05_Report.pdf](Report/Experiment_05_Report.pdf) · [Experiment_05_Report.docx](Report/Experiment_05_Report.docx) |
| **Python Implementation** | [`example_01.py`](Python/example_01.py), [`experiment_05.py`](Python/experiment_05.py), [`run_all.py`](Python/run_all.py), [`task_5_1.py`](Python/task_5_1.py), [`task_5_2.py`](Python/task_5_2.py), [`task_5_3.py`](Python/task_5_3.py), [`task_5_4.py`](Python/task_5_4.py), [`task_5_5.py`](Python/task_5_5.py) |
| **MATLAB Implementation** | [`example_01.m`](MATLAB/example_01.m), [`experiment_05.m`](MATLAB/experiment_05.m), [`run_all.m`](MATLAB/run_all.m), [`task_5_1.m`](MATLAB/task_5_1.m), [`task_5_2.m`](MATLAB/task_5_2.m), [`task_5_3.m`](MATLAB/task_5_3.m), [`task_5_4.m`](MATLAB/task_5_4.m), [`task_5_5.m`](MATLAB/task_5_5.m) |
| **Quantitative Data (CSV)** | [`task_5_5_edge_benchmark_summary.csv`](Tables/task_5_5_edge_benchmark_summary.csv) |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_05.py`](Tests/test_experiment_05.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_05/` directory:

```bash
cd Experiment_05

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
# Run automated verification suite
python Tests/test_experiment_05.py
```

---

<p align="center">
  [← Experiment 04](../Experiment_04/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 06 →](../Experiment_06/README.md)
</p>
