# 🏔️📐 Day 25: Is This a Map? — Chimgan & Zaamin in 3D (Uzbekistan)

An interactive 3D terrain modeling and minimalist cartographic artwork project exploring **Uzbekistan's mountains** (`Big Chimgan`, `Charvak Reservoir`, and the `Turkestan Range above Zaamin`) using **Copernicus DEM (`GLO-30`)**, **Sentinel-2 Level-2A** satellite imagery, **`Plotly`**, and **`Matplotlib`**—stretching the boundaries between realistic 3D geological block diagrams and abstract elevation line art 🇺🇿🛰️

<table align="center">
  <tr>
    <td width="52%">
      <img src="chimgan%203D.png" alt="Chimgan and Charvak 3D Satellite Cake Slice" width="100%">
    </td>
    <td width="48%" rowspan="2">
      <img src="chimgan_lines.png" alt="Chimgan Elevation Ridgeline Poster" width="100%">
    </td>
  </tr>
  <tr>
    <td width="52%">
      <img src="Zaamin%203D.png" alt="Zaamin Turkestan Range 3D Terrain Slice" width="100%">
    </td>
  </tr>
</table>


---

## 📊 Key Terrain Insights & Cartographic Experiments

### 1. Chimgan & Charvak 3D Satellite Cake Slice (`742 m` ➔ `3,266 m`)
* **Terrain Data (`Copernicus DEM GLO-30`):** Loaded a `25 km × 30 km` elevation grid (`255 × 303` pixels at `100 m` resolution) around **Big Chimgan** and **Charvak Reservoir** (`[69.92, 41.43, 70.22, 41.70]`), capturing elevation from the flat reservoir surface (`742 m`) up to the main Chimgan massif (`3,266 m` at `100 m` grid sampling; `3,309 m` official summit).
* **Vertical Exaggeration (`STRETCH = 2`):** Compared true `1:1` proportions (where a `2.4 km` vertical rise looks subtle across a `25 km` box) against `×3` exaggeration, selecting **`2×` vertical exaggeration** with four brown block walls (`make_cake`) to reveal valleys and ridges clearly without distorting peaks into needles.
* **True-Colour Satellite Drape (`Sentinel-2`, `30 August 2025`):** Draped co-registered `100 m` RGB satellite imagery (`B04, B03, B02`) onto a triangular `Mesh3d` surface—revealing Charvak's deep blue water, lakeside settlements, valley roads, and late-summer alpine slopes.

### 2. Zaamin & Turkestan Range 3D Slice (`1,109 m` ➔ `4,219 m`)
* **High-Alpine Relief:** Extracted a second 3D terrain slice over the **Turkestan Range above Zaamin** (`1,109 m` to `4,219 m`), contrasting dramatic high-mountain glaciated ridges against the northern piedmont plains.

### 3. Minimalist Elevation Ridgelines (*"Is This Still a Map?"*)
* **Pure Line Cartography (`chimgan_lines.png`):** Plotted every 4th east–west elevation row from north to south with vertical lift and occlusion—removing all colour, labels, and satellite pixels while preserving real coordinates, real elevation profiles, and the flat horizontal signature of **Charvak Reservoir** near the top.

---

## 🛠️ Technical Workflow (`Python`)
* **STAC Cloud Streaming (`pystac-client` & `odc-stac`):** Streamed `cop-dem-glo-30` and `sentinel-2-l2a` bands directly from the **Microsoft Planetary Computer** reprojected into local UTM (`EPSG:32642`).
* **3D Surface & Triangular Mesh (`plotly.graph_objects`):** Built interactive `go.Surface` block walls (`chimgan_3d.html` & `zaamin_3d_cake.html`) and triangulated `go.Mesh3d` vertex colours from aligned Sentinel-2 pixels.
* **Ridgeline Plot (`matplotlib`):** Rendered occluded elevation profiles (`fill_between` over black background) inspired by classic pulsar ridgeline visualizations.

---

## 📂 Folder Directory
* 🖼️ `chimgan 3D.png`: High-resolution view of the Chimgan & Charvak 3D satellite cake slice (`2×` vertical exaggeration).
* 🖼️ `Zaamin 3D.png`: High-resolution view of the Zaamin / Turkestan Range 3D terrain slice (`1,109–4,219 m`).
* 🖼️ `chimgan_lines.png`: Minimalist black-and-white elevation ridgeline artwork of Chimgan and Charvak.
* 🌐 `chimgan_3d.html`: Interactive standalone 3D web map rotatable in any browser.
* 📓 `day25_chimgan_in_3d.ipynb`: Complete Python Jupyter Notebook with DEM loading, `Mesh3d` draping, and ridgeline plotting.
* 📄 `README.md`: Project documentation and data attribution.

---

## 🙏 Credits & Attribution
* **Elevation Data:** Copernicus DEM `GLO-30`, © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018, provided under COPERNICUS by the European Union and ESA, accessed through the **Microsoft Planetary Computer**.
* **Satellite Imagery:** Contains modified Copernicus Sentinel-2 Level-2A data (`2025`), accessed through the **Microsoft Planetary Computer**.
* **Artistic Inspiration:** Classic ridgeline ("joy plot") visualization style popularized by the 1979 *Unknown Pleasures* pulsar plot.
* **Software:** Python (`plotly`, `pystac-client`, `planetary-computer`, `odc-stac`, `numpy`, `matplotlib`).

*Developed independently as part of the global #30DayMapChallenge.*
