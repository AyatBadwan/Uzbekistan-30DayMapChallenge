# 🌊🕸️ Day 24: Network — Where Does a Raindrop Go? (Central Asia River Graph)

A hydrological network and graph-theory analysis of **Central Asia** built in **Python** using **`NetworkX`**, **`GeoPandas`**, and **HydroSHEDS `HydroRIVERS`**—turning **39,551 river segments** into a directed graph (`nx.DiGraph`), tracing downstream raindrop journeys across **Uzbekistan**, delineating the upstream catchment of the **Chirchik River**, and quantifying the transboundary water origins of the **Amu Darya** and **Syr Darya** 🇺🇿💧

<p align="center">
  <img src="where%20does%20a%20raindrop%20go.png"" alt="Where Does a Raindrop Go - Central Asia HydroRIVERS Network Map" width="100%">
</p>

---

## 📊 Key Findings & Hydrological Network Insights

### 1. Central Asia River Graph (`39,551` Nodes, `39,078` Directed Edges)
* **Directed Tree Topology (`nx.DiGraph`):** Filtered `HydroRIVERS v10` (`UPLAND_SKM >= 100 km²`) across Central Asia (`55–80°E`, `34–47°N`), connecting every river reach to its downstream segment via `NEXT_DOWN` (`473` terminal sinks in endorheic lakes, deserts, or bounding-box edges).

### 2. The Six-Raindrop Downstream Race (`nx.dfs_preorder_nodes`)
Tracing downhill flow paths from six starting points reveals dramatic differences in distance and destination:
* **Andijan (`2,123 km` ➔ Syr Darya):** Longest journey, travelling across the entire Ferghana Valley and north through Kazakhstan.
* **Zarafshan Glacier (`1,811 km` ➔ Amu Darya):** Flows past Samarkand and Bukhara toward the Amu Darya in the natural elevation network *(in reality, human irrigation canals divert almost all water before it reaches the Amu Darya)*.
* **Chimgan Mountains (`1,773 km` ➔ Syr Darya):** Flows through **394** river segments via the Chirchik River past Tashkent (`~21 days` at `1 m/s`).
* **Baysun Mountains (`1,663 km` ➔ Amu Darya)** & **Shahrisabz (`1,437 km` ➔ Amu Darya)**.
* **Nurata Mountains (`170 km` ➔ Desert):** Terminates in an endorheic desert sink without ever reaching a major river.

### 3. Upstream Catchment & Transboundary Water Origins (`nx.ancestors`)
* **Chirchik Basin at Tashkent:** Walking upstream (`nx.ancestors`) identifies **293** tributary segments draining **`12,468 km²`** across the **Pskem**, **Ugam**, and **Chatkal** mountains (converging at Charvak Reservoir).
* **Where Uzbekistan's Major Rivers Are Born:** Subtracting upstream inflow from local reach discharge (`DIS_AV_CMS`) and joining segment midpoints to national borders reveals:
  * **Amu Darya at Termez:** **65.4%** originates in **Tajikistan**, **28.4%** in **Afghanistan**, **4.2%** in **Kyrgyzstan**, and **2.0%** in **Uzbekistan**.
  * **Syr Darya at Bekabad:** **90.9%** originates in **Kyrgyzstan**, **4.5%** in **Tajikistan**, and **4.5%** in **Uzbekistan**.

---

## 🛠️ Technical Workflow (`Python`)
* **Graph Construction (`networkx`):** Built a directed graph (`nx.DiGraph`) from `HYRIV_ID` nodes and `NEXT_DOWN` edges, using depth-first traversal (`nx.dfs_preorder_nodes`) for downstream routing and `nx.ancestors` for upstream watershed delineation.
* **Spatial Joins & Local Discharge Accounting (`geopandas` & `pandas`):** Projected river reaches to local UTM (`EPSG:32642`) for nearest-segment snapping (`sjoin_nearest`), computed per-reach local runoff (`flow - from_upstream`), and aggregated transboundary percentages by country.
* **Cartography (`matplotlib`):** Styled river line widths proportionally to log-scaled discharge (`np.log10(DIS_AV_CMS + 1)`) over a dark bathymetric-inspired palette (`#0e1a24`) with a custom bottom-left path legend.

---

## 📂 Folder Directory
* 🖼️ `where_does_a_raindrop_go.png`: High-resolution (`300 DPI`) map of Central Asia's river network and six traced raindrop trajectories.
* 📓 `day24_where_does_a_raindrop_go.ipynb`: Complete Python Jupyter Notebook with `NetworkX` graph routing, upstream catchment mapping, and transboundary water tables.
* 📄 `README.md`: Project documentation and hydrological findings.

---

## 🙏 Credits & Attribution
* **River Network Data:** Lehner, B., Grill, G. (2013). *Global river hydrography and network routing: baseline data and new approaches to study the world's large river systems*. Hydrological Processes, 27(15), 2171–2186. Data available at [www.hydrosheds.org](https://hydrosheds.org).
* **Country Borders:** Natural Earth (`1:50m Admin 0 Countries`, public domain).
* **Software:** Python (`networkx`, `geopandas`, `shapely`, `pandas`, `numpy`, `matplotlib`).

*Developed independently as part of the global #30DayMapChallenge.*
