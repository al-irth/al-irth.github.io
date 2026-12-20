# 📜 Al-Irth | مشروع الإرث

**An open-source research hub for Arabic manuscript datasets, benchmarks, and Computer Vision challenges.**

🌐 **Live Portal:** [https://al-irth.github.io/](https://al-irth.github.io/)

---

## 📖 About the Project
**Al-Irth (الإرث)** aims to bridge Arabic cultural heritage and modern AI. We collect, curate, and annotate historical Arabic manuscripts across diverse domains—from Quranic and religious texts to scientific treatises and historical cookbooks—to provide standardized, labeled datasets for researchers.

Our benchmarks target core Document Image Analysis challenges, including:
* **Document Layout Analysis** (lines, margins, ornaments, and marginalia)
* **Historical OCR & Word Spotting** (diverse historical scripts)
* **Text Alignment & Restoration**

---

## 🏗️ About This Repository
This repository powers the **main landing page** for the Al-Irth organization using a **Hub-and-Spoke** architecture:
* **This repo (`al-irth.github.io`)** acts as the central visual directory with clickable project thumbnails.
* **Individual sub-projects** live in their own repositories under the `al-irth` organization and publish their own dedicated pages (e.g., `https://al-irth.github.io/Quranic-Layout-Analysis/`).

### Repository Structure
```text
al-irth.github.io/
├── index.html             # Main landing page with the clickable project grid
├── projects.json          # Metadata for all sub-projects (title, summary, thumbnail, URL)
├── assets/
│   └── thumbnails/        # Uniform, compressed (under 150KB) preview images
└── README.md
