[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_01_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_01_Report.docx)

# Experiment 01: Digital Image Representation, Acquisition, and DICOM Data Handling

![Domain](https://img.shields.io/badge/Domain-Medical%20Imaging%20Fundamentals%20%26%20DICOM-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-DICOM%20·%20MRI%20·%20CT%20·%20PET%20·%20Ultrasound-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Clinical imaging systems encode physical tissue properties (X-ray attenuation, proton spin relaxation, acoustic impedance) as discrete multi-dimensional matrices wrapped in standardized **DICOM** metadata containers. Accurate downstream diagnosis and PACS interoperability depend on preserving bit depth, physical voxel spacing (`PixelSpacing`), perceptual luminance conversion, and strict HIPAA-compliant patient anonymization.

### Core Mathematical Formulation
$$Y_{\text{BT.601}} = 0.2989\,R + 0.5870\,G + 0.1140\,B, \qquad d_{\text{mm}} = \sqrt{(\Delta x \cdot s_x)^2 + (\Delta y \cdot s_y)^2}$$

*ITU-R BT.601 perceptual luminance projection and calibrated physical Euclidean distance using DICOM spatial spacing $(s_x, s_y)$ in millimeters.*

---

## 2. Visual Results Showcase

![DICOM pixel array inspection, intensity distribution, and header metadata extraction.](Figures/example_03_dicom_metadata_python.png)
*DICOM pixel array inspection, intensity distribution, and header metadata extraction.*

![Clinical 5x5 PACS multi-slice montage review layout for rapid anatomical inspection.](Figures/example_04_pacs_5x5_review_python.png)
*Clinical 5x5 PACS multi-slice montage review layout for rapid anatomical inspection.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Curated Multi-Modality DICOM Cohort Summary (`Tables/task_06_dicom_curation_summary.csv`)**

| Filename | PatientID | PatientName | Modality | StudyDate | StudyDesc | SeriesDesc | Dimensions | Spacing mm | FrameOfRefUID |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0020.DCM | 123-45-6789 | Rubo DEMO | US | 19940323 | Echocardiogram | IAS FEN2 | 430x600 | N/A | N/A |
| IM-0001-0002.dcm | XsxuId | CEREBRIX | PT | 20070803 | PET^PETCT_CTplusFET_LM_Br | PET FET Cerebral | 336x336 | [1.016, 1.016] | 1.3.12.2.1107.5.1.... |
| IMG-0004-00001.dcm | Ultra_fast_Brain | Ultra_fast_Brain | MR | 20240808 | Volunteer Siemens RC | t1_tse_dark-fluid_sag_40s | 512x512 | N/A | 1.3.12.2.1107.5.2.... |
| image-000001.dcm | 0 | Anonymized^^ | PX | 20160330 |  | N/A | 1480x2775 | [0.077, 0.077] | N/A |

### Key Engineering Insights
- Preserving native **12-bit/16-bit DICOM dynamic range** prevents diagnostic intensity clipping prior to window/level display.
- Applying **ITU-R BT.601 perceptual luminance weights** preserves anatomical contrast far more faithfully than naive unweighted RGB averaging.
- Automated **DICOM tag scrubbing** removes PHI (`PatientName`, `PatientID`, `StudyDate`) while retaining spatial calibration tags (`PixelSpacing`, `Modality`).

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_01_Report.pdf](Report/Experiment_01_Report.pdf) · [Experiment_01_Report.docx](Report/Experiment_01_Report.docx) |
| **Python Implementation** | [`example_01_matrix_properties.py`](Python/example_01_matrix_properties.py), [`example_02_rgb_luminance.py`](Python/example_02_rgb_luminance.py), [`example_03_dicom_metadata.py`](Python/example_03_dicom_metadata.py), [`example_04_pacs_5x5_review.py`](Python/example_04_pacs_5x5_review.py), [`experiment_01.py`](Python/experiment_01.py), [`run_all.py`](Python/run_all.py), [`task_01_matrix_analysis.py`](Python/task_01_matrix_analysis.py), [`task_02_rgb_perceptual_luminance.py`](Python/task_02_rgb_perceptual_luminance.py), [`task_03_dicom_anonymization.py`](Python/task_03_dicom_anonymization.py), [`task_04_calibrated_measurement.py`](Python/task_04_calibrated_measurement.py), [`task_05_pacs_5x5_montage.py`](Python/task_05_pacs_5x5_montage.py), [`task_06_dataset_curation.py`](Python/task_06_dataset_curation.py) |
| **MATLAB Implementation** | [`example_01_matrix_properties.m`](MATLAB/example_01_matrix_properties.m), [`example_02_rgb_luminance.m`](MATLAB/example_02_rgb_luminance.m), [`example_03_dicom_metadata.m`](MATLAB/example_03_dicom_metadata.m), [`example_04_pacs_5x5_review.m`](MATLAB/example_04_pacs_5x5_review.m), [`experiment_01.m`](MATLAB/experiment_01.m), [`run_all.m`](MATLAB/run_all.m), [`task_01_matrix_analysis.m`](MATLAB/task_01_matrix_analysis.m), [`task_02_rgb_perceptual_luminance.m`](MATLAB/task_02_rgb_perceptual_luminance.m), [`task_03_dicom_anonymization.m`](MATLAB/task_03_dicom_anonymization.m), [`task_04_calibrated_measurement.m`](MATLAB/task_04_calibrated_measurement.m), [`task_05_pacs_5x5_montage.m`](MATLAB/task_05_pacs_5x5_montage.m), [`task_06_dataset_curation.m`](MATLAB/task_06_dataset_curation.m) |
| **Quantitative Data (CSV)** | [`task_06_dicom_curation_summary.csv`](Tables/task_06_dicom_curation_summary.csv) |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |


---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_01/` directory:

```bash
cd Experiment_01

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
```

---

<p align="center">
  *(First Experiment)* &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 02 →](../Experiment_02/README.md)
</p>
