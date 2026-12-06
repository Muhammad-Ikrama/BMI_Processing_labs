[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_14_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_14_Report.docx)

# Experiment 14: Lossless and Lossy Medical Image Compression Quality Analysis

![Domain](https://img.shields.io/badge/Domain-Clinical%20Archival,%20PACS%20%26%20Telemedicine%20Compression-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Brain%20MRI%20·%20Chest%20X--Ray%20·%20Binary%20Segmentation%20Masks-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Hospital PACS archives generate terabytes of imaging data annually, forcing a rigorous engineering balance between storage reduction and diagnostic fidelity. This experiment benchmarks **Run-Length Encoding (RLE)**, **Lossless PNG (2-D Predictive Deflate)**, and **Lossy JPEG (8x8 DCT)** against **Shannon's entropy limit**, quantifying both pixel metrics (PSNR/SSIM) and downstream **AI segmentation & radiomics degradation**.

### Core Mathematical Formulation
$$H = -\sum_{k=0}^{L-1} p_k \log_2 p_k, \qquad \text{PSNR} = 10\log_{10}\!\left(\frac{255^2}{\text{MSE}}\right), \qquad \text{CR} = \frac{\text{Raw Bytes}}{\text{Compressed Bytes}}$$

*Shannon first-order entropy bound $H$ (bits/pixel), Peak Signal-to-Noise Ratio (PSNR), and Compression Ratio (CR).*

---

## 2. Visual Results Showcase

![Rate-distortion curves (PSNR & SSIM vs. Bitrate/CR) defining diagnostic acceptability thresholds.](Figures/Figure_14_1_Rate_Distortion_Curves.png)
*Rate-distortion curves (PSNR & SSIM vs. Bitrate/CR) defining diagnostic acceptability thresholds.*

![Downstream clinical impact: tumor segmentation Dice collapse and GLCM radiomics drift under aggressive JPEG.](Figures/exp14_task_14_5_downstream_plots.png)
*Downstream clinical impact: tumor segmentation Dice collapse and GLCM radiomics drift under aggressive JPEG.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Lossless vs. Lossy Compression Rate-Distortion Benchmark (`Tables/exp14_benchmark_compression.csv`)**

| Method | Type | Quality Q | Compressed Bytes | Compression Ratio | Space Saving Pct | Bitrate BPP | MSE | PSNR dB | SSIM |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Lossless PNG (Deflate L9) | Lossless | 100 | 123540 | 2.12 | 52.9 | 3.77 | 0.0 | ∞ | 1.0 |
| Lossy JPEG (Q=95) | Lossy | 95 | 67416 | 3.89 | 74.3 | 2.06 | 0.72 | 49.55 | 0.9965 |
| Lossy JPEG (Q=85) | Lossy | 85 | 38468 | 6.81 | 85.3 | 1.17 | 2.27 | 44.57 | 0.9912 |
| Lossy JPEG (Q=50) | Lossy | 50 | 21253 | 12.33 | 91.9 | 0.65 | 8.02 | 39.09 | 0.9743 |
| Lossy JPEG (Q=25) | Lossy | 25 | 14652 | 17.89 | 94.4 | 0.45 | 17.28 | 35.75 | 0.9504 |
| Lossy JPEG (Q=10) | Lossy | 10 | 8898 | 29.46 | 96.6 | 0.27 | 53.35 | 30.86 | 0.8687 |
| Lossy JPEG (Q=5) | Lossy | 5 | 6275 | 41.78 | 97.6 | 0.19 | 112.64 | 27.61 | 0.8017 |

### Key Engineering Insights
- **Lossless PNG** achieves **CR = 2.12x** ($MSE=0, SSIM=1.000$), surpassing the first-order Shannon bound ($1.32\times$) via 2-D spatial prediction.
- **JPEG Q = 85** hits the telemedicine sweet spot (**PSNR 44.57 dB, SSIM 0.991, CR 6.81x**), while **Q = 5** induces severe 8x8 DCT blocking and collapses downstream tumor segmentation (**DSC = 0.025**).
- Custom **RLE** compresses binary Otsu masks by **15.39x** losslessly, but expands noisy grayscale scans (**0.49x**) due to run fragmentation.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_14_Report.pdf](Report/Experiment_14_Report.pdf) · [Experiment_14_Report.docx](Report/Experiment_14_Report.docx) |
| **Python Implementation** | [`benchmark_compression.py`](Python/benchmark_compression.py), [`experiment_14.py`](Python/experiment_14.py), [`task_14_1_rle_compression.py`](Python/task_14_1_rle_compression.py), [`task_14_2_entropy_redundancy.py`](Python/task_14_2_entropy_redundancy.py), [`task_14_3_rate_distortion_curves.py`](Python/task_14_3_rate_distortion_curves.py), [`task_14_4_blocking_artifacts.py`](Python/task_14_4_blocking_artifacts.py), [`task_14_5_downstream_impact.py`](Python/task_14_5_downstream_impact.py) |
| **MATLAB Implementation** | [`experiment_14.m`](MATLAB/experiment_14.m), [`task_14_1_rle_compression.m`](MATLAB/task_14_1_rle_compression.m), [`task_14_2_entropy_redundancy.m`](MATLAB/task_14_2_entropy_redundancy.m), [`task_14_3_rate_distortion_curves.m`](MATLAB/task_14_3_rate_distortion_curves.m), [`task_14_4_blocking_artifacts.m`](MATLAB/task_14_4_blocking_artifacts.m), [`task_14_5_downstream_impact.m`](MATLAB/task_14_5_downstream_impact.m) |
| **Quantitative Data (CSV)** | [`exp14_benchmark_compression.csv`](Tables/exp14_benchmark_compression.csv), [`exp14_task_14_1_rle_summary.csv`](Tables/exp14_task_14_1_rle_summary.csv), [`exp14_task_14_2_entropy_comparison.csv`](Tables/exp14_task_14_2_entropy_comparison.csv), [`exp14_task_14_3_multimodal_rd.csv`](Tables/exp14_task_14_3_multimodal_rd.csv), [`exp14_task_14_4_error_stats.csv`](Tables/exp14_task_14_4_error_stats.csv), [`exp14_task_14_5_downstream_impact.csv`](Tables/exp14_task_14_5_downstream_impact.csv) |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_14.py`](Tests/test_experiment_14.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_14/` directory:

```bash
cd Experiment_14

# Execute Python pipeline
python Python/experiment_14.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/experiment_14.m')"
# Run automated verification suite
python Tests/test_experiment_14.py
```

---

<p align="center">
  [← Experiment 13](../Experiment_13/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; *(Final Experiment)*
</p>
