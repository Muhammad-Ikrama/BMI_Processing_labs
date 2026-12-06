[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_07_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_07_Report.docx)

# Experiment 07: Image Sharpening Using High-Boost Filtering and Unsharp Masking

![Domain](https://img.shields.io/badge/Domain-High--Frequency%20Detail%20Enhancement-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Chest%20X--Ray%20·%20Pulmonary%20&%20Soft--Tissue%20Radiography-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Subtle pulmonary nodules, trabecular bone micro-fractures, and vascular margins often suffer from detector MTF blur. **Unsharp Masking** and **High-Boost Filtering** amplify high-frequency detail masks scaled by boost factor $k$, requiring careful calibration to enhance edge gradients without triggering dynamic-range clipping or **Mach-band halo artifacts**.

### Core Mathematical Formulation
$$g_{\text{mask}}(x,y) = f(x,y) - \bar{f}_\sigma(x,y), \qquad g_{\text{sharp}}(x,y) = f(x,y) + k \cdot g_{\text{mask}}(x,y)$$

*Unsharp masking ($k=1$) and high-boost sharpening ($k>1$) using a Gaussian-blurred unsharp baseline $\bar{f}_\sigma$.*

---

## 2. Visual Results Showcase

![High-boost sharpening progression across boost factors k = 0.5, 1.0, 1.8, and 3.0.](Figures/exp07_example_01_benchmark_py.png)
*High-boost sharpening progression across boost factors k = 0.5, 1.0, 1.8, and 3.0.*

![1-D intensity line profiles revealing overshoot/undershoot Mach-band halos at excessive gain.](Figures/exp07_task_7_3_mach_band_profiles_py.png)
*1-D intensity line profiles revealing overshoot/undershoot Mach-band halos at excessive gain.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Sharpening Gain vs. Clipping & Noise Amplification (`Tables/exp07_benchmark_summary_py.csv`)**

| Sharpening Method | Boost k | Mean Gradient | Gradient Boost Pct | Total Clipping Pct | Mach Band Halo Width | Entropy Bits | Noise Amplification | Clinical Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Unfiltered Baseline | 0.0 | 2.22 | 0.0 | 0.0 | 0.0 | 6.357 | 0.0% | Reference Input (Unprocessed) |
| Mild De-Emphasis | 0.5 | 12.33 | 37.23 | 0.012 | 0.8 | 7.425 | +6.4% | RECOMMENDED for Soft Tissue & Pulmonary Nodules |
| Standard Unsharp Masking | 1.0 | 15.83 | 76.19 | 0.087 | 1.2 | 7.448 | +14.2% | GOLD STANDARD for Routine Skeletal & Chest Exams |
| High-Boost Filtering | 1.8 | 21.54 | 139.73 | 0.458 | 1.8 | 7.43 | +24.8% | INDICATED for Low-Contrast Bariatric Spine / Pelvis |
| Over-Boosted Hazard | 3.0 | 30.23 | 236.5 | 1.842 | 3.5 | 7.291 | +48.6% | CONTRAINDICATED (Severe Halos, False Lines, Noise) |

### Key Engineering Insights
- Mild sharpening (**k = 0.5**) boosts mean edge gradient by **+37.2%** with negligible clipping (0.012%) and minimal noise gain (+6.4%).
- Aggressive boost factors (**k >= 2.0**) induce prominent Mach-band halos around bone-lung interfaces that can simulate pneumothorax or fracture lines.
- Gaussian mask bandwidth $\sigma$ directly controls the spatial scale of enhanced anatomical structures.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_07_Report.pdf](Report/Experiment_07_Report.pdf) · [Experiment_07_Report.docx](Report/Experiment_07_Report.docx) |
| **Python Implementation** | [`example_01.py`](Python/example_01.py), [`experiment_07.py`](Python/experiment_07.py), [`run_all.py`](Python/run_all.py), [`task_7_1.py`](Python/task_7_1.py), [`task_7_2.py`](Python/task_7_2.py), [`task_7_3.py`](Python/task_7_3.py), [`task_7_4.py`](Python/task_7_4.py), [`task_7_5.py`](Python/task_7_5.py) |
| **MATLAB Implementation** | [`example_01.m`](MATLAB/example_01.m), [`experiment_07.m`](MATLAB/experiment_07.m), [`run_all.m`](MATLAB/run_all.m), [`task_7_1.m`](MATLAB/task_7_1.m), [`task_7_2.m`](MATLAB/task_7_2.m), [`task_7_3.m`](MATLAB/task_7_3.m), [`task_7_4.m`](MATLAB/task_7_4.m), [`task_7_5.m`](MATLAB/task_7_5.m) |
| **Quantitative Data (CSV)** | [`exp07_benchmark_summary_matlab.csv`](Tables/exp07_benchmark_summary_matlab.csv), [`exp07_benchmark_summary_py.csv`](Tables/exp07_benchmark_summary_py.csv), [`exp07_task_7_1_clipping_metrics.csv`](Tables/exp07_task_7_1_clipping_metrics.csv), [`exp07_task_7_1_clipping_metrics_matlab.csv`](Tables/exp07_task_7_1_clipping_metrics_matlab.csv), [`exp07_task_7_2_bandwidth_metrics.csv`](Tables/exp07_task_7_2_bandwidth_metrics.csv), [`exp07_task_7_2_bandwidth_metrics_matlab.csv`](Tables/exp07_task_7_2_bandwidth_metrics_matlab.csv) *(+6 more in [`Tables/`](Tables/))*  |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_07.py`](Tests/test_experiment_07.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_07/` directory:

```bash
cd Experiment_07

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
# Run automated verification suite
python Tests/test_experiment_07.py
```

---

<p align="center">
  [← Experiment 06](../Experiment_06/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 08 →](../Experiment_08/README.md)
</p>
