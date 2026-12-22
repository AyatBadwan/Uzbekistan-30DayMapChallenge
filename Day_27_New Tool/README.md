# 🤖🌾 Day 27: New Tool — An AI Draws the Fields (Fergana Valley & Mirzachul, Uzbekistan)

A zero-shot geospatial AI segmentation workflow in **Google Colab** using Meta's **Segment Anything Model 2 (`SAM 2`)**, **`segment-geospatial` (`samgeo2`)**, and **Copernicus Sentinel-2 (`10 m`)** imagery—automatically detecting hundreds of agricultural field boundaries in **Uzbekistan's Fergana Valley**, converting pixel masks into vector polygons, measuring field sizes in hectares, classifying active crops vs. harvested soil via **NDVI**, and comparing smallholder patchwork plots against large Soviet-era fields in **Mirzachul** 🇺🇿🛰️

<p align="center">
  <img src="fields.png" alt="SAM 2 Yellow Outlines Over Fergana Valley Sentinel-2 Imagery" width="49%">
  <img src="ai_fields.png" alt="AI-Segmented Fergana Valley Fields Coloured by NDVI" width="49%">
</p>

---

## 📊 Key Findings & Geospatial AI Insights (`July 2025`)

### 1. Prompt Engineering & Grid Density (`88` ➔ `434` Objects)
* **Default Grid (`32 × 32` = `1,024` points):** With default `automatic=True` settings on a `6 × 6 km` Fergana Valley scene (`2025-07-04`, `10 m` resolution), `sam2-hiera-large` detected **88** objects—missing many smallholder plots (~5 ha ≈ `22 × 22` pixels).
* **Tuned High-Density Grid (`64 × 64` = `4,096` points):** Increasing `points_per_side=64` and relaxing thresholds (`pred_iou_thresh=0.7`, `stability_score_thresh=0.85`) jumped detections nearly 5× to **434** objects, cleanly outlining almost every field boundary.

### 2. Vector Conversion, Field Sizes & Double-Cropping (`NDVI`)
* **Fergana Valley (`359` Valid Fields, `2,798 ha` Total):** Vectorizing masks with `rasterio.features.shapes` and filtering out non-field artifacts (`< 0.5 ha` crumbs and `> 60 ha` roads/villages) yielded **359** agricultural parcels with a median area of **6.8 ha** (`~260 m × 260 m`, mostly `3–12 ha`).
* **Summer Double-Cropping Signature (`July 2025` NDVI):**
  * **120 Green Fields (`NDVI > 0.5`):** Active mid-summer crops (cotton, maize, orchards, vegetables).
  * **150 Bare Fields (`NDVI < 0.3`):** Recently harvested winter wheat plots (`June` harvest) awaiting a second summer crop.
  * **89 Transitional Fields (`NDVI 0.3–0.5`):** Newly planted or emerging second-season crops.
* **Single-Click Interactive Segmentation:** Demonstrated point-prompted inference (`automatic=False`, `point_coords=[[lng, lat]]`), isolating an individual **12.8 ha** field from a single coordinate click.

### 3. Regional Field Morphology: Fergana Valley vs. Mirzachul (`Hungry Steppe`)
* **More Than 2× Larger Fields in Mirzachul:** Running the identical `SAM 2` pipeline over **Mirzachul** (`Syrdarya` region, `2025-07-17`) detected **156** fields with a median area of **14.8 ha**—more than double the **6.8 ha** median in the densely settled Fergana Valley, reflecting large-scale 1950s–1970s canal irrigation planning.

---

## 🛠️ Technical Workflow (`Python` & `Google Colab T4 GPU`)
* **Satellite Preprocessing (`pystac-client` & `odc-stac`):** Queried cloud-free July 2025 `sentinel-2-l2a` scenes (`B04`, `B03`, `B02`, `B08` at `10 m` UTM resolution), exported an `8-bit` GeoTIFF (`fields.tif`), and computed $\text{NDVI} = \frac{\text{NIR} - \text{Red}}{\text{NIR} + \text{Red}}$.
* **Zero-Shot Foundation Model (`segment-geospatial` / `samgeo2`):** Ran Meta's `sam2-hiera-large` on a free Google Colab NVIDIA **Tesla T4 GPU** in both automatic mask-generation mode (`automatic=True`) and point-prompt mode (`automatic=False`).
* **Raster-to-Vector & Zonal Stats (`rasterio`, `geopandas`, `pandas`):** Polygonized integer mask IDs (`rasterio.features.shapes`), computed hectare areas (`geometry.area / 10000`), and aggregated per-field mean NDVI onto a `RdYlGn` dark-canvas cartographic poster (`ai_fields.png`).

---

## 📂 Folder Directory
* 🖼️ `fields.png`: True-colour Sentinel-2 view of the Fergana Valley overlaid with `434` yellow AI-detected boundaries.
* 🖼️ `ai_fields.png`: Minimalist dark-canvas poster of `359` vectorized fields coloured from bare soil (red) to active crops (green) by NDVI.
* 📓 `day27_ai_draws_the_fields.ipynb`: Complete Jupyter/Colab Notebook with `SAM 2` segmentation, vectorization, NDVI analysis, and Mirzachul comparison.
* 📄 `README.md`: Project documentation and data attribution.

---

## 🙏 Credits & Attribution
* **Satellite Imagery:** Contains modified Copernicus Sentinel-2 Level-2A data (`2025`), European Space Agency, accessed through the **Microsoft Planetary Computer**.
* **Foundation Model:** Ravi, N. et al. (2024). *SAM 2: Segment Anything in Images and Videos*. Meta AI (`https://github.com`, Apache 2.0 license).
* **Geospatial Wrapper:** Wu, Q., Osco, L. (2023). *samgeo: A Python package for segmenting geospatial data with the Segment Anything Model (SAM)*. Journal of Open Source Software, 8(89), 5663.
* **Software:** Python (`segment-geospatial`, `PyTorch`, `rasterio`, `geopandas`, `scikit-image`, `pystac-client`, `odc-stac`, `matplotlib`, `Google Colab`).

*Developed independently as part of the global #30DayMapChallenge.*
