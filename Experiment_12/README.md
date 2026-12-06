[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_12_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_12_Report.docx)

# Experiment 12: Rigid Registration of Multi-Modal Medical Images (PET-CT / PET-MRI)

![Domain](https://img.shields.io/badge/Domain-Multi--Modal%20Image%20Registration%20%26%20Fusion-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-PET--MRI%20·%20PET--CT%20Functional--Anatomical%20Fusion-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Combining functional metabolic activity (**PET**) with high-resolution structural anatomy (**MRI/CT**) requires accurate spatial alignment despite completely different intensity physics. Because direct intensity metrics like **MSE fail** across modalities, this module maximizes **Mutual Information (MI)** over 2-D rigid homogeneous transforms $(t_x, t_y, \theta)$.

### Core Mathematical Formulation
$$T(\theta, t_x, t_y) = \begin{bmatrix}\cos\theta & -\sin\theta & t_x \\ \sin\theta & \cos\theta & t_y \\ 0 & 0 & 1\end{bmatrix}, \qquad I(A; B) = H(A) + H(B) - H(A, B)$$

*2-D rigid Euclidean transformation matrix and Shannon Mutual Information $I(A;B)$ derived from the joint intensity histogram.*

---

## 2. Visual Results Showcase

![Multi-modal PET-MRI rigid registration aligning misaligned metabolic hotspot onto anatomical lesion.](Outputs/Python/exp12_benchmark_clinical_registration.png)
*Multi-modal PET-MRI rigid registration aligning misaligned metabolic hotspot onto anatomical lesion.*

![Joint intensity histogram dispersion before registration vs. sharp clustering after MI alignment.](Outputs/Python/exp12_benchmark_joint_histograms.png)
*Joint intensity histogram dispersion before registration vs. sharp clustering after MI alignment.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Multi-Modal Registration Convergence Metrics (`Tables/exp12_benchmark_summary_py.csv`)**

| Registration Stage | Pose Applied | Mutual Information MI | Normalized Cross Corr NCC | Mean Squared Error MSE | Tumor Hotspot DSC | Tumor Hotspot IoU |
| --- | --- | --- | --- | --- | --- | --- |
| Unaligned Moving PET | (+18, -14, +15.0) | 0.5747 | 0.5479 | 3600.42 | 0.2115 | 0.1183 |
| Rigidly Registered PET | (0.0, 0.0, 0.0) | 1.8284 | 0.948 | 1754.44 | 0.9763 | 0.9537 |

### Key Engineering Insights
- Rigid MI optimization elevates **Mutual Information from 0.575 to 1.824 bits** and **Tumor Hotspot DSC from 0.211 to 0.977**.
- Joint histograms visually confirm alignment: misregistration smears probability mass, whereas true alignment collapses it into tight clusters.
- Explicit failure-mode analysis proves why **MSE** produces false optima on inverted-contrast multi-modal pairs where **MI** succeeds.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_12_Report.pdf](Report/Experiment_12_Report.pdf) · [Experiment_12_Report.docx](Report/Experiment_12_Report.docx) |
| **Python Implementation** | [`example_01_rigid_registration_benchmark.py`](Python/example_01_rigid_registration_benchmark.py), [`experiment_12.py`](Python/experiment_12.py), [`run_all.py`](Python/run_all.py), [`task_12_1_matrix_construction.py`](Python/task_12_1_matrix_construction.py), [`task_12_2_interpolation_modes.py`](Python/task_12_2_interpolation_modes.py), [`task_12_3_joint_histogram_rotation_sweep.py`](Python/task_12_3_joint_histogram_rotation_sweep.py), [`task_12_4_why_mse_fails_multimodal.py`](Python/task_12_4_why_mse_fails_multimodal.py), [`task_12_5_pet_mri_fusion_checkerboard.py`](Python/task_12_5_pet_mri_fusion_checkerboard.py) |
| **MATLAB Implementation** | [`example_01_rigid_registration_benchmark.m`](MATLAB/example_01_rigid_registration_benchmark.m), [`experiment_12.m`](MATLAB/experiment_12.m), [`run_all.m`](MATLAB/run_all.m), [`task_12_1_matrix_construction.m`](MATLAB/task_12_1_matrix_construction.m), [`task_12_2_interpolation_modes.m`](MATLAB/task_12_2_interpolation_modes.m), [`task_12_3_joint_histogram_rotation_sweep.m`](MATLAB/task_12_3_joint_histogram_rotation_sweep.m), [`task_12_4_why_mse_fails_multimodal.m`](MATLAB/task_12_4_why_mse_fails_multimodal.m), [`task_12_5_pet_mri_fusion_checkerboard.m`](MATLAB/task_12_5_pet_mri_fusion_checkerboard.m) |
| **Quantitative Data (CSV)** | [`exp12_benchmark_summary_matlab.csv`](Tables/exp12_benchmark_summary_matlab.csv), [`exp12_benchmark_summary_py.csv`](Tables/exp12_benchmark_summary_py.csv), [`exp12_task_12_1_matrix_error.csv`](Tables/exp12_task_12_1_matrix_error.csv), [`exp12_task_12_1_matrix_error_matlab.csv`](Tables/exp12_task_12_1_matrix_error_matlab.csv), [`exp12_task_12_2_interpolation_metrics.csv`](Tables/exp12_task_12_2_interpolation_metrics.csv), [`exp12_task_12_2_interpolation_metrics_matlab.csv`](Tables/exp12_task_12_2_interpolation_metrics_matlab.csv) *(+6 more in [`Tables/`](Tables/))*  |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_12.py`](Tests/test_experiment_12.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_12/` directory:

```bash
cd Experiment_12

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
# Run automated verification suite
python Tests/test_experiment_12.py
```

---

<p align="center">
  [← Experiment 11](../Experiment_11/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 13 →](../Experiment_13/README.md)
</p>
