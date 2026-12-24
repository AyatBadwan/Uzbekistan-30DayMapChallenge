# 🌍📳 Day 28: Senses: Feeling — Earthquakes You Can Feel (Central Asia & Uzbekistan)

A seismological and spatial-intensity analysis of **Central Asia and Uzbekistan** using the **U.S. Geological Survey (`USGS`) Earthquake API**, **`GeoPandas`**, and **`Matplotlib`**—mapping **14,474+ earthquakes** (`M4.0+` since `1900`), slicing vertically into the Earth beneath the **Hindu Kush**, ranking shaking frequency around Uzbekistan's 14 regional centres, and mapping crowd-sourced **"Did You Feel It?"** shaking reports from the **21 March 2023 M6.5 Afghanistan earthquake** felt in Tashkent 580 km away 🇺🇿🗺️

<p align="center">
  <img src="earthquakes.png" alt="Central Asia Earthquakes by Magnitude and Depth (1900–2026)" width="100%">
</p>

---

## 📊 Key Findings & Seismological Insights (`1900–2026`)

### 1. Tectonic Belts & Subsurface Cross-Section (`69°–73°E`)
* **Mountains Drawn by Seismicity:** Plotting `14,474+` earthquakes (`M4.0+`) across Central Asia (`55–80°E`, `34–47°N`) traces the collision of the Indian and Eurasian tectonic plates along the **Tian Shan** (north), **Pamir** (centre), and **Hindu Kush** (south), plus the shallow **Gazli** seismic cluster in Bukhara.
* **Deep Subduction Under the Hindu Kush (`> 200 km`):** A north–south depth slice between `69°E` and `73°E` reveals a plunging slab of lithosphere sinking more than `200 km` deep beneath northeastern Afghanistan (`~36.5°N`), with **22%** of all recorded earthquakes occurring deeper than `150 km`—allowing seismic waves to travel across vast distances with minimal attenuation.

### 2. Uzbekistan's Strongest & Most Frequent Earthquakes
* **453 Earthquakes (`M4.0+`) Inside Uzbekistan:**
  * **Gazli Triple Sequence (`M7.0` in `1976` & `1984`):** Uzbekistan's three largest instrumentally recorded earthquakes (`M7.0` on 8 April 1976, 17 May 1976, and 19 March 1984) struck near Gazli in the Bukhara desert.
  * **1966 Tashkent Earthquake (`M5.3`, `10 km` deep):** Though moderate in magnitude, its shallow hypocenter directly beneath Tashkent (`26 April 1966`) caused severe local intensity and widespread damage to the old city.
* **Shaking Frequency Within `100 km` of Regional Centres (`1970–Present`):**
  * **Fergana Valley Leads:** Surrounded by active mountain fronts on three sides, **Andijan (`224`)**, **Fergana (`199`)**, and **Namangan (`179`)** experience the highest frequency of nearby earthquakes, compared to **Nukus (`0`)** and **Urgench (`1`)** on the stable western platform.

### 3. Magnitude vs. Felt Intensity (`21 March 2023` Hindu Kush `M6.5`)
* **1,033 Crowd-Sourced Reports Across `384` Grid Squares (`10 × 10 km`):** Using USGS **"Did You Feel It?" (`DYFI`)** macroseismic data (`eventid=us7000jln7`, `192 km` deep), **53** reports came from across Uzbekistan—including **Tashkent** (`~580 km` away, intensity `~4`), **Samarkand**, **Fergana**, **Bukhara**, and even **Nukus** (`> 1,000 km` away).

---

## 🛠️ Technical Workflow (`Python`)
* **Live REST API Queries (`requests` & `pandas`):** Queried the USGS FDSN Event Web Service (`format=csv`) for historical `M4.0+` seismicity and fetched `GeoJSON` macroseismic `DYFI` tables (`cdi_geo.txt`) for the March 2023 event.
* **Metric Spatial Joins & Proximity Counts (`geopandas`):** Clipped epicenters to Uzbekistan (`gpd.sjoin(..., predicate="within")`) and projected to local UTM (`EPSG:32642`) to count earthquakes within `100 km` and `150 km` buffers around each city.
* **Multi-Layer Glow Cartography (`matplotlib`):** Layered three concentric scatter passes (`alpha=0.05`, `0.15`, `0.85`) with exponential magnitude scaling (`2 ** (mag - 3.5)`) and depth colour encoding (`#ff4d3d` shallow `< 70 km`, `#ff9f40` intermediate `70–150 km`, `#ffe066` deep `> 150 km`) onto a `#0f1115` dark canvas (`300 DPI`).

---

## 📂 Folder Directory
* 🖼️ `earthquakes.png`: High-resolution (`300 DPI`) glowing map of Central Asia's seismicity by depth and magnitude (`1900–2026`).
* 📓 `day28_earthquakes_you_can_feel.ipynb`: Complete Jupyter/Colab Notebook with USGS API queries, Hindu Kush depth cross-section, city frequency charts, and 2023 felt-intensity mapping.
* 📄 `README.md`: Project documentation and seismological findings.

---

## 🙏 Credits & Attribution
* **Earthquake Catalogue:** U.S. Geological Survey (`USGS`), ANSS Comprehensive Earthquake Catalog (`ComCat`), public domain (incorporating the `ISC-GEM` historical catalogue).
* **Macroseismic Intensity Data:** Wald, D. J., Quitoriano, V., Worden, C. B., Hopper, M., Dewey, J. W. (2011). *USGS "Did You Feel It?" internet-based macroseismic intensity maps*. Annals of Geophysics, 54(6) ([earthquake.usgs.gov/data/dyfi](https://usgs.gov)).
* **Country Borders:** Natural Earth (`1:50m Admin 0 Countries`, public domain).
* **Software:** Python (`pandas`, `geopandas`, `requests`, `numpy`, `matplotlib`).

*Developed independently as part of the global #30DayMapChallenge.*
