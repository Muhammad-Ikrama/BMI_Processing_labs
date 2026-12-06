<div align="center">

# Biomedical Image Processing Suite
### Dual-Implementation MATLAB & Python Reference Pipelines for Clinical Imaging Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-1F6F78?style=flat-square&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-R2020b%2B-0076A8?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-MRI%20%7C%20CT%20%7C%20PET%20%7C%20X--Ray%20%7C%20DICOM-0B3D91?style=flat-square)
![Modules](https://img.shields.io/badge/Modules-14%20End--to--End%20Pipelines-37474F?style=flat-square)

*An open, reproducible engineering repository covering the complete medical imaging pipeline — from raw DICOM acquisition and spectral filtering to deformable segmentation, multi-modal PET-MRI registration, GLCM radiomics, and clinical PACS compression.*

[Visual Showcase](#-visual-showcase) · [Curriculum & Modules](#-experimental-modules) · [Quick Start](#-quick-start--reproducibility) · [Architecture](#-repository-architecture)

</div>

---

## Overview & Engineering Philosophy

Medical image analysis sits at the intersection of applied mathematics, signal processing, and clinical diagnostics. A minor algorithmic flaw—such as Gibbs ringing from an ideal frequency cutoff, dynamic-range clipping during high-boost sharpening, or aggressive JPEG quantization—can mimic pathology or degrade downstream computer-aided diagnosis (CAD).

This repository provides **14 self-contained, quantitatively benchmarked laboratory modules** implemented from first principles in both **MATLAB** and **Python**. Every module is designed to be independently inspectable, reproducible, and directly usable as a reference for biomedical engineering students, researchers, and medical imaging practitioners:

- **Cross-Platform Algorithmic Parity:** Every method is implemented natively in both MATLAB (Image Processing Toolbox) and Python (`NumPy`, `SciPy`, `OpenCV`, `scikit-image`, `pydicom`), enabling direct side-by-side comparison.
- **Quantitative Clinical Benchmarking:** Rather than relying on subjective visual inspection alone, pipelines evaluate performance using clinical metrics—**Dice Similarity Coefficient (DSC)**, **Jaccard IoU**, **Pratt's Figure of Merit (FOM)**, **Mutual Information (MI)**, **Contrast-to-Noise Ratio (CNR)**, **Edge Preservation Index (EPI)**, **Haralick Radiomics**, and **PSNR/SSIM**.
- **Failure-Mode Analysis:** Each module explicitly tests edge cases—RF bias-field collapse in Otsu thresholding, MSE failure on multi-modal PET-MRI pairs, Gibbs ringing halos, and downstream tumor segmentation collapse under lossy compression.
- **Self-Contained Documentation:** Every `Experiment_XX/` folder includes its own technical `README.md`, high-resolution figures, exported CSV benchmark tables, source code, and a formal compiled PDF report.

---

## Visual Showcase

<table>
  <tr>
    <td align="center" width="50%">
      <a href="Experiment_12/README.md">
        <img src="Experiment_12/Outputs/Python/exp12_benchmark_clinical_registration.png" alt="PET-MRI Rigid Registration" width="100%"/>
      </a>
      <br/><sub><b>Exp 12 — Multi-Modal PET-MRI Rigid Registration</b><br/>Mutual Information optimization elevating tumor hotspot alignment (DSC 0.21 → 0.98)</sub>
    </td>
    <td align="center" width="50%">
      <a href="Experiment_13/README.md">
        <img src="Experiment_13/Figures/exp13_task_13_5_texture_maps.png" alt="GLCM Radiomics Texture Maps" width="100%"/>
      </a>
      <br/><sub><b>Exp 13 — Whole-Brain GLCM Radiomics Texture Maps</b><br/>2-D sliding-window Contrast & Shannon Entropy highlighting tumor heterogeneity (8.6× contrast)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="Experiment_11/README.md">
        <img src="Experiment_11/Outputs/Python/exp11_benchmark_clinical_comparison.png" alt="Active Contour Segmentation" width="100%"/>
      </a>
      <br/><sub><b>Exp 11 — Active Contour (Snake) Boundary Tracking</b><br/>Variational energy minimization bridging weak and gapped anatomical contours</sub>
    </td>
    <td align="center" width="50%">
      <a href="Experiment_14/README.md">
        <img src="Experiment_14/Figures/Figure_14_1_Rate_Distortion_Curves.png" alt="Medical Compression Rate-Distortion" width="100%"/>
      </a>
      <br/><sub><b>Exp 14 — Clinical PACS Compression Rate-Distortion</b><br/>Lossless PNG vs. JPEG Q-sweep quantifying PSNR, SSIM, and downstream AI degradation</sub>
    </td>
  </tr>
</table>

---

## Experimental Modules

Each experiment directory is directly accessible below (and deep-linked via the dedicated QR code on its printed/PDF lab report).

### Module I — Acquisition, Contrast & Spatial/Spectral Enhancement

| # | Experiment & Technical Scope | Core Algorithms & Clinical Focus | Key Quantitative Insight | Direct Access |
| :-: | :--- | :--- | :--- | :--- |
| **01** | [**Digital Image Representation & DICOM Handling**](Experiment_01/README.md) | 12/16-bit DICOM I/O, BT.601 luminance, physical mm calibration, PHI anonymization, 5×5 PACS montage | Exact spatial calibration via `PixelSpacing` & automated HIPAA tag scrubbing | [Guide](Experiment_01/README.md) · [PDF](Experiment_01/Report/Experiment_01_Report.pdf) · [MATLAB](Experiment_01/MATLAB/) · [Python](Experiment_01/Python/) |
| **02** | [**Histogram Computation & Contrast Equalization**](Experiment_02/README.md) | Manual histogram/CDF, Global Histogram Equalization (GHE), CLAHE clip-limit sweep | CLAHE boosts local RMS contrast (47.7 → 61.9) without GHE's background washout | [Guide](Experiment_02/README.md) · [PDF](Experiment_02/Report/Experiment_02_Report.pdf) · [MATLAB](Experiment_02/MATLAB/) · [Python](Experiment_02/Python/) |
| **03** | [**Spatial Smoothing: Mean & Gaussian Filters**](Experiment_03/README.md) | Linear convolution, isotropic 2-D Gaussian kernels, boundary padding, 1-D edge-blur profiles | Denoising raises PSNR (24.4 → 30.3 dB) and doubles clinical CNR (0.72 → 1.38) | [Guide](Experiment_03/README.md) · [PDF](Experiment_03/Report/Experiment_03_Report.pdf) · [MATLAB](Experiment_03/MATLAB/) · [Python](Experiment_03/Python/) |
| **04** | [**Noise Modeling, Median & Adaptive Restoration**](Experiment_04/README.md) | Salt-and-pepper, Gaussian & speckle modeling, Median & Adaptive Median order-statistic filters | Adaptive Median recovers mixed-noise scans (PSNR 13.95 dB) while preserving EPI | [Guide](Experiment_04/README.md) · [PDF](Experiment_04/Report/Experiment_04_Report.pdf) · [MATLAB](Experiment_04/MATLAB/) · [Python](Experiment_04/Python/) |
| **05** | [**Edge Detection: Sobel, Prewitt & Canny**](Experiment_05/README.md) | Directional gradients, manual Non-Maximum Suppression (NMS), hysteresis thresholding, Pratt's FOM | Canny NMS collapses ~4 px gradient ridges into continuous 1-pixel anatomical contours | [Guide](Experiment_05/README.md) · [PDF](Experiment_05/Report/Experiment_05_Report.pdf) · [MATLAB](Experiment_05/MATLAB/) · [Python](Experiment_05/Python/) |
| **06** | [**Frequency-Domain 2-D Fourier Filtering**](Experiment_06/README.md) | Centered log-DFT spectrum, Ideal (ILPF), Butterworth (BLPF), and Gaussian (GLPF) transfer functions | Proves ILPF Gibbs halos (SSIM 0.77) vs. artifact-free 2nd-order Butterworth (SSIM 0.87) | [Guide](Experiment_06/README.md) · [PDF](Experiment_06/Report/Experiment_06_Report.pdf) · [MATLAB](Experiment_06/MATLAB/) · [Python](Experiment_06/Python/) |
| **07** | [**High-Boost Filtering & Unsharp Masking**](Experiment_07/README.md) | Gaussian unsharp mask, boost-factor $k$ clipping sweep, Mach-band halo line profiles | Mild gain ($k=0.5$) boosts edge gradient +37.2% with only 0.012% dynamic clipping | [Guide](Experiment_07/README.md) · [PDF](Experiment_07/Report/Experiment_07_Report.pdf) · [MATLAB](Experiment_07/MATLAB/) · [Python](Experiment_07/Python/) |

### Module II — Anatomical & Pathological Segmentation

| # | Experiment & Technical Scope | Core Algorithms & Clinical Focus | Key Quantitative Insight | Direct Access |
| :-: | :--- | :--- | :--- | :--- |
| **08** | [**Global, Otsu & Adaptive Thresholding**](Experiment_08/README.md) | Custom Otsu between-class variance, ISODATA convergence, RF bias-field failure, Multi-Otsu | Local adaptive thresholding recovers foreground where MRI RF inhomogeneity breaks Otsu | [Guide](Experiment_08/README.md) · [PDF](Experiment_08/Report/Experiment_08_Report.pdf) · [MATLAB](Experiment_08/MATLAB/) · [Python](Experiment_08/Python/) |
| **09** | [**Morphological Processing & Skull-Stripping**](Experiment_09/README.md) | Disk vs. square structuring elements, Opening/Closing non-commutativity, boundary extraction, skull-stripping | Opening → Closing collapses 832 noise fragments to a clean single anatomical mask | [Guide](Experiment_09/README.md) · [PDF](Experiment_09/Report/Experiment_09_Report.pdf) · [MATLAB](Experiment_09/MATLAB/) · [Python](Experiment_09/Python/) |
| **10** | [**Region Growing & Marker-Controlled Watershed**](Experiment_10/README.md) | 4- vs. 8-connectivity, fixed vs. running-mean predicate, distance transform, lung-field watershed | Running-mean Region Growing reaches DSC = 0.943 (IoU 0.892) at optimal tolerance | [Guide](Experiment_10/README.md) · [PDF](Experiment_10/Report/Experiment_10_Report.pdf) · [MATLAB](Experiment_10/MATLAB/) · [Python](Experiment_10/Python/) |
| **11** | [**Active Contour (Snake) Segmentation**](Experiment_11/README.md) | Kass-Witkin-Terzopoulos snakes ($\alpha,\beta$ tuning), capture range, broken-boundary bridging, Chan-Vese | Bending rigidity bridges missing boundaries; Chan-Vese outperforms gradient snakes in noise | [Guide](Experiment_11/README.md) · [PDF](Experiment_11/Report/Experiment_11_Report.pdf) · [MATLAB](Experiment_11/MATLAB/) · [Python](Experiment_11/Python/) |

### Module III — Multi-Modal Fusion, Radiomics & Clinical Archival

| # | Experiment & Technical Scope | Core Algorithms & Clinical Focus | Key Quantitative Insight | Direct Access |
| :-: | :--- | :--- | :--- | :--- |
| **12** | [**Rigid Registration of Multi-Modal PET-MRI**](Experiment_12/README.md) | 2-D homogeneous rigid transforms, interpolation artifacts, joint histograms, Mutual Information vs. MSE | MI alignment lifts hotspot DSC from 0.211 → 0.977 where MSE fails on inverted contrast | [Guide](Experiment_12/README.md) · [PDF](Experiment_12/Report/Experiment_12_Report.pdf) · [MATLAB](Experiment_12/MATLAB/) · [Python](Experiment_12/Python/) |
| **13** | [**GLCM Texture Feature Extraction (Radiomics)**](Experiment_13/README.md) | Symmetric normalized GLCM, distance/quantization sweeps, rib anisotropy, 2-D parametric texture maps | Tumor tissue shows 8.6× higher contrast & +2.32 bits entropy; ribs show 10.8× anisotropy | [Guide](Experiment_13/README.md) · [PDF](Experiment_13/Report/Experiment_13_Report.pdf) · [MATLAB](Experiment_13/MATLAB/) · [Python](Experiment_13/Python/) |
| **14** | [**Lossless & Lossy Compression Quality Analysis**](Experiment_14/README.md) | Custom RLE, Shannon entropy limit, Lossless PNG, JPEG rate-distortion, 8×8 DCT blocking, AI impact | PNG achieves 2.12× lossless; JPEG Q=85 hits 6.81× (44.6 dB); Q=5 collapses tumor DSC to 0.025 | [Guide](Experiment_14/README.md) · [PDF](Experiment_14/Report/Experiment_14_Report.pdf) · [MATLAB](Experiment_14/MATLAB/) · [Python](Experiment_14/Python/) |

---

## Quick Start & Reproducibility

### 1. Clone the Repository
```bash
git clone https://github.com/Muhammad-Ikrama/BMI_Processing_labs.git
cd BMI_Processing_labs
```

### 2. Python Environment Setup
Tested on **Python 3.10+** (verified on Python 3.14):
```bash
pip install numpy scipy scikit-image opencv-python pydicom matplotlib pillow
```

Run any experiment's Python pipeline:
```bash
cd Experiment_13
python Python/experiment_13.py
```

### 3. MATLAB Environment Setup
Tested on **MATLAB R2020b – R2026a** with the **Image Processing Toolbox**:
```bash
cd Experiment_13
matlab -batch "run('MATLAB/experiment_13.m')"
```

### 4. Automated Verification
Modules include automated verification scripts under `Tests/` that validate image dimensions, intensity bounds, mathematical invariants, and cross-language metric consistency:
```bash
cd Experiment_14
python Tests/test_experiment_14.py
```

---

## Repository Architecture

Every experiment follows a uniform, self-contained layout so researchers and reviewers can navigate directly to source code, data, or reports without friction:

```text
BMI_Processing_labs/
├── README.md                           # Repository overview & curriculum index
├── Experiment_01/ ... Experiment_14/
│   ├── README.md                       # Dedicated technical guide, math, figures & metrics
│   ├── MATLAB/                         # Native MATLAB (.m) scripts & batch runners
│   ├── Python/                         # Modular Python (.py) implementations
│   ├── Figures/                        # High-resolution diagnostic figures & deep-linked QR
│   ├── Outputs/                        # Pipeline visual outputs (MATLAB/ & Python/)
│   ├── Tables/                         # Exported quantitative benchmarks (.csv)
│   ├── Tests/                          # Automated unit & mathematical invariant tests
│   └── Report/                         # Formal academic deliverables (.pdf & .docx)
└── .gitignore
```

---

## Academic Attribution

- **Author:** Muhammad Ikrama — B.Sc. Biomedical Engineering, Department of Biomedical Engineering, Riphah International University, Lahore
- **Course:** Biomedical Image Processing Laboratory (BMI-701)
- **Lab Instructor:** Engr. Rana Talha Khalid

If you find these dual-language reference implementations or quantitative failure-mode analyses useful in your coursework or biomedical imaging projects, feel free to star or fork the repository.
