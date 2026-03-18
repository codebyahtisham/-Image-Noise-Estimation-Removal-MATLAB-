<div align="center">

# 🖼️ Image Noise Estimation & Removal — MATLAB

![MATLAB](https://img.shields.io/badge/MATLAB-R2023a-orange?style=for-the-badge&logo=mathworks&logoColor=white)
![Course](https://img.shields.io/badge/Course-EE%20449(L)%20DIP%20Lab-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![University](https://img.shields.io/badge/Namal%20University-Mianwali-teal?style=for-the-badge)

**Complex Engineering Problem (CEP) — Digital Image Processing Lab**

*Automatic noise type estimation and adaptive denoising of checkerboard pattern images using statistical analysis and spatial filtering in MATLAB.*

---

</div>

## 📋 Overview

This project addresses the **Complex Engineering Problem (CEP)** for the Digital Image Processing Lab course (EE 449L). The objective is to analyze noisy images, **estimate the type of noise** present using statistical metrics, and **apply suitable denoising filters** to restore image quality — all implemented in MATLAB.

The pipeline processes six checkerboard-pattern images by injecting five noise types at three intensity levels, then automatically identifies each noise type and applies the optimal filter for removal.

## 🎯 Objectives

- Add **five types of noise** (Gaussian, Rayleigh, Exponential, Uniform, Salt & Pepper) at multiple levels to clean images
- **Estimate noise type** automatically using statistical feature comparison (mean, variance, std deviation)
- **Select and apply appropriate filters** (Gaussian blur, Median filter) based on estimated noise
- Evaluate denoising effectiveness through visual comparison and histogram analysis

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                   NOISE ESTIMATION & REMOVAL PIPELINE               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌──────────┐    ┌───────────────┐    ┌──────────────────────┐    │
│   │  Clean    │───▶│  Noise        │───▶│  Noisy Images        │    │
│   │  Images   │    │  Injection    │    │  (5 types × 3 levels)│    │
│   │  (6 imgs) │    │  Module       │    │                      │    │
│   └──────────┘    └───────────────┘    └──────────┬───────────┘    │
│                                                    │                │
│                                                    ▼                │
│                                        ┌──────────────────────┐    │
│                                        │  Statistics Engine   │    │
│                                        │  (Mean, Var, Std)    │    │
│                                        └──────────┬───────────┘    │
│                                                    │                │
│                                                    ▼                │
│   ┌──────────┐    ┌───────────────┐    ┌──────────────────────┐    │
│   │ Denoised │◀───│  Adaptive     │◀───│  Noise Type          │    │
│   │ Output   │    │  Filter       │    │  Classifier          │    │
│   │          │    │  Selection    │    │  (Min-Diff Match)    │    │
│   └──────────┘    └───────────────┘    └──────────────────────┘    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 🔧 Tech Stack

| Component | Details |
|-----------|---------|
| **Language** | MATLAB (R2023a+) |
| **Toolbox** | Image Processing Toolbox |
| **Noise Types** | Gaussian, Rayleigh, Exponential, Uniform, Salt & Pepper |
| **Noise Levels** | 0.01, 0.02, 0.05 |
| **Filters Used** | Gaussian Blur, Median Filter |
| **Dataset** | 6 Checkerboard-pattern images (grayscale) |

## 🧠 Methodology

### Noise Estimation

The noise estimator compares the statistical signature (mean, variance, standard deviation) of a noisy image against precomputed reference statistics for each noise type. The noise type with the **smallest aggregate difference** is selected as the estimate.

### Filter Selection Strategy

| Noise Type | Filter Applied | Rationale |
|------------|---------------|-----------|
| **Salt & Pepper** | Median Filter (3×3) | Removes impulse noise without blurring edges |
| **Gaussian** | Gaussian Blur (σ=2) | Smooths additive Gaussian noise effectively |
| **Uniform** | Gaussian Filter (σ=2) | Reduces uniform spread noise via averaging |
| **Rayleigh** | Median Filter (3×3) | Handles skewed noise distribution well |
| **Exponential** | Median + Gaussian (combo) | Two-stage filtering for heavy-tailed noise |

## ✨ Key Features

- **Automatic Noise Detection** — Statistical classifier identifies noise type without manual intervention
- **Adaptive Denoising** — Filter selection dynamically adapts based on estimated noise
- **Multi-Level Analysis** — Tests robustness across three noise intensity levels (0.01, 0.02, 0.05)
- **Visual + Statistical Evaluation** — Side-by-side image comparisons with histogram/PDF plots
- **Batch Processing** — Processes all six images across all noise types and levels automatically

## 📁 Repository Structure

```
Image-Noise-Estimation-Removal-MATLAB/
│
├── 📄 README.md                          # Project documentation
├── 📑 CEP_Report_DIP_Lab.pdf             # Complete CEP report with code & results
└── 📂 docs/
    └── 📑 CEP_Report_DIP_Lab.pdf         # (same report, organized in docs/)
```

> **Note:** The complete MATLAB source code is included in **Appendix 1** of the CEP report PDF (pages 6–9). Output screenshots, histograms, and command window results are documented in pages 10–11 of the report.

## 📑 Documentation

| Document | Description |
|----------|-------------|
| [📄 CEP Report (PDF)](CEP_Report_DIP_Lab.pdf) | Full report — Introduction, methodology, block diagrams, flowcharts, MATLAB code, results, and AI prompt log |

## 📊 Results Summary

The noise estimation pipeline **correctly identified all five noise types** across all images and noise levels. Key findings:

- **Gaussian & Uniform noise:** Best handled by Gaussian filtering — smooth noise reduction with minimal detail loss
- **Salt & Pepper & Rayleigh noise:** Median filtering proved most effective — preserved edges while removing impulse-type artifacts
- **Exponential noise:** Required a two-stage approach (Gaussian + Median) due to its heavy-tailed distribution
- Higher noise levels (0.05) showed more visible residual artifacts compared to lower levels (0.01, 0.02), as expected

## 👥 Team

| Name | Student ID | Role |
|------|-----------|------|
| **Muhammad Yousaf** | NIM-BSEE-2021-30 | Developer & Report Author |
| **Ahtisham Saleem** | NIM-BSEE-2021-19 | Developer & Report Author |

## 🎓 Academic Information

| Detail | Info |
|--------|------|
| **Course** | EE 449 (L) — Digital Image Processing (Lab) |
| **Project Type** | Complex Engineering Problem (CEP) |
| **Department** | Electrical Engineering |
| **University** | Namal University, Mianwali |
| **Instructor** | Zulaikha Kiran |
| **Date** | January 2025 |

## 📬 Contact

**Ahtisham Saleem**

[![Email](https://img.shields.io/badge/Email-engr.ahtishamsaleem%40gmail.com-red?style=flat-square&logo=gmail)](mailto:engr.ahtishamsaleem@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ahtisham%20Salim-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/ahtisham-salim)
[![GitHub](https://img.shields.io/badge/GitHub-codebyahtisham-181717?style=flat-square&logo=github)](https://github.com/codebyahtisham)

---

<div align="center">

⭐ **If you found this project useful, consider giving it a star!** ⭐

</div>
