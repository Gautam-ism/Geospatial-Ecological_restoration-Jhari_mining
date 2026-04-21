# Notebook Pipeline

This directory contains all analysis notebooks for the study:

> **Multi-Temporal and Spatial Autocorrelation-Based Assessment of Mining-Induced
> Ecological Degradation Using a Restoration Priority Index**
> Gaurav Kumar Gautam, Manas Das, Dheeraj Kumar — IIT (ISM) Dhanbad

---

## Pipeline at a Glance

```
 ┌─────────────────────────────────────────────────────────────────────────────┐
 │                        COMPLETE ANALYSIS PIPELINE                           │
 ├─────────────────────┬───────────────────────┬──────────────────────────────┤
 │   INPUTS            │   PROCESSING          │   OUTPUTS                    │
 ├─────────────────────┼───────────────────────┼──────────────────────────────┤
 │ Sentinel-2 (GEE)    │  → 01_data_acq        │  Raw GEE exports (Drive)     │
 │ Landsat-8/9 (GEE)   │  → 02_preprocessing   │  Normalized stacks (Drive)   │
 │ VIIRS DNB (GEE)     │  → 03_analysis        │  RPI surface + mine mask     │
 │                     │  → 04_output_mapping  │  Zonation + hotspot maps     │
 └─────────────────────┴───────────────────────┴──────────────────────────────┘
```

---

## Stage Directories

| Stage | Folder | Notebooks | Description |
|-------|--------|-----------|-------------|
| 1 | [`01_data_acquisition/`](01_data_acquisition/) | 4 | Google Earth Engine exports |
| 2 | [`02_preprocessing/`](02_preprocessing/) | 5 | Raster preparation & normalization |
| 3 | [`03_analysis/`](03_analysis/) | 4 | Core models & statistical validation |
| 4 | [`04_output_mapping/`](04_output_mapping/) | 3 | RPI generation & spatial statistics |

---

## Execution Order

Always run notebooks **in numerical order within each stage**, completing one stage
before proceeding to the next.

```
Stage 1  →  Stage 2  →  Stage 3  →  Stage 4
(GEE)       (Prep)      (Analysis)  (Maps)
```

> ⚠️ Stage 1 requires an active GEE project and exports data to Google Drive.
> If using the pre-processed data from the shared Drive folder, you can start at Stage 2.

---

## Data Flow Between Stages

```
Stage 1 Output ──────────────────→ Stage 2 Input
  all_orginal_layers/ (Drive)         Band_extraction, Inversion,
  GEE_VolNDVI_Refined_UTM/            Normalization, Stacking,
  GEE_S2_BSI_Exports_UTM/            MNDWI_Masking
  GEE_Dhanbad_LST_Final_10m/
  ...

Stage 2 Output ──────────────────→ Stage 3 Input
  PCA_Ready_layer/ (Drive)            Disturbance_Monitor
  PCA_Stacked_Band_Yearly/ (Drive)    Integrated_Layer_Parameters
                                      Active_Mines_Detection
                                      Multicollinearity_ROC_AUC

Stage 3 Output ──────────────────→ Stage 4 Input
  PCA_Temporally_Integrated/ (Drive)  RPI_Zonation_Map
  Active mine binary mask             Jenks_Natural_Breaks
                                      Moran_Getis_Hotspot_MonteCarlo

Stage 4 Output ───────────────────→ Final Results
  Final_Continuous_RPI_Fused.tif      → Paper figures
  RPI_Zonation_Jenks5.tif            → Table results
  Hotspot Z-score maps               → Supplementary data
```

---

## Quick Reference — All Notebooks

| # | Notebook | Key Input | Key Output |
|---|----------|-----------|-----------|
| 1.1 | `01_Vol_NDVI.ipynb` | Sentinel-2 GEE | VolNDVI annual TIFs (Drive) |
| 1.2 | `02_BSI.ipynb` | Sentinel-2 GEE | BSI annual TIFs (Drive) |
| 1.3 | `03_CBR.ipynb` | Multi-source GEE | Coal boundary mask (Drive) |
| 1.4 | `04_Normal_Layer_GEE.ipynb` | S2 + Landsat GEE | LST, NDMI, MNDWI TIFs (Drive) |
| 2.1 | `01_Band_Extraction.ipynb` | Raw Drive exports | Individual year bands |
| 2.2 | `02_Layer_Inversion.ipynb` | BSI, Disturbance bands | Inverted layers |
| 2.3 | `03_Normalization_0_to_1.ipynb` | Raw bands | [0,1] normalized rasters |
| 2.4 | `04_Layers_Stacking.ipynb` | Normalized layers | Yearly 5-band stacks |
| 2.5 | `05_MNDWI_Binary_Masking.ipynb` | MNDWI yearly stack | Binary water mask |
| 3.1 | `01_Disturbance_Monitor.ipynb` | Multi-layer stacks | Disturbance composite scores |
| 3.2 | `02_Integrated_Layer_Parameters.ipynb` | Yearly stacks | PCA-compressed layers |
| 3.3 | `03_Active_Mines_Detection.ipynb` | Temporal statistics | Binary mine mask |
| 3.4 | `04_Multicollinearity_ROC_AUC.ipynb` | All layers + mine mask | VIF table, ROC-AUC score |
| 4.1 | `01_RPI_Zonation_Map.ipynb` | PCA layers | Continuous RPI surface |
| 4.2 | `02_Jenks_Natural_Breaks.ipynb` | RPI surface | 5-class priority map |
| 4.3 | `03_Moran_Getis_Hotspot_MonteCarlo.ipynb` | RPI surface | Hotspot maps, sensitivity report |

---

## Setup

See [`docs/setup_guide.md`](../docs/setup_guide.md) for full environment setup instructions.
