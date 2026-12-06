[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_11_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_11_Report.docx)

# Experiment 11: Active Contour (Snake) Segmentation of Anatomical Boundaries

![Domain](https://img.shields.io/badge/Domain-Deformable%20Models%20%26%20Variational%20Segmentation-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Brain%20MRI%20·%20Head%20CT%20Skull%20Extraction-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Parametric **Active Contours (Kass-Witkin-Terzopoulos Snakes)** and region-based **Chan-Vese** level sets deform smooth closed curves under competing internal elasticity/rigidity forces and external image attraction potentials. This enables coherent anatomical boundary tracking even across **gapped or broken edges** where pixel-wise methods fail.

### Core Mathematical Formulation
$$E_{\text{snake}} = \int_{0}^{1} \Big[\underbrace{\tfrac{1}{2}\big(\alpha |v'(s)|^2 + \beta |v''(s)|^2\big)}_{E_{\text{internal}}} + \underbrace{E_{\text{ext}}(v(s))}_{-\gamma|\nabla(G_\sigma * I)|^2}\Big]\,ds$$

*Kass-Witkin-Terzopoulos variational energy functional balancing contour tension ($\alpha$), bending stiffness ($\beta$), and gradient attraction.*

---

## 2. Visual Results Showcase

![Active Contour evolution converging smoothly onto the anatomical boundary with monotonic energy decay.](Outputs/Python/exp11_benchmark_clinical_comparison.png)
*Active Contour evolution converging smoothly onto the anatomical boundary with monotonic energy decay.*

![Stiffness-regulated bridging across a synthetically gapped anatomical boundary.](Outputs/Python/exp11_task_11_3_broken_boundary.png)
*Stiffness-regulated bridging across a synthetically gapped anatomical boundary.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Iterative Energy Minimization & Overlap Convergence (`Tables/exp11_benchmark_summary_py.csv`)**

| Iteration | E internal | E external | E total | DSC | Jaccard IoU | Segmented Area | Ground Truth Area |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.26 | -72.38 | -72.11 | 0.5628 | 0.3916 | 4525 | 1772 |
| 15 | 0.2 | -88.57 | -88.36 | 0.6946 | 0.5321 | 3330 | 1772 |
| 40 | 0.14 | -98.37 | -98.23 | 0.8701 | 0.7701 | 2301 | 1772 |
| 80 | 0.11 | -99.91 | -99.8 | 0.9672 | 0.9365 | 1890 | 1772 |
| 120 | 0.11 | -99.99 | -99.88 | 0.9738 | 0.9489 | 1816 | 1772 |

### Key Engineering Insights
- Total contour energy decreases monotonically across iterations while **Dice overlap climbs smoothly** toward ground-truth convergence.
- Higher bending rigidity ($\beta$) allows parametric snakes to **bridge missing edge segments** without leaking out through boundary gaps.
- Under heavy noise, **region-based Chan-Vese** outperforms pure gradient-driven snakes by integrating global interior/exterior statistics.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_11_Report.pdf](Report/Experiment_11_Report.pdf) · [Experiment_11_Report.docx](Report/Experiment_11_Report.docx) |
| **Python Implementation** | [`example_01_snake_benchmark.py`](Python/example_01_snake_benchmark.py), [`experiment_11.py`](Python/experiment_11.py), [`run_all.py`](Python/run_all.py), [`task_11_1_alpha_beta_sensitivity.py`](Python/task_11_1_alpha_beta_sensitivity.py), [`task_11_2_capture_range_radius.py`](Python/task_11_2_capture_range_radius.py), [`task_11_3_broken_boundary_bridging.py`](Python/task_11_3_broken_boundary_bridging.py), [`task_11_4_edge_vs_chan_vese_noise.py`](Python/task_11_4_edge_vs_chan_vese_noise.py), [`task_11_5_head_ct_skull_extraction.py`](Python/task_11_5_head_ct_skull_extraction.py) |
| **MATLAB Implementation** | [`example_01_snake_benchmark.m`](MATLAB/example_01_snake_benchmark.m), [`experiment_11.m`](MATLAB/experiment_11.m), [`run_all.m`](MATLAB/run_all.m), [`task_11_1_alpha_beta_sensitivity.m`](MATLAB/task_11_1_alpha_beta_sensitivity.m), [`task_11_2_capture_range_radius.m`](MATLAB/task_11_2_capture_range_radius.m), [`task_11_3_broken_boundary_bridging.m`](MATLAB/task_11_3_broken_boundary_bridging.m), [`task_11_4_edge_vs_chan_vese_noise.m`](MATLAB/task_11_4_edge_vs_chan_vese_noise.m), [`task_11_5_head_ct_skull_extraction.m`](MATLAB/task_11_5_head_ct_skull_extraction.m) |
| **Quantitative Data (CSV)** | [`exp11_benchmark_summary_matlab.csv`](Tables/exp11_benchmark_summary_matlab.csv), [`exp11_benchmark_summary_py.csv`](Tables/exp11_benchmark_summary_py.csv), [`exp11_task_11_1_alpha_beta.csv`](Tables/exp11_task_11_1_alpha_beta.csv), [`exp11_task_11_1_alpha_beta_matlab.csv`](Tables/exp11_task_11_1_alpha_beta_matlab.csv), [`exp11_task_11_2_capture_range.csv`](Tables/exp11_task_11_2_capture_range.csv), [`exp11_task_11_2_capture_range_matlab.csv`](Tables/exp11_task_11_2_capture_range_matlab.csv) *(+6 more in [`Tables/`](Tables/))*  |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_11.py`](Tests/test_experiment_11.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_11/` directory:

```bash
cd Experiment_11

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
# Run automated verification suite
python Tests/test_experiment_11.py
```

---

<p align="center">
  [← Experiment 10](../Experiment_10/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 12 →](../Experiment_12/README.md)
</p>
