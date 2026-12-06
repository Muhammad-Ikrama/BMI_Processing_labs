[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_08_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_08_Report.docx)

# Experiment 08: Global and Adaptive Thresholding Techniques (Otsu's Method)

![Domain](https://img.shields.io/badge/Domain-Intensity--Based%20Segmentation-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Brain%20MRI%20·%20RF%20Bias--Field%20Corrupted%20Scans-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Automated separation of anatomical foreground from background is foundational to quantitative volumetry. While **Otsu's method** analytically maximizes between-class variance for bimodal histograms, **MRI RF coil bias fields** introduce slow illumination gradients that break global thresholds — motivating **local adaptive thresholding** and **Multi-Otsu** tissue stratification.

### Core Mathematical Formulation
$$\sigma_B^2(t) = \omega_0(t)\,\omega_1(t)\left[\mu_0(t) - \mu_1(t)\right]^2, \qquad T_{\text{local}}(x,y) = \mu_{W}(x,y) - C$$

*Otsu's between-class variance maximization objective and local adaptive mean thresholding offset by constant $C$.*

---

## 2. Visual Results Showcase

![Global Fixed, ISODATA, Otsu, and Local Adaptive segmentation benchmark on clinical MRI.](Outputs/Python/exp08_benchmark_clinical_comparison.png)
*Global Fixed, ISODATA, Otsu, and Local Adaptive segmentation benchmark on clinical MRI.*

![Failure mode analysis of global Otsu under MRI RF inhomogeneity vs. local adaptive recovery.](Outputs/Python/exp08_task_8_3_rf_bias_failure.png)
*Failure mode analysis of global Otsu under MRI RF inhomogeneity vs. local adaptive recovery.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Thresholding Segmentation Accuracy (Dice & Jaccard) (`Tables/exp08_benchmark_summary_py.csv`)**

| Method | Cutoff T | Dice DSC | Jaccard IoU | FG Area Pct |
| --- | --- | --- | --- | --- |
| Fixed Global (T=115) | 115.0 | 0.2952 | 0.1732 | 3.62 |
| Isodata Global (T=71) | 70.6 | 0.4576 | 0.2967 | 8.19 |
| Otsu Global (T*=70) | 70.0 | 0.4619 | 0.3003 | 8.34 |
| Adaptive Mean (35x35) | 32.5 | 0.8565 | 0.749 | 21.44 |
| Adaptive Gaussian (35x35) | 32.5 | 0.8748 | 0.7775 | 15.93 |
| Sauvola Local (k=0.20) | 23.4 | 0.693 | 0.5302 | 33.81 |

### Key Engineering Insights
- Custom from-scratch **Otsu** implementation matches native library thresholds to exact integer precision.
- Under strong **RF bias fields**, global thresholding collapses while local adaptive windows track spatial illumination drift.
- **Multi-Otsu** ($K=3,4$) cleanly partitions CSF, gray matter, white matter, and hyperintense pathology.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_08_Report.pdf](Report/Experiment_08_Report.pdf) · [Experiment_08_Report.docx](Report/Experiment_08_Report.docx) |
| **Python Implementation** | [`example_01_global_adaptive_benchmark.py`](Python/example_01_global_adaptive_benchmark.py), [`experiment_08.py`](Python/experiment_08.py), [`run_all.py`](Python/run_all.py), [`task_8_1_custom_otsu.py`](Python/task_8_1_custom_otsu.py), [`task_8_2_isodata_convergence.py`](Python/task_8_2_isodata_convergence.py), [`task_8_3_rf_bias_failure.py`](Python/task_8_3_rf_bias_failure.py), [`task_8_4_adaptive_param_sweep.py`](Python/task_8_4_adaptive_param_sweep.py), [`task_8_5_multi_otsu.py`](Python/task_8_5_multi_otsu.py) |
| **MATLAB Implementation** | [`example_01_global_adaptive_benchmark.m`](MATLAB/example_01_global_adaptive_benchmark.m), [`experiment_08.m`](MATLAB/experiment_08.m), [`run_all.m`](MATLAB/run_all.m), [`task_8_1_custom_otsu.m`](MATLAB/task_8_1_custom_otsu.m), [`task_8_2_isodata_convergence.m`](MATLAB/task_8_2_isodata_convergence.m), [`task_8_3_rf_bias_failure.m`](MATLAB/task_8_3_rf_bias_failure.m), [`task_8_4_adaptive_param_sweep.m`](MATLAB/task_8_4_adaptive_param_sweep.m), [`task_8_5_multi_otsu.m`](MATLAB/task_8_5_multi_otsu.m) |
| **Quantitative Data (CSV)** | [`exp08_benchmark_summary_matlab.csv`](Tables/exp08_benchmark_summary_matlab.csv), [`exp08_benchmark_summary_py.csv`](Tables/exp08_benchmark_summary_py.csv), [`exp08_task_8_1_otsu_metrics.csv`](Tables/exp08_task_8_1_otsu_metrics.csv), [`exp08_task_8_1_otsu_metrics_matlab.csv`](Tables/exp08_task_8_1_otsu_metrics_matlab.csv), [`exp08_task_8_2_isodata_convergence.csv`](Tables/exp08_task_8_2_isodata_convergence.csv), [`exp08_task_8_2_isodata_convergence_matlab.csv`](Tables/exp08_task_8_2_isodata_convergence_matlab.csv) *(+6 more in [`Tables/`](Tables/))*  |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_08.py`](Tests/test_experiment_08.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_08/` directory:

```bash
cd Experiment_08

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
# Run automated verification suite
python Tests/test_experiment_08.py
```

---

<p align="center">
  [← Experiment 07](../Experiment_07/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 09 →](../Experiment_09/README.md)
</p>
