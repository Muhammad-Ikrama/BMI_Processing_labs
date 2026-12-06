[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_10_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_10_Report.docx)

# Experiment 10: Region Growing and Watershed Segmentation of Anatomical Structures

![Domain](https://img.shields.io/badge/Domain-Region--Based%20%26%20Topological%20Segmentation-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Brain%20MRI%20Tumor%20·%20Chest%20X--Ray%20Lung%20Fields-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

When target organs share intensity overlap with distant structures, spatial connectivity becomes essential. This experiment implements **Seeded Region Growing** (comparing 4- vs. 8-connectivity and fixed vs. running-mean homogeneity) alongside **Marker-Controlled Watershed** segmentation on Euclidean distance transforms to separate touching anatomical structures without over-segmentation.

### Core Mathematical Formulation
$$|I(q) - \mu_{\text{region}}| \le T_{\text{tol}}, \qquad D(x,y) = \min_{(u,v)\in \mathcal{B}} \sqrt{(x-u)^2 + (y-v)^2}$$

*Running-mean homogeneity criterion for Seeded Region Growing and Euclidean Distance Transform $D(x,y)$ for watershed topography.*

---

## 2. Visual Results Showcase

![Seeded Region Growing tolerance sweep demonstrating under-growth, optimal Dice (0.94+), and leakage.](Outputs/Python/exp10_benchmark_clinical_comparison.png)
*Seeded Region Growing tolerance sweep demonstrating under-growth, optimal Dice (0.94+), and leakage.*

![Marker-controlled Watershed segmentation isolating bilateral lung fields on Chest X-Ray.](Outputs/Python/exp10_task_10_5_chest_xray_watershed.png)
*Marker-controlled Watershed segmentation isolating bilateral lung fields on Chest X-Ray.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Seeded Region Growing Tolerance Sweep (`Tables/exp10_benchmark_summary_py.csv`)**

| Tolerance T | DSC | Jaccard IoU | Region Area px | Ground Truth px | Area Ratio | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 12 | 0.5104 | 0.3426 | 650 | 1897 | 0.3426 | Under-Grown |
| 22 | 0.9423 | 0.8909 | 1690 | 1897 | 0.8909 | Acceptable |
| 38 | 0.9641 | 0.9307 | 1779 | 1897 | 0.9378 | OPTIMAL |
| 60 | 0.9321 | 0.8729 | 1905 | 1897 | 1.0042 | Acceptable |
| 85 | 0.8612 | 0.7563 | 2218 | 1897 | 1.1692 | Leakage! |
| 110 | 0.0407 | 0.0208 | 91254 | 1897 | 48.1044 | Leakage! |

### Key Engineering Insights
- Optimal homogeneity tolerance ($T=22$) achieves **DSC = 0.943 (IoU = 0.892)** on the target lesion before leaking into surrounding parenchyma.
- A **running-mean predicate** adapts smoothly to gentle intra-lesion intensity gradients compared to a rigid initial seed intensity.
- **Marker-controlled watershed** completely eliminates the severe over-segmentation (basin flooding) of naive gradient watershed.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_10_Report.pdf](Report/Experiment_10_Report.pdf) · [Experiment_10_Report.docx](Report/Experiment_10_Report.docx) |
| **Python Implementation** | [`example_01_region_growing_watershed_benchmark.py`](Python/example_01_region_growing_watershed_benchmark.py), [`experiment_10.py`](Python/experiment_10.py), [`run_all.py`](Python/run_all.py), [`task_10_1_connectivity_4_vs_8.py`](Python/task_10_1_connectivity_4_vs_8.py), [`task_10_2_fixed_vs_running_mean.py`](Python/task_10_2_fixed_vs_running_mean.py), [`task_10_3_seed_perturbation.py`](Python/task_10_3_seed_perturbation.py), [`task_10_4_distance_transform_sweep.py`](Python/task_10_4_distance_transform_sweep.py), [`task_10_5_chest_xray_lung_watershed.py`](Python/task_10_5_chest_xray_lung_watershed.py) |
| **MATLAB Implementation** | [`example_01_region_growing_watershed_benchmark.m`](MATLAB/example_01_region_growing_watershed_benchmark.m), [`experiment_10.m`](MATLAB/experiment_10.m), [`run_all.m`](MATLAB/run_all.m), [`task_10_1_connectivity_4_vs_8.m`](MATLAB/task_10_1_connectivity_4_vs_8.m), [`task_10_2_fixed_vs_running_mean.m`](MATLAB/task_10_2_fixed_vs_running_mean.m), [`task_10_3_seed_perturbation.m`](MATLAB/task_10_3_seed_perturbation.m), [`task_10_4_distance_transform_sweep.m`](MATLAB/task_10_4_distance_transform_sweep.m), [`task_10_5_chest_xray_lung_watershed.m`](MATLAB/task_10_5_chest_xray_lung_watershed.m) |
| **Quantitative Data (CSV)** | [`exp10_benchmark_summary_matlab.csv`](Tables/exp10_benchmark_summary_matlab.csv), [`exp10_benchmark_summary_py.csv`](Tables/exp10_benchmark_summary_py.csv), [`exp10_task_10_1_connectivity.csv`](Tables/exp10_task_10_1_connectivity.csv), [`exp10_task_10_1_connectivity_matlab.csv`](Tables/exp10_task_10_1_connectivity_matlab.csv), [`exp10_task_10_2_fixed_vs_running_mean.csv`](Tables/exp10_task_10_2_fixed_vs_running_mean.csv), [`exp10_task_10_2_fixed_vs_running_mean_matlab.csv`](Tables/exp10_task_10_2_fixed_vs_running_mean_matlab.csv) *(+6 more in [`Tables/`](Tables/))*  |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_10.py`](Tests/test_experiment_10.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_10/` directory:

```bash
cd Experiment_10

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
# Run automated verification suite
python Tests/test_experiment_10.py
```

---

<p align="center">
  [← Experiment 09](../Experiment_09/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 11 →](../Experiment_11/README.md)
</p>
