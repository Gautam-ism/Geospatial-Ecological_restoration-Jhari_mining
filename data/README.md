# Data Access

## Overview

Due to the large size of processed raster datasets (~7 GB of GeoTIFF files), data is **not included in this repository**. All data is hosted on **Google Drive** and accessed via **Google Colab** at notebook runtime.

---

## 📁 Access the Data

**👉 [Open the Research Data Folder on Google Drive](https://drive.google.com/drive/folders/1xVJPB5f7Yx63zFE0Ow2YkM497FeEwkWM?usp=sharing)**

> To use in Colab: right-click the folder → **"Add shortcut to Drive"** → place in `My Drive`

---

## Google Drive Folder Structure

```
MyDrive/
│
├── all_orginal_layers/                           # Raw GEE exports (Stage 1 output)
│   ├── Jharia_Disturbance_New_Exports/           # Annual disturbance composites
│   ├── GEE_S2_BSI_Exports_UTM/                   # Bare Soil Index (2016–2025)
│   ├── GEE_Dhanbad_LST_Final_10m/                # Land Surface Temperature
│   ├── GEE_S2_NDMI_Exports/                      # NDMI layers
│   ├── GEE_S2_MNDWI_Exports_UTM/                 # MNDWI layers
│   └── GEE_VolNDVI_Refined_UTM/                  # Volumetric NDVI
│
├── Extracted_Light_Bands/                        # Extracted VIIRS nighttime bands
├── invertd_ditubnce/                             # Inverted disturbance layers
│
├── Raw_Stacked_Band_parameters/                  # Normalized yearly stacks
│   └── GEE_S2_BSI_Exports_UTM/                   # [0,1] normalized BSI
│
├── PCA_Ready_layer/                              # PCA-aligned layers (Stage 2 final)
│   ├── GEE_VolNDVI_Refined_UTM/                  # Normalized Vol-NDVI
│   ├── GEE_S2_NDMI_Exports/                      # Normalized NDMI
│   ├── GEE_S2_MNDWI_Exports_UTM/                 # Normalized MNDWI
│   ├── Inverted Disturbance Bands for PCA/        # Inverted & normalized disturbance
│   └── Inverted_BSI_for_PCA/                     # Inverted BSI
│
├── PCA_Stacked_Band_Yearly/                      # Multi-band yearly GeoTIFFs
│   ├── MNDWI_YearlyStack.tif                     # Water mask stack
│   ├── VolNDVI_YearlyStack.tif
│   ├── BSI_YearlyStack.tif
│   ├── LST_YearlyStack.tif
│   └── Disturbance_YearlyStack.tif
│
├── PCA_Temporally_Integrated/                    # PCA-compressed outputs (Stage 3)
│   ├── PC1_Integrated.tif
│   └── PC2_Integrated.tif
│
├── PCA_RPI_Output/                               # Final RPI products (Stage 4)
│   ├── Final_Continuous_RPI_Fused.tif            # ← Main output: continuous RPI
│   └── RPI_Zonation_Jenks5.tif                   # Classified 5-zone map
│
└── Extracted_Total_Bands/                        # All individual bands combined
```

---

## Projection & Resolution

| Property | Value |
|----------|-------|
| **CRS** | UTM Zone 45N (EPSG:32645) |
| **Resolution** | 10 m (Sentinel-2 native; LST resampled from 30 m) |
| **Format** | GeoTIFF (`.tif`) |
| **NoData value** | `-9999.0` |

---

## Re-running GEE Exports

If you want to reproduce the raw data exports from scratch, run the notebooks in `notebooks/01_data_acquisition/` with your own GCP project ID.

Substitute `'eco-restoration-484812'` with your own project:
```python
ee.Initialize(project='your-gcp-project-id')
```

See [`docs/data_sources.md`](../docs/data_sources.md) for all GEE collection IDs and export parameters.

---

## Contact

For data access issues: 📧 [gaukrgau@gmail.com](mailto:gaukrgau@gmail.com)
