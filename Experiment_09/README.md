[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_09_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_09_Report.docx)

# Experiment 09: Morphological Image Processing for Medical Mask Refinement

![Domain](https://img.shields.io/badge/Domain-Mathematical%20Morphology%20%26%20Post--Processing-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Brain%20MRI%20Skull--Stripping%20·%20Binary%20Mask%20Refinement-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Raw binary segmentation masks inevitably contain isolated salt-noise islands, internal cavitations, and jagged margins. Using set-theoretic **Erosion, Dilation, Opening, Closing**, and **Morphological Gradient** operators with isotropic disk structuring elements, this module builds an end-to-end **automated brain skull-stripping** and mask-refinement pipeline.

### Core Mathematical Formulation
$$A \circ B = (A \ominus B) \oplus B, \qquad A \bullet B = (A \oplus B) \ominus B, \qquad \beta(A) = A - (A \ominus B)$$

*Morphological Opening (eliminates small islands), Closing (fills internal holes), and internal boundary extraction $\beta(A)$.*

---

## 2. Visual Results Showcase

![Progressive morphological mask refinement eliminating 800+ noise fragments and internal cavities.](Outputs/Python/exp09_benchmark_clinical_comparison.png)
*Progressive morphological mask refinement eliminating 800+ noise fragments and internal cavities.*

![Automated cranial MRI skull-stripping pipeline via morphological opening and largest connected component.](Outputs/Python/exp09_task_9_5_skull_stripping.png)
*Automated cranial MRI skull-stripping pipeline via morphological opening and largest connected component.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Mask Refinement Metrics: Dice, Connected Components & Hole Removal (`Tables/exp09_benchmark_summary_py.csv`)**

| Operation | Dice DSC | Jaccard IoU | CC Count | Hole Pixels | Area Pixels |
| --- | --- | --- | --- | --- | --- |
| Corrupted Mask | 0.2421 | 0.1377 | 836 | 26 | 5061 |
| Erosion (5x5 Disk) | 0.5278 | 0.3585 | 7 | 0 | 256 |
| Dilation (5x5 Disk) | 0.0486 | 0.0249 | 652 | 45 | 28678 |
| Opening (5x5 Disk) | 0.9516 | 0.9077 | 6 | 2 | 650 |
| Closing (5x5 Disk) | 0.2341 | 0.1326 | 768 | 0 | 5385 |
| Open + Close (5x5) | 0.9586 | 0.9205 | 5 | 0 | 663 |

### Key Engineering Insights
- Sequential **Opening -> Closing** collapses >800 scattered noise components down to the single anatomical target while filling internal holes.
- **Disk structuring elements** preserve isotropic curved anatomy, whereas square kernels introduce boxy corner distortions.
- Operation order is non-commutative: Opening-first removes spurious bridges before Closing seals true tissue cavities.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_09_Report.pdf](Report/Experiment_09_Report.pdf) · [Experiment_09_Report.docx](Report/Experiment_09_Report.docx) |
| **Python Implementation** | [`example_01_morphology_benchmark.py`](Python/example_01_morphology_benchmark.py), [`experiment_09.py`](Python/experiment_09.py), [`run_all.py`](Python/run_all.py), [`task_9_1_se_geometry_comparison.py`](Python/task_9_1_se_geometry_comparison.py), [`task_9_2_radius_sensitivity_sweep.py`](Python/task_9_2_radius_sensitivity_sweep.py), [`task_9_3_order_of_operations.py`](Python/task_9_3_order_of_operations.py), [`task_9_4_morphological_boundaries.py`](Python/task_9_4_morphological_boundaries.py), [`task_9_5_skull_stripping.py`](Python/task_9_5_skull_stripping.py) |
| **MATLAB Implementation** | [`example_01_morphology_benchmark.m`](MATLAB/example_01_morphology_benchmark.m), [`experiment_09.m`](MATLAB/experiment_09.m), [`run_all.m`](MATLAB/run_all.m), [`task_9_1_se_geometry_comparison.m`](MATLAB/task_9_1_se_geometry_comparison.m), [`task_9_2_radius_sensitivity_sweep.m`](MATLAB/task_9_2_radius_sensitivity_sweep.m), [`task_9_3_order_of_operations.m`](MATLAB/task_9_3_order_of_operations.m), [`task_9_4_morphological_boundaries.m`](MATLAB/task_9_4_morphological_boundaries.m), [`task_9_5_skull_stripping.m`](MATLAB/task_9_5_skull_stripping.m) |
| **Quantitative Data (CSV)** | [`exp09_benchmark_summary_matlab.csv`](Tables/exp09_benchmark_summary_matlab.csv), [`exp09_benchmark_summary_py.csv`](Tables/exp09_benchmark_summary_py.csv), [`exp09_task_9_1_se_geometry.csv`](Tables/exp09_task_9_1_se_geometry.csv), [`exp09_task_9_1_se_geometry_matlab.csv`](Tables/exp09_task_9_1_se_geometry_matlab.csv), [`exp09_task_9_2_radius_sweep.csv`](Tables/exp09_task_9_2_radius_sweep.csv), [`exp09_task_9_2_radius_sweep_matlab.csv`](Tables/exp09_task_9_2_radius_sweep_matlab.csv) *(+6 more in [`Tables/`](Tables/))*  |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_09.py`](Tests/test_experiment_09.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_09/` directory:

```bash
cd Experiment_09

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
# Run automated verification suite
python Tests/test_experiment_09.py
```

---

<p align="center">
  [← Experiment 08](../Experiment_08/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 10 →](../Experiment_10/README.md)
</p>
