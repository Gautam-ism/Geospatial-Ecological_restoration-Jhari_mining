# Stage 1 — Data Acquisition (Google Earth Engine)

**Purpose:** Export multi-temporal spectral indices and satellite-derived parameters
from Google Earth Engine (GEE) to Google Drive as annual GeoTIFF rasters.

> ⚠️ **You only need to run these notebooks if you are re-exporting data from GEE.**
> If you are using the pre-processed data from the shared Google Drive folder,
> **skip to Stage 2**.

---

## Prerequisites

- GEE access approved and authenticated
- GCP project initialized (`eco-restoration-484812` or your own)
- Google Drive mounted in Colab

```python
import ee
ee.Authenticate()
ee.Initialize(project='your-gcp-project-id')
```

---

## Notebooks

### `01_Vol_NDVI.ipynb` — Volumetric NDVI
| | |
|--|--|
| **Input** | `COPERNICUS/S2_SR_HARMONIZED` (cloud prob < 20%) |
| **Output** | `GEE_VolNDVI_Refined_UTM/` — Annual mean & std NDVI (2016–2025) |
| **Key param** | Annual cloud-masked composites; UTM Zone 45N, 10 m |
| **Runtime** | ~20–40 min (GEE export queue) |

Computes annual **mean** and **standard deviation** of NDVI per pixel from cloud-masked
Sentinel-2 imagery. The volumetric approach captures both the greenness level and
inter-annual variability — key to distinguishing active mining from recovered land.

---

### `02_BSI.ipynb` — Bare Soil Index
| | |
|--|--|
| **Input** | `COPERNICUS/S2_SR_HARMONIZED` |
| **Output** | `GEE_S2_BSI_Exports_UTM/` — Annual BSI composites (2016–2025) |
| **Formula** | `BSI = ((SWIR1 + Red) - (NIR + Blue)) / ((SWIR1 + Red) + (NIR + Blue))` |
| **Runtime** | ~15–30 min |

High BSI values indicate exposed bare soil and disturbed land surfaces — a strong proxy
for active or recent mining activity.

---

### `03_CBR.ipynb` — Coal Bearing Regions
| | |
|--|--|
| **Input** | Multi-source GEE imagery + boundary vectors |
| **Output** | Jharia Coalfield boundary mask (Drive) |
| **Purpose** | Defines the spatial extent of analysis; used as a mask throughout the pipeline |
| **Runtime** | ~10 min |

---

### `04_Normal_Layer_GEE.ipynb` — Standard Parameter Exports
| | |
|--|--|
| **Input** | `COPERNICUS/S2_SR_HARMONIZED`, `LANDSAT/LC08/C02/T1_L2`, `LANDSAT/LC09/C02/T1_L2`, `NOAA/VIIRS/DNB/MONTHLY_V1/VCMCFG` |
| **Output** | `GEE_Dhanbad_LST_Final_10m/`, `GEE_S2_NDMI_Exports/`, `GEE_S2_MNDWI_Exports_UTM/` |
| **Runtime** | ~30–60 min |

Exports three remaining parameters:
- **LST** — Landsat thermal converted to °C, z-score normalized across Landsat-8 and -9 sensors, resampled to 10 m
- **NDMI** — `(NIR - SWIR1) / (NIR + SWIR1)` for soil moisture
- **MNDWI** — `(Green - SWIR1) / (Green + SWIR1)` for water body delineation

---

## Output Drive Structure

```
MyDrive/
├── all_orginal_layers/
│   ├── GEE_VolNDVI_Refined_UTM/       ← 01 output
│   ├── GEE_S2_BSI_Exports_UTM/        ← 02 output
│   ├── Jharia_Disturbance_New_Exports/ ← 03 output
│   ├── GEE_Dhanbad_LST_Final_10m/     ← 04 output
│   ├── GEE_S2_NDMI_Exports/           ← 04 output
│   └── GEE_S2_MNDWI_Exports_UTM/     ← 04 output
```

---

**Next:** [Stage 2 — Preprocessing](../02_preprocessing/README.md)
