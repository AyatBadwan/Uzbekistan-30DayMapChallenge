# ⬡🏙️ Day 20: Hexagons — 45 Years of Cities in Bestagons (Uzbekistan, 1975–2020)

A multi-temporal urban growth analysis of **Uzbekistan** using **Uber's H3 hierarchical hexagonal grid** and the European Commission's **Global Human Settlement Layer (`GHSL`)** (`1975–2020`)—aggregating millions of satellite built-up surface pixels into **10,405 national hexagons**, building an interactive **3D hexagon tower map** in `pydeck`, and zooming into **Tashkent** at 49× finer hexagonal resolution 🇺🇿🛰️

<p align="center">
  <img src="tashkent_hexagons.png" alt="Tashkent Urban Expansion in H3 Resolution 8 Hexagons (1975 vs 2020)" width="100%">
</p>

---

## 📊 Key Findings & 45-Year Urban Growth (`1975–2020`)

### 1. National Built-Up Area Expanded 2.8× (`1,333` ➔ `3,754 km²`)
* **Countrywide Aggregation (`10,405` H3 Resolution-6 Hexagons, `~40 km²` each):** Total built-up roof and paved surface area across Uzbekistan grew from **~1,333 km²** in 1975 to **~3,754 km²** in 2020—nearly tripling over 45 years.
* **Primary Urban Corridors:** Even without administrative borders drawn, Uzbekistan's settlement geography emerges clearly from hexagonal density alone: **Tashkent** and its satellite towns, the **Ferghana Valley** (`Andijan`, `Namangan`, `Ferghana`, `Kokand`), the **Amu Darya** oases (`Khorezm` and southern `Karakalpakstan`), the **Surkhandarya** valley, and the Silk Road chain (`Samarkand`, `Navoi`, `Bukhara`, `Karshi`).

### 2. Regional Growth Leaders (`1975` vs. `2020`)
* **Fastest-Growing Regions:** **Jizzakh** led the country with **3.8×** built-up growth (`49.3` ➔ `186.6 km²`), closely followed by **Kashkadarya (`3.6×`)** and **Sirdaryo (`3.6×`)**.
* **Suburban Spillover Around Tashkent:** While **Tashkent City** grew **1.6×** (`66.8` ➔ `104.5 km²`) within its compact municipal boundary, surrounding **Tashkent Region** expanded **3.2×** (`125.6` ➔ `401.9 km²`) as new residential neighborhoods absorbed surrounding villages.

### 3. Multi-Resolution H3 Zoom (`Resolution 6` ➔ `Resolution 8`)
* **Tashkent at Resolution 8 (`< 1 km²` per hexagon):** Zooming into Tashkent with `100 m` GHSL rasters shows a dense urban core surrounded by scattered villages in **1975** merging into a continuous metropolitan fabric by **2020**.

---

## 🛠️ Technical Workflow (`Python`)
* **Spatial Indexing (`h3`):** Mapped raster pixel centroids into H3 resolution-6 (`~40 km²`) and resolution-8 (`~0.87 km²`) cells via `h3.latlng_to_cell()`, converting square metres of built-up surface into percentage coverage per hexagon (`m² / cell_area × 100`) for scale-independent comparison.
* **Zonal Spatial Joins (`geopandas`):** Assigned hexagon centroids to Uzbekistan's 14 administrative regions (`gpd.sjoin`) to calculate regional built-up area totals and 45-year growth multipliers.
* **3D Extrusion & Cartography (`pydeck` & `matplotlib`):** Built an interactive 3D `H3HexagonLayer` (`uzbekistan_3d_hexagons.html`) extruding every hexagon by its 2020 built-up percentage (`elevation_scale=2500`) alongside a `PowerNorm(0.6)` side-by-side comparison poster (`tashkent_hexagons.png`).

---

## 📂 Folder Directory
* 🖼️ `tashkent_hexagons.png`: High-resolution side-by-side comparison of Tashkent in H3 resolution-8 hexagons (`1975` vs. `2020`).
* 🌐 `uzbekistan_3d_hexagons.html`: Interactive 3D `pydeck` hexagon tower map of Uzbekistan (`2020` built-up density).
* 📓 `day20_cities_in_hexagons.ipynb`: Complete Python Jupyter Notebook with H3 aggregation, regional statistics, and 3D visualization.
* 📄 `README.md`: Project documentation and spatial findings.

---

## 🙏 Credits & Attribution
* **Built-Up Surface Data:** Pesaresi, M., Politis, P. (2023). *GHS-BUILT-S R2023A: GHS built-up surface grid, derived from Sentinel-2 composite and Landsat, multitemporal (1975–2030)*. European Commission, Joint Research Centre (JRC).
* **Hexagonal Grid System:** Uber **H3** (`h3-py`, open source).
* **3D Basemap & Visualization:** `pydeck` with basemap tiles from CARTO and © OpenStreetMap contributors.
* **Software:** Python (`h3`, `pydeck`, `geopandas`, `rasterio`, `shapely`, `pandas`, `numpy`, `matplotlib`).

*Developed independently as part of the global #30DayMapChallenge.*
