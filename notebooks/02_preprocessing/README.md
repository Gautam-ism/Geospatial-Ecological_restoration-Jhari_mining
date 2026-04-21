# Stage 2 — Preprocessing

**Purpose:** Transform raw GEE exports into clean, normalized, analysis-ready
raster layers. All outputs are written to Google Drive.

---

## Input
Google Drive folder: `all_orginal_layers/`
(Output of Stage 1, or downloaded from the shared data folder)

## Output
Google Drive folders:
- `Raw_Stacked_Band_parameters/` — normalized individual layers
- `PCA_Ready_layer/` — inverted and PCA-aligned layers
- `PCA_Stacked_Band_Yearly/` — yearly 5-band GeoTIFF stacks
- Binary MNDWI water mask

---

## Notebooks

### `01_Band_Extraction.ipynb` — Band Extraction
| | |
|--|--|
| **Input** | Raw multi-band GEE exports (`all_orginal_layers/`) |
| **Output** | `Extracted_Total_Bands/`, `Extracted_Light_Bands/` |
| **Library** | `rasterio`, `os` |

Separates individual yearly bands from multi-band GeoTIFF export files.
Also extracts VIIRS nighttime light bands independently for sensor-wise normalization.

---

### `02_Layer_Inversion.ipynb` — Layer Inversion
| | |
|--|--|
| **Input** | Raw BSI and Disturbance bands |
| **Output** | `Inverted_BSI_for_PCA/`, `Inverted Disturbance Bands for PCA/` |
| **Formula** | `inverted = 1.0 - layer` |
| **Library** | `rasterio`, `numpy` |

Inverts BSI and Disturbance layers so that **higher values = greater ecological
degradation** across all parameters — required for directionally consistent PCA.

---

### `03_Normalization_0_to_1.ipynb` — Min-Max Normalization
| | |
|--|--|
| **Input** | Raw extracted bands |
| **Output** | `Raw_Stacked_Band_parameters/` (suffix `_norm01`) |
| **Formula** | `x_norm = (x - x_min) / (x_max - x_min)` |
| **NoData** | `-9999.0` |
| **Library** | `rasterio`, `numpy` |

Normalizes each layer independently to the `[0, 1]` range per year, making
all spectral parameters comparable regardless of original scale.
NoData pixels (value = `-9999`) are masked before computing statistics.

---

### `04_Layers_Stacking.ipynb` — Yearly Layer Stacking
| | |
|--|--|
| **Input** | `PCA_Ready_layer/` — all 5 normalized parameters |
| **Output** | `PCA_Stacked_Band_Yearly/` — one multi-band TIF per year |
| **Band order** | `[Vol-NDVI, NDMI, MNDWI, BSI, Disturbance]` |
| **Years** | 2016–2025 (10 files) |
| **Library** | `rasterio`, `numpy` |

Stacks all 5 PCA-ready layers into a single yearly GeoTIFF for temporal
PCA integration in Stage 3.

---

### `05_MNDWI_Binary_Masking.ipynb` — Water Body Masking
| | |
|--|--|
| **Input** | `PCA_Stacked_Band_Yearly/MNDWI_YearlyStack.tif` |
| **Output** | Binary water mask GeoTIFF |
| **Threshold** | Otsu automatic + validated fixed threshold (0.4989) |
| **Library** | `rasterio`, `numpy`, `skimage.filters`, `rasterio.features` |

Generates a binary mask of water bodies using Otsu's threshold on the
MNDWI yearly stack. Morphological sieving removes isolated noise pixels.
Water pixels are excluded from all subsequent analysis stages.

---

## Key Configuration Constants

Each notebook uses a `CONFIGURATION` block at the top. Check and update
these paths for your Drive setup:

```python
# Example from 04_Layers_Stacking.ipynb
BASE_DIR = '/content/drive/MyDrive/PCA_Ready_layer'
OUT_DIR  = '/content/drive/MyDrive/PCA_Stacked_Band_Yearly'
YEARS    = range(2016, 2026)
```

---

**Previous:** [Stage 1 — Data Acquisition](../01_data_acquisition/README.md)
**Next:** [Stage 3 — Analysis](../03_analysis/README.md)
