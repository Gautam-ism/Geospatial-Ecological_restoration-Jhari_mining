# Stage 3 — Analysis

**Purpose:** Core analytical models — disturbance monitoring, PCA temporal
integration, active mine detection, multicollinearity screening, and model validation.

---

## Input
Google Drive: `PCA_Stacked_Band_Yearly/`, `PCA_Ready_layer/`
(Output of Stage 2)

## Output
- `PCA_Temporally_Integrated/` — PCA-compressed temporal layers
- Binary active mine mask
- VIF table (console output)
- ROC-AUC score and curve plot

---

## Notebooks

### `01_Disturbance_Monitor.ipynb` — Jharia Disturbance Monitor
| | |
|--|--|
| **Input** | Multi-layer annual stacks, VIIRS nighttime lights |
| **Output** | Annual disturbance composite scores per pixel |
| **Library** | `rasterio`, `numpy`, `scipy.ndimage` |

Constructs a **multi-criteria disturbance composite** using a hybrid
percentile + absolute threshold framework:

| Criterion | Threshold | Percentile |
|-----------|-----------|-----------|
| Mining proximity (mean) | Relaxed | 80th |
| NDVI mean | Relaxed | 35th |
| BSI mean | Standard | 70th |
| NDVI / BSI / dist std | Standard | 75th |
| LST (fire/coal) | Absolute | 98th |
| Nighttime lights | Z-score (sensor-wise) | — |

**Key fixes applied:**
- Mining mask: hybrid rule prevents over-detection
- Disturbance influence: 1,500 m with exponential decay
- Expansion zero/noise: computed without confidence mask, applied at end
- Lights mismatch: sensor-wise z-score normalization

---

### `02_Integrated_Layer_Parameters.ipynb` — Temporal PCA Integration
| | |
|--|--|
| **Input** | `PCA_Stacked_Band_Yearly/` (10 yearly 5-band stacks) |
| **Output** | `PCA_Temporally_Integrated/` — PC1, PC2, ... GeoTIFFs |
| **Method** | PCA via numpy SVD across the temporal axis |
| **Library** | `rasterio`, `numpy`, `scipy.stats` |

Compresses 10 years × 5 bands of data into principal components.
- **PC1** typically captures the dominant spatial pattern of disturbance
- **PC2** captures secondary variation (seasonality, recovery signal)
- Components explain variance printed at runtime

---

### `03_Active_Mines_Detection.ipynb` — Active Mine Classification
| | |
|--|--|
| **Input** | Annual temporal statistics (mean, std of all parameters) |
| **Output** | Binary active mine mask, percentage of valid landscape |
| **Library** | `rasterio`, `numpy`, `scipy.ndimage` |

Pixel-level decision-rule classifier using relaxed percentile thresholds:

```python
# Recalibrated thresholds (from notebook)
dist_thr       = np.nanpercentile(dist_mean[valid], 80)   # Mining proximity
ndvi_mean_thr  = np.nanpercentile(ndvi_mean[valid], 35)   # Low NDVI
bsi_mean_thr   = np.nanpercentile(bsi_mean[valid],  70)   # High BSI
```

Post-classification morphological cleaning removes isolated noise pixels.
**Output diagnostic:** total valid pixels, total active pixels, percentage.

---

### `04_Multicollinearity_ROC_AUC.ipynb` — Validation
| | |
|--|--|
| **Input** | `PCA_Temporally_Integrated/`, active mine mask, MNDWI mask |
| **Output** | VIF table, ROC-AUC curve, AUC score |
| **Library** | `statsmodels`, `scikit-learn`, `pandas`, `matplotlib`, `seaborn` |

#### Part A — VIF Screening
Variance Inflation Factor computed for all candidate parameters.
**NDMI removed** (VIF > 5.0 — collinear with Vol-NDVI).

| Parameter | VIF |
|-----------|-----|
| Vol-NDVI | < 5 ✅ |
| BSI | < 5 ✅ |
| MNDWI | < 5 ✅ |
| LST | < 5 ✅ |
| **NDMI** | **> 5 ❌ removed** |
| Disturbance | < 5 ✅ |

#### Part B — ROC-AUC Validation
- Ground truth: active mine binary mask
- Predictor: continuous RPI surface
- `sklearn.metrics.roc_curve` + `auc`
- AUC > 0.75 indicates strong discriminative ability

---

**Previous:** [Stage 2 — Preprocessing](../02_preprocessing/README.md)
**Next:** [Stage 4 — Output Mapping](../04_output_mapping/README.md)
