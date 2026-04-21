# Multi-Temporal and Spatial Autocorrelation-Based Assessment of Mining-Induced Ecological Degradation Using a Restoration Priority Index

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-API-34A853?style=for-the-badge&logo=google&logoColor=white)](https://earthengine.google.com/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Journal](https://img.shields.io/badge/Target%20Journal-Ecological%20Indicators-2E8B57?style=for-the-badge)](https://www.sciencedirect.com/journal/ecological-indicators)

**Gaurav Kumar Gautam · Manas Das · Dheeraj Kumar**

*Department of Mining Engineering, IIT (ISM) Dhanbad, Jharkhand, India – 826004*

📧 [gaukrgau@gmail.com](mailto:gaukrgau@gmail.com) &nbsp;|&nbsp; 🌐 [github.com/Gautam-ism](https://github.com/Gautam-ism)

</div>

---

## 📌 Overview

This repository contains the **complete reproducible analysis pipeline** for a multi-temporal, spatially-explicit assessment of mining-induced ecological degradation in the **Jharia Coalfield, Dhanbad, Jharkhand, India** — one of India's most ecologically stressed coal mining regions.

The study develops a **Restoration Priority Index (RPI)** by integrating six spectral-ecological parameters derived from Sentinel-2, Landsat-8/9, and VIIRS satellite imagery processed through **Google Earth Engine (GEE)**. The RPI is validated using ROC-AUC analysis and statistically assessed using spatial autocorrelation techniques (Moran's I and Getis-Ord G\*) with Monte Carlo sensitivity testing.

> 📄 *Submitted to* ***Ecological Indicators*** *(Elsevier)*

---

## 🎯 Research Objectives

1. Monitor **spatio-temporal disturbance dynamics** across Jharia Coalfield (2016–2025) using multi-source satellite data
2. Detect and classify **active mining surfaces** using multi-index temporal statistics
3. Construct a composite **Restoration Priority Index (RPI)** via PCA-weighted integration of spectral layers
4. Identify **spatial hotspots** of ecological degradation using Moran's I and Getis-Ord G\* statistics
5. Validate the RPI model using **ROC-AUC curves** and **Monte Carlo sensitivity analysis**

---

## 📁 Repository Structure

```
Geospatial-Ecological_restoration-Jhari_mining/
│
├── 📓 notebooks/
│   ├── 01_data_acquisition/          # Stage 1: GEE-based satellite data export
│   │   ├── 01_Vol_NDVI.ipynb         # Volumetric NDVI (Sentinel-2, 2016–2025)
│   │   ├── 02_BSI.ipynb              # Bare Soil Index via GEE
│   │   ├── 03_CBR.ipynb              # Coal Bearing Regions extraction
│   │   └── 04_Normal_Layer_GEE.ipynb # LST, NDMI, MNDWI standard exports
│   │
│   ├── 02_preprocessing/             # Stage 2: Raster preparation & normalization
│   │   ├── 01_Band_Extraction.ipynb          # Individual band extraction from exports
│   │   ├── 02_Layer_Inversion.ipynb          # Layer inversion for PCA alignment
│   │   ├── 03_Normalization_0_to_1.ipynb     # Min-max normalization [0,1]
│   │   ├── 04_Layers_Stacking.ipynb          # Yearly multi-band GeoTIFF stacking
│   │   └── 05_MNDWI_Binary_Masking.ipynb     # Otsu-threshold water body masking
│   │
│   ├── 03_analysis/                  # Stage 3: Core models & validation
│   │   ├── 01_Disturbance_Monitor.ipynb        # Hybrid disturbance composite scoring
│   │   ├── 02_Integrated_Layer_Parameters.ipynb# Temporal PCA integration (2016–2025)
│   │   ├── 03_Active_Mines_Detection.ipynb     # Active mine surface classification
│   │   └── 04_Multicollinearity_ROC_AUC.ipynb # VIF screening + ROC-AUC validation
│   │
│   └── 04_output_mapping/            # Stage 4: RPI generation & spatial statistics
│       ├── 01_RPI_Zonation_Map.ipynb             # Restoration Priority Index mapping
│       ├── 02_Jenks_Natural_Breaks.ipynb         # Natural breaks priority classification
│       └── 03_Moran_Getis_Hotspot_MonteCarlo.ipynb # Hotspot analysis & sensitivity tests
│
├── 📚 docs/
│   ├── methodology.md        # Detailed research methodology
│   ├── data_sources.md       # Satellite data catalog & GEE collection IDs
│   └── setup_guide.md        # Step-by-step environment & GEE setup
│
├── 🗂️ data/
│   └── README.md             # Google Drive data access instructions
│
├── ⚙️ .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── workflows/
│   │   └── notebook_lint.yml # CI: validate notebooks on push
│   └── pull_request_template.md
│
├── requirements.txt          # Python dependencies
├── CITATION.cff              # Machine-readable citation (GitHub "Cite this repo")
├── CHANGELOG.md              # Version history
├── CONTRIBUTING.md           # Contribution guidelines
├── LICENSE                   # MIT License
└── README.md                 # This file
```

---

## 🔬 Methodology Pipeline

```
┌─────────────────────────────────────────────────────────────────────┐
│                     RESEARCH PIPELINE OVERVIEW                      │
├──────────────────┬──────────────────┬────────────────┬─────────────┤
│  STAGE 1         │  STAGE 2         │  STAGE 3       │  STAGE 4    │
│  Data            │  Preprocessing   │  Analysis      │  Output     │
│  Acquisition     │                  │                │  Mapping    │
├──────────────────┼──────────────────┼────────────────┼─────────────┤
│  Vol-NDVI (GEE)  │  Band Extraction │  Disturbance   │  RPI Map    │
│  BSI (GEE)       │  Layer Inversion │  Monitor       │             │
│  CBR (GEE)       │  Normalization   │  PCA           │  Jenks      │
│  LST / NDMI      │  [0,1]           │  Integration   │  Zones      │
│  MNDWI (GEE)     │  Layer Stacking  │                │             │
│                  │  MNDWI Masking   │  Active Mine   │  Moran's I  │
│                  │                  │  Detection     │  Getis-Ord  │
│                  │                  │                │  G*         │
│                  │                  │  VIF + ROC-AUC │  Monte Carlo│
└──────────────────┴──────────────────┴────────────────┴─────────────┘
```

### Spectral Parameters Used

| Parameter | Full Name | Sensor | Resolution | Role in RPI |
|-----------|-----------|--------|-----------|-------------|
| Vol-NDVI | Volumetric Normalized Difference Vegetation Index | Sentinel-2 | 10 m | Vegetation health |
| BSI | Bare Soil Index | Sentinel-2 | 10 m | Land exposure |
| MNDWI | Modified Normalized Difference Water Index | Sentinel-2 | 10 m | Water masking |
| NDMI | Normalized Difference Moisture Index | Sentinel-2 | 10 m | Moisture content |
| LST | Land Surface Temperature | Landsat-8/9 | 10 m* | Thermal anomalies |
| Disturbance | Mining disturbance composite | Multi-source | 10 m | Core mining signal |

*Resampled from 30 m via bilinear interpolation

---

## ⚙️ Setup & Installation

### Prerequisites
- Google Account with [Google Earth Engine access](https://signup.earthengine.google.com/)
- Google Cloud Project (GCP) with Earth Engine API enabled
- Google Colab (recommended) or local Jupyter environment

### 1. Clone the Repository
```bash
git clone https://github.com/Gautam-ism/Geospatial-Ecological_restoration-Jhari_mining.git
cd Geospatial-Ecological_restoration-Jhari_mining
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Authenticate Google Earth Engine
```python
import ee
ee.Authenticate()
ee.Initialize(project='your-gcp-project-id')
```

### 4. Access Data (Google Drive)
The processed raster layers (~7 GB) are hosted on Google Drive.
👉 **[Access the Data Folder](https://drive.google.com/drive/folders/1xVJPB5f7Yx63zFE0Ow2YkM497FeEwkWM?usp=sharing)**

For full data access instructions, see [`data/README.md`](data/README.md).

### 5. Run Notebooks in Order
Execute notebooks sequentially within each stage folder, starting from `01_data_acquisition/`.

> 📖 See [`docs/setup_guide.md`](docs/setup_guide.md) for a detailed walkthrough.

---

## 📦 Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `earthengine-api` | ≥ 0.1.390 | Google Earth Engine API |
| `geemap` | ≥ 0.30.0 | Interactive GEE mapping |
| `rasterio` | ≥ 1.3.0 | Raster I/O & spatial operations |
| `numpy` / `scipy` | ≥ 1.24.0 | Numerical & statistical computing |
| `libpysal` | ≥ 4.9.0 | Spatial weights matrices |
| `esda` | ≥ 2.5.0 | Moran's I, Getis-Ord G\* |
| `jenkspy` | ≥ 0.3.3 | Jenks natural breaks classification |
| `scikit-learn` | ≥ 1.3.0 | ROC-AUC validation |
| `statsmodels` | ≥ 0.14.0 | VIF multicollinearity testing |
| `matplotlib` / `seaborn` | ≥ 3.7.0 | Visualization |

Full list: [`requirements.txt`](requirements.txt)

---

## 🗺️ Study Area

| Attribute | Value |
|-----------|-------|
| **Region** | Jharia Coalfield |
| **District** | Dhanbad, Jharkhand, India |
| **Coordinates** | ~23.75°N, 86.42°E |
| **Area** | ~453 km² |
| **Analysis Period** | 2016–2025 (10 years) |
| **Significance** | India's richest coking coal reserve; active underground fires; severe ecological degradation |

---

## 📊 Key Outputs

- **Annual Disturbance Maps** (2016–2025): Multi-criteria composite disturbance intensity per pixel
- **Active Mine Classification**: Binary and probabilistic mine surface detection maps
- **RPI Continuous Surface**: Pixel-level Restoration Priority Index across the coalfield
- **Zonation Map**: Five priority classes (Very High → Very Low) using Jenks Natural Breaks
- **Hotspot Maps**: Spatial clustering via Local Moran's I and Getis-Ord G\* statistics
- **Sensitivity Report**: Monte Carlo robustness testing (999 permutations) of the RPI

---

## 📄 Citation

If you use this code or methodology in your research, please cite:

```bibtex
@article{gautam2026jharia,
  title     = {Multi-Temporal and Spatial Autocorrelation-Based Assessment of
               Mining-Induced Ecological Degradation Using a Restoration Priority Index},
  author    = {Gautam, Gaurav Kumar and Das, Manas and Kumar, Dheeraj},
  journal   = {Ecological Indicators},
  year      = {2026},
  publisher = {Elsevier},
  note      = {Under review},
  url       = {https://github.com/Gautam-ism/Geospatial-Ecological_restoration-Jhari_mining}
}
```

You can also use GitHub's **"Cite this repository"** button (top-right of this page) which reads [`CITATION.cff`](CITATION.cff).

---

## 🤝 Contributing

Contributions, issue reports, and suggestions are welcome! Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before submitting a pull request.

---

## 📜 License

This project is licensed under the **MIT License** — see [`LICENSE`](LICENSE) for full details.

---

## 🙏 Acknowledgements

- **Google Earth Engine** — Cloud-based planetary-scale geospatial analysis
- **European Space Agency (ESA)** — Sentinel-2 MSI imagery (Copernicus Programme)
- **USGS / NASA** — Landsat-8/9 OLI-TIRS imagery
- **NOAA / NASA** — VIIRS Day/Night Band nighttime light data
- **IIT (ISM) Dhanbad** — Department of Mining Engineering

---

<div align="center">

*For queries, contact: [gaukrgau@gmail.com](mailto:gaukrgau@gmail.com)*

⭐ *If this repository helped your research, please consider giving it a star!*

</div>
