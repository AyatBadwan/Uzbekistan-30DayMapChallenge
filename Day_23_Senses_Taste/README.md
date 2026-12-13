# 💧🏔️ Day 23: Senses: Taste — The Water Tashkent Drinks, Seen From Space

A multispectral satellite hydrology and water-quality analysis of **Charvak Reservoir, Uzbekistan** (`70 km` northeast of Tashkent)—using **Copernicus Sentinel-2 Level-2A** imagery via **STAC** and the **Microsoft Planetary Computer** to measure seasonal water surface area (`km²`), track spring snowmelt turbidity ("mud index"), and trace how sediment settles before water enters the **Chirchik River** toward Tashkent 🇺🇿🛰️

<p align="center">
  <img src="charvak_water.png" alt="Charvak Reservoir Water Turbidity: 10 April 2025 vs 30 August 2025" width="100%">
</p>

---

## 📊 Key Findings & Hydrological Insights (`2025`)

### 1. Seasonal Water Area Expansion (`23.1` ➔ `37.0 km²`)
* **Clear-Sky Archive (`40` Clear Days in 2025):** Filtered Sentinel-2 passes covering the entire reservoir bounding box (`[69.94, 41.56, 70.14, 41.73]`) with `< 10%` cloud cover.
* **Spring Drawdown vs. Summer Snowmelt Peak:**
  * **10 April 2025:** **23.1 km²** after winter hydropower and river releases.
  * **June 2025 Peak:** **~37.0 km²** as mountain snowmelt from the **Pskem** and **Chatkal** rivers fills the basin, before gradually receding to **33.6 km²** by **30 August** and **~32.0 km²** in October.

### 2. Turbidity & Natural Settling Tank Dynamics (`Mud Index`)
* **Spring Runoff Surge vs. Summer Clarity:** Median water red reflectance jumped to **8.0%** on **10 April 2025** following spring rains and lower-slope snowmelt over bare soil, before clearing to **< 1%** in June and **3.2%** on **30 August 2025**.
* **Where the Mud Comes From (and Where It Goes):** Sampling `100 m × 100 m` windows on **10 April 2025** reveals how Charvak acts as a natural settling basin:
  * **Chatkal River Arm (Southeast Inflow):** **14.4%** *(highest sediment load)*
  * **Pskem River Arm (Northeast Inflow):** **11.5%**
  * **Near the Charvak Dam (West Outflow):** **3.1%** *(as clear as summer—suspended sediment sinks to the reservoir floor as flow slows down before entering the Chirchik River toward Tashkent)*.

---

## 🛠️ Technical Workflow (`Python`)
* **Cloud-Native STAC Querying (`pystac-client` & `odc-stac`):** Streamed `20 m` (single-date) and `40 m` (32-day seasonal data cube) Sentinel-2 Level-2A bands (`B02`, `B03`, `B04`, `B11`, and `SCL`) projected to local UTM (`EPSG:32642`).
* **Water Detection (`MNDWI` & Scene Classification):** Extracted open water pixels using the Modified Normalized Difference Water Index $\text{MNDWI} = \frac{\text{Green} - \text{SWIR}}{\text{Green} + \text{SWIR}} > 0.1$ combined with brightness filtering (`B03 < 0.25`) to exclude mountain snow and `SCL` cloud/shadow masking.
* **Turbidity Proxy (`Red Reflectance`):** Mapped suspended sediment concentration across water pixels using `B04` surface reflectance (`%`) overlaid on grayscale terrain (`B04`).

---

## 📂 Folder Directory
* 🖼️ `charvak_water.png`: High-resolution side-by-side comparison of Charvak Reservoir turbidity on `10 April 2025` vs. `30 August 2025`.
* 📓 `day23_charvak_water.ipynb`: Complete Python Jupyter Notebook with STAC search, `MNDWI` water masking, 32-day time-series cube, and multi-reservoir comparison.
* 📄 `README.md`: Project documentation and hydrological findings.

---

## 🙏 Credits & Attribution
* **Satellite Data:** Contains modified Copernicus Sentinel-2 Level-2A data (`2025`), accessed through the **Microsoft Planetary Computer** (`sentinel-2-l2a`).
* **Water Index Methodology:** Xu, H. (2006). *Modification of normalised difference water index (NDWI) to enhance open water features in remotely sensed imagery*. International Journal of Remote Sensing, 27(14), 3025–3033.
* **Turbidity Algorithm:** Nechad, B., Ruddick, K. G., & Park, Y. (2010). *Remote Sensing of Environment*, 114(4), 854–866.
* **Software:** Python (`pystac-client`, `planetary-computer`, `odc-stac`, `xarray`, `shapely`, `pyproj`, `pandas`, `numpy`, `matplotlib`).

*Developed independently as part of the global #30DayMapChallenge.*
