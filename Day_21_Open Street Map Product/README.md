# 🏛️🏢 Day 21: OpenStreetMap — Old City, New City (Khiva, Chilanzar & Tashkent City)

A comparative urban morphology analysis of **Uzbekistan** using crowdsourced **OpenStreetMap (`OSM`)** building footprints via **`osmnx`** and **`GeoPandas`**—comparing three distinct eras of architecture at the exact same `1.4 km` circular scale: the ancient walled city of **Khiva**, Soviet modernist housing blocks in **Chilanzar**, and contemporary megastructures in **Tashkent City** 🇺🇿🗺️

<p align="center">
  <img src="old_city_new_city.png" alt="Khiva, Chilanzar, and Tashkent City Building Footprints by Size" width="100%">
</p>

---

## 📊 Key Findings & Three Urban Fingerprints (`1.4 km` Circles)

| Metric | **Khiva** *(Old Walled City)* | **Chilanzar** *(Soviet Era)* | **Tashkent City** *(Modern Core)* |
| :--- | :---: | :---: | :---: |
| **Total Buildings** | `426` | `339` | `205` |
| **Median Footprint** | `223 m²` | `445 m²` | `459 m²` |
| **Largest Building** | `6,924 m²` | `14,909 m²` | `38,735 m²` *(Tashkent City Mall)* |
| **Ground Covered by Roofs** | `15.5%` | `16.1%` | `20.3%` |
| **Untagged (`building=yes`)** | `58%` | `90%` | `68%` |

### 1. Three Eras of Urban Design
* **Khiva (Ichan-Kala):** Highest building count (`426`) with compact courtyard homes (`100–300 m²` peak), organic non-orthogonal lanes, and historic madrasas and caravanserais framed by the rectangular city wall.
* **Chilanzar (Tashkent):** Long, standardized Soviet apartment blocks (`~1,000 m²` peak) arranged in parallel rows with generous green courtyards between buildings.
* **Tashkent City:** Fewest total buildings (`205`), yet highest roof coverage (`20.3%`), dominated by massive commercial footprints like **Tashkent City Mall (`38,735 m²`)** alongside small park pavilions and kiosks.

### 2. Data Completeness & Community Mapping (`building=yes`)
* **Where Volunteers Can Contribute:** While building footprints are well traced across all three neighborhoods, **58%** of buildings in Khiva, **68%** in Tashkent City, and **90%** in Chilanzar carry only the generic `building=yes` tag without specifying occupancy type (`apartments`, `house`, `school`, `commercial`) or `building:levels`—highlighting clear opportunities for local OSM contributions.

---

## 🛠️ Technical Workflow (`Python`)
* **Overpass API Queries (`osmnx`):** Extracted all `building` features within a `700 m` radius (`1.4 km` diameter) of each site using `ox.features_from_point(..., tags={"building": True}, dist=700)`.
* **Metric Reprojection (`geopandas`):** Projected geographic coordinates (`EPSG:4326`) into local UTM zones (`EPSG:32641` for Khiva, `EPSG:32642` for Tashkent) via `.estimate_utm_crs()` so polygon areas compute accurately in square metres (`m²`).
* **Size Classification & Cartography (`pandas` & `matplotlib`):** Binned footprints into five area tiers (`< 100 m²`, `100–300 m²`, `300–1,000 m²`, `1,000–3,000 m²`, and `> 3,000 m²`) clipped to equal `700 m` circles on a dark cartographic canvas.

---

## 📂 Folder Directory
* 🖼️ `old_city_new_city.png`: High-resolution side-by-side comparison of Khiva, Chilanzar, and Tashkent City at identical scale.
* 📓 `day21_old_city_new_city.ipynb`: Complete Python Jupyter Notebook with `osmnx` queries, UTM area analysis, log-scale histograms, and tag completeness checks.
* 📄 `README.md`: Project documentation and urban morphology comparison.

---

## 🙏 Credits & Attribution
* **Map Data:** © **OpenStreetMap contributors**, available under the **Open Database License (ODbL)**, queried via Overpass API.
* **Download Library:** Boeing, G. (2025). *Modeling and Analyzing Urban Networks and Amenities with OSMnx*. Geographical Analysis.
* **Software:** Python (`osmnx`, `geopandas`, `pandas`, `numpy`, `matplotlib`).

*Developed independently as part of the global #30DayMapChallenge.*
