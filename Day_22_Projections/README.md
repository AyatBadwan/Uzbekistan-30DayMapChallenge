# 🌍📐 Day 22: Projections — How Big Is Uzbekistan, Really?

A cartographic projection and coordinate reference system (`CRS`) study of **Uzbekistan** using **`GeoPandas`**, **`pyproj`**, and **`Shapely`**—demonstrating why standard web maps (**Web Mercator, `EPSG:3857`**) inflate Uzbekistan to **1.8× its true area**, moving true-size copies of the country across latitudes from the **Equator** to **Greenland**, and measuring how Mercator stretches Uzbekistan's own 14 regions unevenly from south to north 🇺🇿🗺️

<p align="center">
  <img src="how_big_is_uzbekistan.png" alt="True Size of Uzbekistan Across Latitudes on Web Mercator" width="100%">
</p>

---

## 📊 Key Findings & Projection Distortion Insights

### 1. Web Mercator (`EPSG:3857`) vs. Equal-Area (`EPSG:6933` & `EPSG:8857`)
* **1.8× Area Inflation at Home (`~41°N`):** Because Web Mercator stretches areas proportional to $1 / \cos^2(\varphi)$, Uzbekistan (`~449,000 km²` official area) appears roughly **1.8× larger** on everyday web maps than on an equal-area projection.
* **Global Comparison (`The True Size` Experiment):** Using custom local **Lambert Azimuthal Equal-Area (`LAEA`)** projections (`+proj=laea`) to preserve true ground area (`~441,000 km²` in Natural Earth) while relocating Uzbekistan across latitudes:
  * **Equator / Congo (`0°N`):** **1.0×** apparent size — fits comfortably inside the Democratic Republic of the Congo.
  * **Home (`41.7°N`):** **1.8×** apparent size.
  * **Scandinavia (`62°N`):** **4.5×** apparent size — appears to span across Sweden and Norway.
  * **Greenland (`72°N`):** **10.4×** apparent size — visually balloons into a giant landmass, whereas on the **Equal Earth (`EPSG:8857`)** projection all four copies appear identical in area.

### 2. Uneven Stretching Inside Uzbekistan (`37°N` to `45.6°N`)
* **18% Internal Distortion:** Because Uzbekistan spans more than 8.5 degrees of latitude from **Termez (`37°N`)** to northern **Karakalpakstan (`45.6°N`)**, Web Mercator stretches northern regions noticeably more than southern ones:
  * **Surkhandarya (South):** Appears **1.61×** larger than its true equal-area size.
  * **Karakalpakstan (North):** Appears **1.90×** larger than its true equal-area size — making Karakalpakstan look **~18% too big** relative to Surkhandarya when viewed side-by-side on a web map.
* **Best Practice for Spatial Measurement:** Area calculations (such as building footprints or land cover) must always be performed in an equal-area or local UTM projection rather than `EPSG:4326` (degrees) or `EPSG:3857` (Web Mercator).

---

## 🛠️ Technical Workflow (`Python`)
* **CRS Transformations (`geopandas.to_crs`):** Contrasted geographic coordinates (`EPSG:4326`), Web Mercator (`EPSG:3857`), Cylindrical Equal-Area (`EPSG:6933`), and Equal Earth (`EPSG:8857`).
* **True-Size Relocation (`pyproj` LAEA):** Projected Uzbekistan onto a local azimuthal equal-area plane centred on its centroid (`+proj=laea +lat_0=... +lon_0=...`), reassigned target coordinates (`set_crs(..., allow_override=True)`), and reprojected back to `EPSG:4326`.
* **Tissot's Indicatrix:** Generated `400 km` radius geodesic circles every `15°` latitude and `30°` longitude to visualize conformal shape preservation vs. area distortion across Mercator and Equal Earth.

---

## 📂 Folder Directory
* 🖼️ `how_big_is_uzbekistan.png`: High-resolution Web Mercator poster comparing Uzbekistan's true size at `0°`, `42°`, `62°`, and `72°` latitude.
* 📓 `day22_how_big_is_uzbekistan.ipynb`: Complete Python Jupyter Notebook with projection math, Tissot circles, regional distortion tables, and custom country relocation.
* 📄 `README.md`: Project documentation and cartographic findings.

---

## 🙏 Credits & Attribution
* **Country Borders:** Natural Earth (`1:110m Admin 0 Countries`, public domain) and Uzbekistan regional boundaries (`uzbekistan_regions.geojson`).
* **Equal Earth Projection:** Šavrič, B., Patterson, T., Jenny, B. (2019). *The Equal Earth map projection*. International Journal of Geographical Information Science, 33(3), 454–465.
* **Conceptual Inspiration:** *The True Size Of…* (`thetruesize.com`) by James Talmage and Damon Maneice.
* **Software:** Python (`geopandas`, `pyproj`, `shapely`, `pandas`, `numpy`, `matplotlib`).

*Developed independently as part of the global #30DayMapChallenge.*
