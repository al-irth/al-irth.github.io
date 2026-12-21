![Al-Irth Platform Banner](assets/thumbnails/banner.jpeg)

# 📜 Al-Irth Platform | منصة الإرث

**An open-source research hub for Arabic manuscript datasets, benchmarks, and Computer Vision challenges.**

🌐 **Live Portal:** [https://al-irth.github.io/](https://al-irth.github.io/)

---

## 📖 About the Platform
**Al-Irth Platform (منصة الإرث)** aims to bridge Arabic cultural heritage and modern AI. We collect, curate, and annotate historical Arabic manuscripts across diverse domains—from Quranic and religious texts to scientific treatises and historical cookbooks—to provide standardized, labeled datasets for researchers.

Our benchmarks target core Document Image Analysis challenges, including:
- **Document Layout Analysis** (lines, margins, ornaments, and marginalia)
- **Historical OCR & Word Spotting** (diverse historical scripts)
- **Text Alignment & Restoration**

---

## 🚀 Featured Benchmarks & Projects
- **[ADALA | عدالة — Historical Arabic Manuscript Layout Benchmark](https://al-irth.github.io/ADALA-Benchmark/)**  
  495 human-reviewed pages with pixel-level masks distinguishing main text from marginalia, benchmarking 27 CNN and Transformer models across ADALA, RASM, and RASAM.
- **[Quranic Layout Analysis](https://al-irth.github.io/Layout-Analysis-Quranic/)**  
  Annotated pages with bounding boxes and polygons for text lines, verse markers, margins, and illuminations.
- **[Historical Cookbooks OCR](https://al-irth.github.io/Cooking-Manuscripts-OCR/)**  
  Transcribed line images from medieval Arabic culinary manuscripts featuring diverse historical scripts.
- **[Baseline Models & Benchmarks](https://al-irth.github.io/Baselines-Models/)**  
  Reproducible PyTorch training scripts, evaluation metrics, and starter notebooks.

---

## 🏗️ About This Repository
This repository powers the **main landing page** for **Al-Irth Platform (منصة الإرث)** using a **Hub-and-Spoke** architecture:
- **This repo (`al-irth.github.io`)** acts as the central visual directory with clickable project thumbnails.
- **Individual sub-projects** live in their own repositories under the `al-irth` organization and publish their own dedicated pages (e.g., `https://al-irth.github.io/ADALA-Benchmark/`).

### Repository Structure
```text
al-irth.github.io/
├── index.html                  # Main landing page with the clickable project grid
├── assets/
│   ├── banner.jpg              # Main Al-Irth Platform repository banner
│   └── thumbnails/             # Uniform 16:9 preview images (under 150KB)
│       ├── adala-benchmark.jpg
│       ├── quran-layout.jpg
│       ├── cookbooks-ocr.jpg
│       └── baselines.jpg
└── README.md
