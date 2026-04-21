# Stage 4 — Output Mapping

**Purpose:** Generate the final Restoration Priority Index (RPI), classify it into
priority zones, and perform spatial autocorrelation analysis with sensitivity testing.
These are the **final paper-ready outputs**.

---

## Input
Google Drive: `PCA_Temporally_Integrated/`, `PCA_Ready_layer/`, active mine binary mask
(Output of Stage 3)

## Output
- `PCA_RPI_Output/Final_Continuous_RPI_Fused.tif` — continuous RPI surface
- `RPI_Zonation_Jenks5.tif` — 5-class priority map
- Hotspot maps (Local Moran's I clusters, Getis-Ord G\* Z-scores)
- Monte Carlo sensitivity report

---

## Notebooks

### `01_RPI_Zonation_Map.ipynb` — Restoration Priority Index
| | |
|--|--|
| **Input** | `PCA_Temporally_Integrated/`, MNDWI mask |
| **Output** | `Final_Continuous_RPI_Fused.tif` |
| **Library** | `rasterio`, `numpy`, `matplotlib` |

Constructs the RPI as a weighted linear combination of PCA-integrated layers:

```
RPI = w₁·Vol-NDVI_inv + w₂·BSI + w₃·LST + w₄·Disturbance
```

**Two weight models computed:**

| Model | Weights | Purpose |
|-------|---------|---------|
| Single-weight | PCA loading-derived | Primary model |
| Dual-weight (fused) | Average of 2 weight sets | Robustness check |

Final output `Final_Continuous_RPI_Fused.tif` is the mean of both models.
Higher RPI = higher degradation = higher restoration priority.

---

### `02_Jenks_Natural_Breaks.ipynb` — Priority Zone Classification
| | |
|--|--|
| **Input** | `Final_Continuous_RPI_Fused.tif`, MNDWI mask |
| **Output** | `RPI_Zonation_Jenks5.tif` — classified 5-zone map |
| **Library** | `jenkspy`, `rasterio`, `numpy`, `matplotlib` |

Classifies the continuous RPI into **5 priority zones** using Jenks Natural Breaks —
an algorithm that minimizes within-class variance while maximizing between-class variance.

| Zone | Priority | Pixel Value | Description |
|------|----------|------------|-------------|
| 5 | Very High | 5 | Severely degraded — immediate action needed |
| 4 | High | 4 | Significantly disturbed |
| 3 | Moderate | 3 | Partially disturbed — monitor |
| 2 | Low | 2 | Mildly affected |
| 1 | Very Low | 1 | Relatively undisturbed |

Break values are computed from the valid (non-water) pixel distribution and
printed at runtime for reporting in the paper.

---

### `03_Moran_Getis_Hotspot_MonteCarlo.ipynb` — Spatial Statistics & Sensitivity
| | |
|--|--|
| **Input** | `Final_Continuous_RPI_Fused.tif`, MNDWI mask |
| **Output** | Local Moran's I map, Getis-Ord G\* Z-score map, sensitivity CV map |
| **Library** | `libpysal`, `esda`, `skimage.measure`, `rasterio`, `numpy`, `matplotlib` |

#### Spatial Resolution
RPI resampled from 10 m → **90 m** via block averaging (`skimage.measure.block_reduce`)
for computational feasibility of spatial weights computation.

#### Local Moran's I (LISA)
- Spatial weights: **KNN (k = 8)**
- Identifies: HH clusters, LL clusters, HL outliers, LH outliers
- Significance: **999 Monte Carlo permutations**, p < 0.05

#### Getis-Ord G\* Statistic
- Same KNN (k = 8) spatial weights
- Outputs: Z-score and p-value maps
- High +Z → statistically significant **hotspot** (high-high cluster)
- Low –Z → statistically significant **cold spot** (low-low cluster)

#### Monte Carlo Sensitivity Analysis
- ±10% random perturbation applied to each RPI layer weight independently
- **999 iterations** per parameter
- Coefficient of Variation (CV) computed per pixel
- Identifies which parameters most drive RPI uncertainty

---

## Final Deliverables Summary

| File | Description | Used in Paper |
|------|-------------|--------------|
| `Final_Continuous_RPI_Fused.tif` | Continuous RPI surface | Fig. X |
| `RPI_Zonation_Jenks5.tif` | 5-class priority zones | Fig. X, Table X |
| Local Moran's I map | Spatial clusters & outliers | Fig. X |
| Getis-Ord G\* map | Hotspot / cold spot areas | Fig. X |
| Sensitivity CV map | RPI uncertainty surface | Supplementary |

---

**Previous:** [Stage 3 — Analysis](../03_analysis/README.md)
**Back to pipeline overview:** [notebooks/README.md](../README.md)
