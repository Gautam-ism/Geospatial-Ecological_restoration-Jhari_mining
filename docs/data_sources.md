# Satellite Data Sources & GEE Collection IDs

All satellite data was accessed and preprocessed using **Google Earth Engine (GEE)**.
GCP Project used: `eco-restoration-484812`

---

## GEE Collections Used

| Index | GEE Collection ID | Sensor | Bands Used | Resolution |
|-------|-----------------|--------|-----------|-----------|
| Sentinel-2 (SR) | `COPERNICUS/S2_SR_HARMONIZED` | MSI | B2 (Blue), B3 (Green), B4 (Red), B8 (NIR), B11 (SWIR1), B12 (SWIR2) | 10 m |
| Landsat-8 (LST) | `LANDSAT/LC08/C02/T1_L2` | OLI-TIRS | ST_B10 | 30 m |
| Landsat-9 (LST) | `LANDSAT/LC09/C02/T1_L2` | OLI-TIRS | ST_B10 | 30 m |
| VIIRS Nighttime | `NOAA/VIIRS/DNB/MONTHLY_V1/VCMCFG` | DNB | avg_rad | 500 m |
| Cloud Mask | `COPERNICUS/S2_CLOUD_PROBABILITY` | — | probability | 10 m |

---

## Temporal Coverage

| Year | Sentinel-2 Scenes (approx.) | Landsat-8/9 Scenes (approx.) |
|------|---------------------------|------------------------------|
| 2016 | ~120 | ~20 |
| 2017 | ~130 | ~22 |
| 2018 | ~135 | ~22 |
| 2019 | ~140 | ~24 |
| 2020 | ~145 | ~24 |
| 2021 | ~150 | ~26 |
| 2022 | ~150 | ~26 |
| 2023 | ~155 | ~28 |
| 2024 | ~155 | ~28 |
| 2025 | ~80 (partial) | ~14 (partial) |

Cloud filter: cloud probability < 20% (Sentinel-2); cloud cover < 30% (Landsat)

---

## Export Configuration

All layers exported to Google Drive with the following settings:

```python
# GEE Export Parameters
export_params = {
    'scale': 10,                          # 10 m resolution
    'crs': 'EPSG:32645',                  # UTM Zone 45N
    'region': jharia_geometry,            # Jharia Coalfield boundary
    'fileFormat': 'GeoTIFF',
    'maxPixels': 1e13,
    'folder': 'GEE_Exports'
}
```

---

## Google Drive Data Access

📁 **[Processed Data Folder (Google Drive)](https://drive.google.com/drive/folders/1xVJPB5f7Yx63zFE0Ow2YkM497FeEwkWM?usp=sharing)**

See [`data/README.md`](../data/README.md) for the full folder structure and access instructions.

---

## Public Data Portals

If you need to re-run GEE exports from scratch, all source data is freely available:

| Data | Portal |
|------|--------|
| Sentinel-2 | [Copernicus Open Access Hub](https://scihub.copernicus.eu/) |
| Landsat-8/9 | [USGS EarthExplorer](https://earthexplorer.usgs.gov/) |
| VIIRS | [NASA Earthdata](https://earthdata.nasa.gov/) |
| GEE Access | [signup.earthengine.google.com](https://signup.earthengine.google.com/) |
