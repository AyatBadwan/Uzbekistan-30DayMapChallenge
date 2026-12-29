# 🟩🏙️ Day 29: Raster — 25 Years of Tashkent, Pixel by Pixel (2000–2025)

A multi-decadal raster time-series and per-pixel change-detection analysis of **central Tashkent, Uzbekistan** (`69.235–69.295°E`, `41.300–41.325°N`) using **25 years of Landsat (`30 m`)** and **Copernicus Sentinel-2 (`10 m`)** imagery via **STAC** and the **Microsoft Planetary Computer**—stacking **156 summer scenes** into a 3D spatiotemporal data cube (`26 summers × 168 × 94 pixels`), applying raster algebra (`NDVI 2025 − NDVI 2000`), pinpointing the exact year each urban pixel transformed, and animating the city's 25-year evolution 🇺🇿🛰️

<p align="center">
  <img src="tashkent_pixel_changes.gif" alt="Animated Cumulative Pixel Changes in Central Tashkent (2003–2022)" width="49%">
</p>

---

## 📊 Key Findings & Urban Change Insights (`2000–2025`)

### 1. Spatiotemporal Landsat Data Cube (`26 Summers`, `168 × 94` Pixels at `30 m`)
* **Cloud-Free Summer Composites (`2000–2025`):** Filtered **156** summer scenes (`June–September`, `< 20%` cloud cover) across **Landsat 5, 7, 8, and 9**, applying `qa_pixel` bitmasking (`(qa_pixel & 0b11111) == 0`) and per-summer median compositing (`groupby("time.year").median()`) to eliminate clouds and Landsat-7 scan-line gaps.
* **Raster Algebra (`NDVI 2025 − NDVI 2000`):** Subtracting 2000 greenness from 2025 greenness across ~16,000 pixels reveals balanced urban turnover: **14%** of central Tashkent's pixels became significantly less green (major construction zones), while **14%** became significantly greener as street canopies and parks matured.

### 2. Two Iconic Tashkent Landmarks Through Time (`100 m` Radius Profiles)
* **Amir Temur Square (`2009` Canopy Renewal):** Tracking pixels within `100 m` of the monument captures the November 2009 removal of the historic plane trees—dropping summer NDVI from **0.49** (`2000–2009`) to **0.41** (`2010`), followed by steady regrowth back toward **0.45** as newly planted trees matured.
* **Tashkent City (`2017–2025` Transformation):** NDVI rose steadily from **0.37** (`2000`) to **0.50** (`2017`) across dense gardens of the old neighborhood, plunged to **0.13** (`2018–2019`) when land was cleared for construction, and rebounded to **~0.40** as **Tashkent City Park** and its central lake were established—confirmed at `9×` sharper detail (`10 m` pixels) using **Sentinel-2** (`2017` vs. `2025`).

### 3. Per-Pixel Year-of-Change Detection (`tashkent_pixel_changes.gif`)
* **Sliding 3-Year Window Analysis:** Comparing the 3-summer mean NDVI before (`t−3 : t`) and after (`t : t+3`) every year highlights the exact timing of major urban shifts (`|ΔNDVI| > 0.15`), lighting up **Amir Temur Square** around `2009–2010` and **Tashkent City** around `2018–2020` over a monochrome 2025 city backdrop.

---

## 🛠️ Technical Workflow (`Python`)
* **STAC Data Cube Construction (`pystac-client` & `odc-stac`):** Loaded Landsat Collection 2 Level-2 (`red`, `green`, `blue`, `nir08`, `qa_pixel`) and Sentinel-2 Level-2A (`B04`, `B03`, `B02` at `10 m`) reprojected into local UTM (`EPSG:32642`).
* **Raster Algebra & Temporal Filtering (`xarray` & `numpy`):** Computed $\text{NDVI} = \frac{\text{NIR} - \text{Red}}{\text{NIR} + \text{Red}}$, extracted single-point `100 m` buffer time series (`Alisher Navoi Opera Theatre`, `Amir Temur Square`, `Tashkent City`), and detected peak multi-year NDVI transitions.
* **Animated & Static Cartography (`matplotlib` & `Pillow`):** Exported both a high-resolution year-of-change poster (`tashkent_pixels.png`) and a progressive 20-frame animated GIF (`tashkent_pixel_changes.gif`).

---

### 3. Per-Pixel Year-of-Change Detection (`tashkent_pixel_changes.gif`, `2003–2022`)
* **Why `2003–2022` from a `2000–2025` Cube?** To verify a true multi-year transformation rather than a single dry summer, each candidate year is tested by comparing the **3-summer mean NDVI before (`t−3 : t`)** against the **3-summer mean NDVI after (`t : t+3`)** (`|ΔNDVI| > 0.15`). Because 3 years of context are required on both sides, the `2000–2025` archive pins down exact change years from **`2003` through `2022`**:
  * 🔵 **Sky Blue & Teal (`2003–2008`):** Early-2000s urban infill and street-tree changes.
  * 🟢 **Mint & Lime Green (`2009–2013`):** Canopy renewal around **Amir Temur Square** (`2009–2010`) and mid-period park shifts.
  * 🟡 **Warm Gold & Orange (`2014–2018`):** Land clearing across the **Tashkent City** development footprint (`2017–2018`).
  * 🔴 **Coral & Magenta (`2019–2022`):** Construction completions and new park landscaping (**Tashkent City Park**).

---

## 📂 Folder Directory
* 🎞️ `tashkent_pixel_changes.gif`: Animated year-by-year progression (`2003–2022`) of major pixel changes across central Tashkent.
* 🖼️ `tashkent_pixels.png`: Static dark-canvas poster colouring every changed pixel by its peak year of transformation.
* 📓 `day29_tashkent_pixel_by_pixel.ipynb`: Complete Jupyter/Colab Notebook with Landsat cube construction, raster subtraction, Sentinel-2 comparison, and GIF generation.
* 📄 `README.md`: Project documentation and data attribution.

---

## 🙏 Credits & Attribution
* **Landsat Imagery:** Landsat Collection 2 Level-2 (`Landsat 5, 7, 8, and 9`), U.S. Geological Survey, accessed through the **Microsoft Planetary Computer**.
* **Sentinel-2 Imagery:** Contains modified Copernicus Sentinel-2 Level-2A data (`2017`, `2025`), European Space Agency, accessed through the **Microsoft Planetary Computer**.
* **Coordinates:** OpenStreetMap contributors.
* **Software:** Python (`pystac-client`, `odc-stac`, `xarray`, `pyproj`, `numpy`, `pandas`, `matplotlib`, `Pillow`).

*Developed independently as part of the global #30DayMapChallenge.*
