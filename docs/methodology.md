# Research Methodology

**Paper:** Multi-Temporal and Spatial Autocorrelation-Based Assessment of Mining-Induced Ecological Degradation Using a Restoration Priority Index
**Authors:** Gaurav Kumar Gautam, Manas Das, Dheeraj Kumar
**Affiliation:** Department of Mining Engineering, IIT (ISM) Dhanbad, Jharkhand, India
**Target Journal:** Ecological Indicators (Elsevier)

---

## 1. Study Area

**Jharia Coalfield**, Dhanbad District, Jharkhand, India
- Geographic extent: ~23.5°N–24.1°N, 86.1°E–86.7°E
- Area: ~453 km²
- India's premier coking coal reserve, mined continuously since 1894
- Subject to active underground coal fires, subsidence, and surface mining
- Significant ecological and public health concerns due to ongoing degradation

---

## 2. Data Sources

| Parameter | Dataset | GEE Collection ID | Period | Native Resolution |
|-----------|---------|------------------|--------|------------------|
| Vol-NDVI | Sentinel-2 SR | `COPERNICUS/S2_SR_HARMONIZED` | 2016–2025 | 10 m |
| BSI | Sentinel-2 SR | `COPERNICUS/S2_SR_HARMONIZED` | 2016–2025 | 10 m |
| MNDWI | Sentinel-2 SR | `COPERNICUS/S2_SR_HARMONIZED` | 2016–2025 | 10 m |
| NDMI | Sentinel-2 SR | `COPERNICUS/S2_SR_HARMONIZED` | 2016–2025 | 10 m |
| LST | Landsat-8/9 | `LANDSAT/LC08/C02/T1_L2`, `LANDSAT/LC09/C02/T1_L2` | 2016–2025 | 30 m → 10 m |
| Nighttime Lights | VIIRS DNB | `NOAA/VIIRS/DNB/MONTHLY_V1/VCMCFG` | 2016–2025 | 500 m |
| Disturbance | Composite | Multi-source | 2016–2025 | 10 m |

All exports performed from GEE to Google Drive in **UTM Zone 45N projection (EPSG:32645)** as annual GeoTIFF files.

---

## 3. Stage 1: Data Acquisition (GEE)

### 3.1 Volumetric NDVI (Vol-NDVI)
- Sentinel-2 cloud-masked composites (cloud probability < 20%)
- Annual mean and standard deviation of NDVI computed per pixel
- Captures both greenness level and inter-annual variability
- **Formula:** `NDVI = (NIR - Red) / (NIR + Red)` → annual mean + std stacked

### 3.2 Bare Soil Index (BSI)
- Highlights exposed/disturbed bare soil — key indicator of mining activity
- **Formula:** `BSI = ((SWIR1 + Red) - (NIR + Blue)) / ((SWIR1 + Red) + (NIR + Blue))`

### 3.3 Modified NDWI (MNDWI)
- Used for water body delineation and exclusion from analysis
- **Formula:** `MNDWI = (Green - SWIR1) / (Green + SWIR1)`

### 3.4 NDMI (Normalized Difference Moisture Index)
- Sensitive to vegetation water content; distinguishes wet vs. dry disturbance
- **Formula:** `NDMI = (NIR - SWIR1) / (NIR + SWIR1)`

### 3.5 Land Surface Temperature (LST)
- Landsat-8/9 thermal band (Band 10) converted to degrees Celsius
- Z-score normalized across sensors to account for instrument differences
- Identifies thermal anomalies from underground coal fires and active mining

### 3.6 Coal Bearing Regions (CBR)
- Delineates the formal Jharia coalfield boundary
- Used as an analysis mask throughout the pipeline

---

## 4. Stage 2: Preprocessing

### 4.1 Band Extraction
Individual yearly bands extracted from multi-band GEE export files using `rasterio`. Each year (2016–2025) stored as a separate GeoTIFF.

### 4.2 Layer Inversion
BSI and Disturbance layers inverted (`inverted = 1 - layer`) to align the direction of all parameters for PCA: higher values = greater degradation throughout.

### 4.3 Normalization [0, 1]
Per-layer, per-year min-max normalization:
```
normalized = (x - x_min) / (x_max - x_min)
```
Applied independently to each yearly layer to ensure comparability across time.

### 4.4 Water Body Masking (MNDWI)
Binary water mask computed using **Otsu's automatic threshold** on the MNDWI yearly stack.
- Fixed threshold validated at MNDWI = 0.4989 (theoretical normalized value)
- Water pixels excluded from all subsequent analysis
- Morphological sieving applied to remove isolated noise pixels

### 4.5 Yearly Layer Stacking
All 5 parameters stacked per year into a single multi-band GeoTIFF:
`[Vol-NDVI | BSI | MNDWI | NDMI | Disturbance]` × 10 years

---

## 5. Stage 3: Analysis

### 5.1 Disturbance Composite Scoring
Multi-criteria composite using hybrid **percentile + absolute threshold** rules:

| Variable | Threshold Type | Percentile |
|----------|---------------|-----------|
| dist_mean | Percentile (relaxed) | 80th |
| ndvi_mean | Percentile (relaxed) | 35th |
| bsi_mean | Percentile | 70th |
| ndvi_std | Percentile | 75th |
| bsi_std | Percentile | 75th |
| dist_std | Percentile | 75th |
| Nighttime lights | Sensor-wise z-score → [0,1] | — |
| LST | Absolute (98th percentile hotspot) | 98th |
| Expansion | Without confidence mask, applied at end | — |

Influence distance fixed at **1,500 m** with exponential decay.

### 5.2 Temporal PCA Integration
Yearly 5-band stacks (2016–2025) input to PCA across the temporal axis.
- First 2 principal components retained (typically >85% explained variance)
- Reduces 10-year multi-parameter time series to interpretable disturbance gradients
- Implemented using `numpy` SVD decomposition with `rasterio` for I/O

### 5.3 Active Mine Detection
Pixel-level decision-rule classifier using relaxed percentile thresholds on temporal statistics:
- Identifies pixels with persistent high BSI, low NDVI, high disturbance proximity
- Morphological cleaning using `scipy.ndimage` (binary fill, erosion/dilation)
- Output: binary active mine mask + percentage of valid landscape classified

### 5.4 Multicollinearity Screening (VIF)
Variance Inflation Factor computed for all 5 parameters using `statsmodels`:
- **NDMI removed** (VIF > 5.0 — high collinearity with Vol-NDVI)
- Final 4-parameter model used for RPI construction

### 5.5 ROC-AUC Validation
- Active mine binary mask used as ground truth
- RPI continuous scores as the predictor
- `scikit-learn` `roc_curve` + `auc` functions
- Assesses how well the RPI discriminates active mining zones

---

## 6. Stage 4: Output Mapping

### 6.1 RPI Construction
Weighted linear combination of PCA-integrated layers:

```
RPI = w₁·Vol-NDVI_inv + w₂·BSI + w₃·LST + w₄·Disturbance
```

Two model variants computed:
- **Single-weight model**: uniform PCA loading-derived weights
- **Fused dual-weight model**: averaged across two independent weight sets for robustness

Output: `Final_Continuous_RPI_Fused.tif` — continuous pixel-level priority score

### 6.2 Jenks Natural Breaks Classification
RPI continuous scores classified into **5 priority zones** using `jenkspy`:

| Zone | Priority Level | Description |
|------|---------------|-------------|
| 5 | Very High | Severely degraded — immediate restoration needed |
| 4 | High | Significantly disturbed |
| 3 | Moderate | Partially disturbed — monitoring required |
| 2 | Low | Mildly affected |
| 1 | Very Low | Relatively undisturbed |

### 6.3 Spatial Autocorrelation Analysis
**Spatial resolution reduced to 90 m** via block averaging (`skimage.measure.block_reduce`) for computational feasibility.

#### Local Moran's I (LISA)
- Identifies spatial clusters (HH, LL) and spatial outliers (HL, LH)
- KNN spatial weights matrix (k = 8)
- **999 Monte Carlo permutations** for significance testing (p < 0.05)

#### Getis-Ord G\* Statistic
- Identifies statistically significant **hotspots** (high-high clusters) and **cold spots** (low-low clusters)
- Same KNN weights matrix (k = 8)
- Z-score and p-value maps produced

---

## 7. Sensitivity Analysis

Monte Carlo sensitivity analysis performed:
- Random perturbation (±10%) applied to each RPI layer weight independently
- 999 iterations per parameter
- Coefficient of Variation (CV) computed per pixel to quantify model stability
- Identifies which parameters most strongly drive RPI uncertainty

---

## 8. Software & Tools

| Tool | Version | Use |
|------|---------|-----|
| Google Earth Engine | Cloud | Data acquisition & processing |
| Google Colab | — | Notebook execution environment |
| Python | 3.10 | Analysis language |
| rasterio | ≥ 1.3.0 | Raster I/O |
| numpy / scipy | ≥ 1.24 | Numerical computation |
| libpysal / esda | ≥ 4.9 / 2.5 | Spatial statistics |
| jenkspy | ≥ 0.3.3 | Jenks classification |
| scikit-learn | ≥ 1.3 | ROC-AUC |
| statsmodels | ≥ 0.14 | VIF |

---

## 9. Citation

```bibtex
@article{gautam2026jharia,
  title   = {Multi-Temporal and Spatial Autocorrelation-Based Assessment of
             Mining-Induced Ecological Degradation Using a Restoration Priority Index},
  author  = {Gautam, Gaurav Kumar and Das, Manas and Kumar, Dheeraj},
  journal = {Ecological Indicators},
  year    = {2026},
  publisher = {Elsevier},
  note    = {Under review}
}
```
