# 🌊🧂 Day 26: Water — The Dead Sea, Palestine (Salinity, Salt Basins & Shoreline Retreat, 2018–2025)

A multispectral satellite hydrology and evaporite-basin analysis of **The Dead Sea, Palestine** (`30.95–31.82°N`, `35.33–35.62°E`) using **Copernicus Sentinel-2 Level-2A** imagery via **STAC** and the **Microsoft Planetary Computer**—mapping the contrast between the deep hypersaline northern basin and southern mineral evaporation pans, measuring relative salt-crust reflectance, and quantifying **54.4 km²** of shoreline retreat between **2018 and 2025** 🇵🇸🛰️

<p align="center">
  <img src="dead_sea_palestine_2018_2025.png" alt="The Dead Sea, Palestine — Salinity, Salt Basins & Water Retreat (2018–2025)" width="100%">
</p>

---

## 📊 Key Findings & Hydrological Insights (`2018–2025`)

### 1. Hypersaline Basin Structure (`799.5 km²` Total Surface Area in `2025`)
* **Northern Deep Basin vs. Southern Evaporation Ponds:** Using `MNDWI > 0.05` across cloud-free August 2025 Sentinel-2 scenes (`EPSG:32636`), total open water and brine surface area measured **799.5 km²**—divided between the natural deep northern basin (~300 m deep, ~34% salinity) and the shallow, geometrically diked evaporation basins south of the **Lisan Peninsula**.
* **Salinity & Salt-Crust Reflectance Index ($\sqrt{\text{Blue} \times \text{Red}}$):** While optical satellites cannot directly measure dissolved grams per litre without in-situ sampling, spectral reflectance captures mineral saturation and crystallized halite (`NaCl`) crusts—showing moderate reflectance across the deep northern water (`10–13`) and intense bright yellow-cream signatures (`16–18+`) across shallow, salt-saturated southern evaporation pans and encrusted shorelines.

### 2. Seven-Year Shoreline Retreat (`-54.4 km²` Lost Since `2018`)
* **Pixel-Level Change Detection (`August 2018` vs. `August 2025`):** Comparing aligned summer composites on identical UTM grids reveals a net loss of **54.4 km²** of water surface in just seven years—most visibly along the shrinking **Lisan Peninsula** strait, the southeastern shoreline, and receding shallow margins that have dried into bright white salt flats.

---

## 🛠️ Technical Workflow (`Python`)
* **Cloud-Native STAC Streaming (`pystac-client` & `odc-stac`):** Queried summer `sentinel-2-l2a` scenes (`< 5%` cloud cover in August 2025 and `< 10%` in August 2018) projected into local UTM (`EPSG:32636`) with exact pixel alignment (`like=ds`).
* **Water & Brine Masking (`MNDWI`):** Isolated open water and hypersaline evaporation ponds via $\text{MNDWI} = \frac{\text{Green} - \text{SWIR}}{\text{Green} + \text{SWIR}} > 0.05$ (`B03`, `B11`) with a brightness filter (`B03 < 0.35`) to mask arid surrounding cliffs.
* **Three-Panel Cartography (`matplotlib`):** Combined stretched RGB true colour, masked spectral salinity index (`YlGnBu_r`), and binary shoreline change (`2025` remaining water in blue vs. `2018–2025` exposed salt flats in red) onto a dark `300 DPI` poster.

---

## 📂 Folder Directory
* 🖼️ `dead_sea_palestine_2018_2025.png`: High-resolution (`300 DPI`) 3-panel poster showing True Colour, Salinity/Salt-Crust Index, and 2018–2025 Shoreline Retreat.
* 📓 `day26_dead_sea_salinity.ipynb`: Complete Python Jupyter Notebook with STAC search, `MNDWI` area calculation, regional North/South split, and change detection.
* 📄 `README.md`: Project documentation and hydrological findings.

---

## 🙏 Credits & Attribution
* **Satellite Data:** Contains modified Copernicus Sentinel-2 Level-2A data (`2018` & `2025`), accessed through the **Microsoft Planetary Computer** (`sentinel-2-l2a`).
* **Water & Salinity Indices:** Xu, H. (2006) *MNDWI* (`International Journal of Remote Sensing`) and spectral evaporite/salinity reflectance modeling (`B02`, `B04`).
* **Software:** Python (`pystac-client`, `planetary-computer`, `odc-stac`, `xarray`, `numpy`, `matplotlib`).

*Developed independently as part of the global #30DayMapChallenge.*
