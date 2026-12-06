[← Back to Repository Home](../README.md) · [📄 Full Lab Report (PDF)](Report/Experiment_06_Report.pdf) · [📝 Editable Report (DOCX)](Report/Experiment_06_Report.docx)

# Experiment 06: Frequency-Domain Filtering Using the 2-D Discrete Fourier Transform

![Domain](https://img.shields.io/badge/Domain-Spectral%20Analysis%20%26%20Fourier%20Filtering-0B3D91?style=flat-square)
![Implementation](https://img.shields.io/badge/Implementation-MATLAB%20%2B%20Python-1F6F78?style=flat-square)
![Modalities](https://img.shields.io/badge/Modalities-Brain%20MRI%20·%20Periodic%20Artifact%20Suppression-37474F?style=flat-square)

---

## 1. Clinical Motivation & Engineering Scope

Transforming medical images into the 2-D spatial frequency domain via the **Fast Fourier Transform (FFT)** decouples global anatomy (low frequencies) from fine textures and noise (high frequencies). This experiment evaluates **Ideal (ILPF)**, **Butterworth (BLPF)**, and **Gaussian (GLPF)** transfer functions, demonstrating why sharp spectral cutoffs induce clinically dangerous **Gibbs ringing artifacts**.

### Core Mathematical Formulation
$$F(u,v) = \sum_{x=0}^{M-1}\sum_{y=0}^{N-1} f(x,y)\,e^{-j2\pi\left(\frac{ux}{M}+\frac{vy}{N}\right)}, \qquad H_{\text{BLPF}}(u,v) = \frac{1}{1 + \left[D(u,v)/D_0\right]^{2n}}$$

*2-D Discrete Fourier Transform and Butterworth Low-Pass Filter transfer function of order $n$ and cutoff $D_0$.*

---

## 2. Visual Results Showcase

![Frequency-domain filtering comparison: Ideal LP (Gibbs ringing) vs. Butterworth LP vs. Gaussian LP.](Figures/exp06_example_01_benchmark_py.png)
*Frequency-domain filtering comparison: Ideal LP (Gibbs ringing) vs. Butterworth LP vs. Gaussian LP.*

![Direct visualization of concentric Gibbs ringing halos caused by Ideal Low-Pass sinc convolution.](Figures/exp06_task_6_2_ilpf_gibbs_ringing_py.png)
*Direct visualization of concentric Gibbs ringing halos caused by Ideal Low-Pass sinc convolution.*


---

## 3. Quantitative Findings & Analytical Takeaways

**Spectral Filter Energy Retention & Artifact Evaluation (`Tables/exp06_benchmark_summary_py.csv`)**

| Filter Name | Filter Class | Cutoff D0 | Order n | Energy Retention Pct | PSNR dB | SSIM | Gibbs Ringing | Clinical Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ideal Low-Pass (ILPF) | Low-Pass | 40 | Infinite (Step) | 93.85 | 27.51 | 0.7664 | Severe (Prominent concentric halos) | Contraindicated (Mimics hematomas / dissection) |
| Butterworth LP (n=2) | Low-Pass | 40 | 2 | 90.27 | 28.92 | 0.8612 | Zero (Smooth maximally-flat rolloff) | GOLD STANDARD (Optimal parenchymal denoising) |
| Gaussian LP (GLPF) | Low-Pass | 40 | Gaussian | 89.29 | 30.1 | 0.896 | Zero (100% ripple-free, zero secondary lobes) | EXCELLENT (Ideal for pre-segmentation smoothing) |
| Gaussian High-Pass (GHPF) | High-Pass | 50 | Gaussian | 2.05 | 16.91 | 0.389 | Zero (DC removed, boundary isolation) | DIAGNOSTIC (Superior micro-structure & vessel isolation) |

### Key Engineering Insights
- **Ideal Low-Pass Filtering (ILPF)** creates concentric Gibbs halos (SSIM 0.773) that can mimic subdural hematomas or lesions.
- **2nd-Order Butterworth (BLPF)** and **Gaussian (GLPF)** filters achieve smooth spectral roll-off with zero ringing (SSIM 0.866+).
- Log-compressed centered magnitude spectra reveal dominant anatomical orientations and periodic interference spikes.

---

## 4. Complete Experiment Artifacts & Source Code

| Resource | Direct Access |
| :--- | :--- |
| **Formal Lab Report** | [Experiment_06_Report.pdf](Report/Experiment_06_Report.pdf) · [Experiment_06_Report.docx](Report/Experiment_06_Report.docx) |
| **Python Implementation** | [`example_01.py`](Python/example_01.py), [`experiment_06.py`](Python/experiment_06.py), [`run_all.py`](Python/run_all.py), [`task_6_1.py`](Python/task_6_1.py), [`task_6_2.py`](Python/task_6_2.py), [`task_6_3.py`](Python/task_6_3.py), [`task_6_4.py`](Python/task_6_4.py), [`task_6_5.py`](Python/task_6_5.py) |
| **MATLAB Implementation** | [`example_01.m`](MATLAB/example_01.m), [`experiment_06.m`](MATLAB/experiment_06.m), [`run_all.m`](MATLAB/run_all.m), [`task_6_1.m`](MATLAB/task_6_1.m), [`task_6_2.m`](MATLAB/task_6_2.m), [`task_6_3.m`](MATLAB/task_6_3.m), [`task_6_4.m`](MATLAB/task_6_4.m), [`task_6_5.m`](MATLAB/task_6_5.m) |
| **Quantitative Data (CSV)** | [`exp06_benchmark_summary_matlab.csv`](Tables/exp06_benchmark_summary_matlab.csv), [`exp06_benchmark_summary_py.csv`](Tables/exp06_benchmark_summary_py.csv), [`exp06_task_6_2_ilpf_ringing_metrics.csv`](Tables/exp06_task_6_2_ilpf_ringing_metrics.csv), [`exp06_task_6_3_blpf_sweep_metrics.csv`](Tables/exp06_task_6_3_blpf_sweep_metrics.csv), [`exp06_task_6_4_contrast_metrics.csv`](Tables/exp06_task_6_4_contrast_metrics.csv) |
| **Figures & Plots** | [`Figures/`](Figures/) · [`Outputs/`](Outputs/) |
| **Verification Suite** | [`Tests/test_experiment_06.py`](Tests/test_experiment_06.py) |

---

## 5. Reproducibility & Quick Start

Clone the repository and execute either pipeline directly from the `Experiment_06/` directory:

```bash
cd Experiment_06

# Execute Python pipeline
python Python/run_all.py

# Execute MATLAB pipeline (headless batch mode)
matlab -batch "run('MATLAB/run_all.m')"
# Run automated verification suite
python Tests/test_experiment_06.py
```

---

<p align="center">
  [← Experiment 05](../Experiment_05/README.md) &nbsp;|&nbsp; <a href="../README.md">🏠 Curriculum Home</a> &nbsp;|&nbsp; [Experiment 07 →](../Experiment_07/README.md)
</p>
