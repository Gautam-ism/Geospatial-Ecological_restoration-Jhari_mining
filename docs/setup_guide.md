# Setup Guide

Step-by-step instructions to set up your environment and run the analysis pipeline.

---

## Prerequisites

- A **Google Account**
- Access to **Google Earth Engine** (free for research — [sign up here](https://signup.earthengine.google.com/))
- A **Google Cloud Project** with Earth Engine API enabled
- Access to **Google Colab** (recommended) or a local Python 3.9+ environment

---

## Step 1: Request Google Earth Engine Access

1. Go to [signup.earthengine.google.com](https://signup.earthengine.google.com/)
2. Sign in with your Google account and submit an access request
3. Approval typically takes 1–3 business days for academic users

---

## Step 2: Create a Google Cloud Project

1. Go to [console.cloud.google.com](https://console.cloud.google.com/)
2. Click **"New Project"** and give it a name (e.g. `jharia-mining-research`)
3. Note your **Project ID** — you'll need it to initialize GEE
4. Enable the **Earth Engine API**:
   - Go to `APIs & Services → Library`
   - Search "Earth Engine API" → Enable

---

## Step 3: Clone the Repository

```bash
git clone https://github.com/Gautam-ism/Geospatial-Ecological_restoration-Jhari_mining.git
cd Geospatial-Ecological_restoration-Jhari_mining
```

---

## Step 4: Install Dependencies

### Option A — Google Colab (Recommended)
Run this cell at the top of any notebook:
```python
!pip install -r requirements.txt -q
```

### Option B — Local Environment
```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

pip install -r requirements.txt
```

---

## Step 5: Authenticate Google Earth Engine

Run this once per environment (Colab or local):

```python
import ee

# First-time authentication
ee.Authenticate()

# Initialize with your GCP project ID
ee.Initialize(project='your-gcp-project-id')
```

In Colab, this opens a browser window for OAuth login. Follow the prompts and paste the token when prompted.

---

## Step 6: Mount Google Drive (Colab Only)

All notebooks include this at the top. Run when prompted:

```python
from google.colab import drive
drive.mount('/content/drive')
```

Your Drive will be accessible at `/content/drive/MyDrive/`.

---

## Step 7: Access the Research Data

The processed raster layers are hosted on Google Drive:

📁 **[Open the Data Folder](https://drive.google.com/drive/folders/1xVJPB5f7Yx63zFE0Ow2YkM497FeEwkWM?usp=sharing)**

1. Open the link above
2. Right-click the folder → **"Add shortcut to Drive"** → add to `My Drive`
3. This makes the data accessible in Colab at `/content/drive/MyDrive/`

See [`data/README.md`](../data/README.md) for the full folder structure.

---

## Step 8: Run the Pipeline

Execute notebooks **in order within each stage**:

### Stage 1 — Data Acquisition
> ⚠️ Only needed if re-exporting from GEE. Skip if using the provided Drive data.

```
notebooks/01_data_acquisition/
  01_Vol_NDVI.ipynb           ← Run first
  02_BSI.ipynb
  03_CBR.ipynb
  04_Normal_Layer_GEE.ipynb   ← Run last
```

### Stage 2 — Preprocessing
```
notebooks/02_preprocessing/
  01_Band_Extraction.ipynb
  02_Layer_Inversion.ipynb
  03_Normalization_0_to_1.ipynb
  04_Layers_Stacking.ipynb
  05_MNDWI_Binary_Masking.ipynb
```

### Stage 3 — Analysis
```
notebooks/03_analysis/
  01_Disturbance_Monitor.ipynb
  02_Integrated_Layer_Parameters.ipynb
  03_Active_Mines_Detection.ipynb
  04_Multicollinearity_ROC_AUC.ipynb
```

### Stage 4 — Output Mapping
```
notebooks/04_output_mapping/
  01_RPI_Zonation_Map.ipynb
  02_Jenks_Natural_Breaks.ipynb
  03_Moran_Getis_Hotspot_MonteCarlo.ipynb   ← Final output
```

---

## Common Issues & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `EEException: Not signed up for Earth Engine` | GEE access not approved | Wait for approval email from Google |
| `FileNotFoundError: /content/drive/MyDrive/...` | Drive not mounted or wrong path | Re-run the `drive.mount()` cell |
| `rasterio.errors.NotGeoreferencedWarning` | Missing CRS metadata | Ensure GEE exports use `crs='EPSG:32645'` |
| `MemoryError` in Moran/Getis notebook | Array too large at 10 m | The notebook uses 90 m block reduction — ensure `block_reduce` is called |
| `ImportError: No module named 'jenkspy'` | Not installed | Run `!pip install jenkspy` at top of notebook |

---

## Contact

For setup questions: 📧 [gaukrgau@gmail.com](mailto:gaukrgau@gmail.com)
