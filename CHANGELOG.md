# Changelog

All notable changes to this project will be documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.0] – 2026-04-21

### 🎉 Initial Release

**Added**
- Complete 4-stage analysis pipeline with 16 Colab notebooks
- Stage 1: Data Acquisition via Google Earth Engine (Vol-NDVI, BSI, CBR, LST, NDMI, MNDWI)
- Stage 2: Preprocessing (Band extraction, inversion, normalization, stacking, MNDWI masking)
- Stage 3: Core analysis (Disturbance monitoring, PCA integration, Active mine detection, VIF + ROC-AUC)
- Stage 4: Output mapping (RPI zonation, Jenks natural breaks, Moran's I + Getis-Ord G* + Monte Carlo)
- Full documentation: methodology, data sources, setup guide
- CITATION.cff for machine-readable citation
- GitHub Actions CI workflow for notebook validation
- Issue templates and PR template

**Authors**
- Gaurav Kumar Gautam, Manas Das, Dheeraj Kumar
- IIT (ISM) Dhanbad, Department of Mining Engineering

---

## [Unreleased]

### Planned
- Figures and result maps from the paper
- DOI badge upon journal acceptance
- ORCID IDs for all authors
