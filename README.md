# Wood Turtle (*Glyptemys insculpta*) Riparian Habitat Connectivity & Road-Crossing Risk (1985–2025)
**Study Area:** Belgrade Stream & Kennebec Highlands Watershed (`Readfield`, `Belgrade`, `Mount Vernon`, `Rome`, `Vienna`, and `Augusta`, Kennebec County, Maine)  
**Coordinate Reference System:** `NAD83 / UTM Zone 19N (EPSG:26919)`  
**Author:** Micah Josche (2026)

![Wood Turtle Connectivity & Road-Crossing Risk Map](04_final_layouts/wood_turtle_connectivity_kennebec_2025.png)

---

## 1. Project Overview & Ecological Premise
The Wood Turtle (*Glyptemys insculpta*) is a Maine Species of Special Concern experiencing population declines driven by riparian habitat fragmentation and adult female road mortality during summer nesting migrations. Unlike strictly aquatic turtles, Wood Turtles spend May through September foraging terrestrially within **300 meters** of low-gradient perennial streams and rely on warm, unshaded **south- to southwest-facing banks (`135°–225°` aspect)** within **100 meters** of water for successful egg incubation in Maine's northern climate.

This GIS project integrates hydrography, terrain modeling, 40-year multi-temporal land cover (`1985–2025`), transportation infrastructure, and conservation easements to:
1. Map **2025 terrestrial habitat suitability** across the 300-meter riparian foraging envelope.
2. Pinpoint **candidate south-facing nesting banks** within 100 meters of perennial streams.
3. Quantify **road-crossing mortality hotspots** and audit state/municipal stream culverts.
4. Measure the **riparian conservation gap** between permanently protected lands and unprotected private parcels.
5. Evaluate **40-year habitat trajectory and corridor fragmentation (`1985 -> 2005 -> 2025`)**.

---

## 2. Key Conservation & Barrier Findings

### A. 2025 Riparian Corridor & Infrastructure Audit (`300m` Buffer)

| Metric | Result | Conservation Significance |
| :--- | :---: | :--- |
| **Total 300m Terrestrial Riparian Corridor** | **42,249.2 acres** | Core active summer foraging envelope (open lakes/ponds erased) |
| **Protected Riparian Corridor (`121` parcels)** | **6,990.7 acres (16.55%)** | Anchored by Kennebec Highlands & Kennebec Land Trust (KLT) preserves |
| **Unprotected Conservation Gap** | **35,258.5 acres (83.45%)** | Majority of core Wood Turtle riparian habitat remains on private land |
| **High-Risk Riparian Road Network** | **108.25 miles** (`708` segments) | Paved public roads bisecting or paralleling the 300m stream buffer |
| **Road-Stream Crossing Hotspots** | **141 intersections** | Exact road-stream crossings representing peak vehicle mortality risk |
| **Corridor Culverts & Crossings** | **130** ecological \| **140** MaineDOT | Cross-validated across MDIFW Stream Habitat Viewer & MaineDOT culverts |

### B. 40-Year Riparian Habitat Trajectory (`1985 -> 2005 -> 2025`)
*(Evaluated across `39,863.1` 30m NLCD raster cell-center acres within the 300m terrestrial riparian mask)*

| Suitability Tier | NLCD Classes Included | 1985 Acres | 2005 Acres | 2025 Acres | Net 40-Yr Shift |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **3 — Optimal Foraging** | Deciduous/Mixed Forest (`41, 43`), Shrub (`52`), Wetlands (`90, 95`) | 28,995.3 | 29,713.9 | 29,575.5 | **+580.2 ac (+2.0%)** |
| **2 — Moderate Foraging** | Evergreen Forest (`42`), Grassland (`71`), Pasture/Hay (`81`) | 7,190.0 | 5,959.9 | 5,629.6 | **-1,560.4 ac (-21.7%)** |
| **1 — Marginal / Edge** | Developed Open Space (`21`), Crops (`82`), Barren (`31`) | 1,917.3 | 2,127.5 | 2,359.0 | **+441.7 ac (+23.0%)** |
| **0 — Barrier / Trap** | Developed Low/Med/High Intensity (`22, 23, 24`), Water (`11`) | 1,760.6 | 2,062.4 | 2,299.1 | **+538.5 ac (+30.6%)** |

* **Pixel-by-Pixel Corridor Change (`1985–2025`):**
  * **Degraded / Fragmented Corridor (`-3` to `-1`):** **`1,808.4 acres` (`4.54%`)**, including **`142.1 acres`** converted directly from Optimal Forest (`3`) to High-Intensity Impervious Barrier (`0`), concentrated around **Augusta** and the **Route 27 / Belgrade Lakes** corridor.
  * **Stable Corridor (`0`):** **`36,376.1 acres` (`91.25%`)**.
  * **Regenerating Habitat (`+1` to `+3`):** **`1,678.6 acres` (`4.21%`)**, driven by mid-20th-century hayfields and pastures reverting to deciduous forest and alder shrub in **Vienna, Rome, and Mount Vernon**.

![40-Year Riparian Habitat Trajectory Chart](04_final_layouts/Chart%20Habitat%20Trajectory.png)

---

## 3. Geoprocessing Methodology

1. **Study Area & CRS Standardization (`EPSG:26919`):**
   * Filtered `Maine_Boundaries_Town_and_Townships_Polygon` to 6 municipalities (`Readfield`, `Belgrade`, `Mount Vernon`, `Rome`, `Vienna`, `Augusta`) and batch-reprojected all vector and raster inputs to **`NAD83 / UTM Zone 19N (EPSG:26919)`** (meters).
2. **Hydrography & Riparian Envelope (`300m` & `100m` Buffers):**
   * Filtered `NHDPlus High Resolution (01030003)` flowlines to perennial streams and rivers (`FType = 460`, `FCode = 46006`), buffered by **`300 meters`** (dissolved), and erased deep lakes/ponds (`NHDWaterbody`) via `Difference` to isolate terrestrial riparian habitat (`riparian_300m_land.gpkg`).
3. **Terrain & Nesting Bank Modeling (`USGS 3DEP 10m DEM`):**
   * Computed **percent slope** (`slope_pct_utm19n.tif`) and **compass aspect** (`aspect_deg_utm19n.tif`).
   * Isolated candidate nesting banks within **`100 meters`** of perennial streams where aspect faces **SE–SW (`135°–225°`)**, bank slope is **`2%–25%`**, and canopy is open (`NLCD` classes `21`, `31`, `52`, `71`, `81`).
4. **Multi-Temporal Habitat Scoring (`Annual NLCD 1985, 2005, 2025`):**
   * Reclassified 30m categorical land cover (`Nearest Neighbour` resampling) into a `0–3` ecological suitability index via `Raster Calculator` and computed `Suitability_2025 - Suitability_1985` to map spatial fragmentation hotspots.
5. **Infrastructure & Protection Overlays:**
   * Extracted road-stream intersections (`Line Intersections`), clipped public roads to the 300m riparian buffer, extracted corridor culverts (`Extract by Location`), and intersected `Maine Conserved Lands` with `riparian_300m_land`.

---

## 4. Data Engineering & Troubleshooting Log
* **Administrative Geometry Audit:** Replaced initial polyline township boundary download (`Maine_Boundaries_Town_and_Townships_Lines`) with the polygon feature class to enable topological clipping and acreage calculations.
* **REST Service & S3 Staging Pivots:** Bypassed front-end web viewer export limitations by querying Layer `0` (`Crossings`) of the Maine Stream Habitat Viewer REST service, supplementing with `MaineDOT_Cross_Culverts`, and pulling `NHD_H_01030003_HU8_GPKG.zip` directly from the USGS Amazon S3 staged directory.
* **Tile Seam Elimination:** Resolved multi-tile boundary splits across Kennebec County (`H30V04`/`H31V04`) by sourcing full-coverage `Annual NLCD` tiles (`1985`, `2005`, `2025`) via USGS EarthExplorer and a seamless `USGS 3DEP 10m` DEM via the QGIS OpenTopography plugin.
* **Datum Equivalence Verification:** Verified sub-meter alignment between `NAD83(2011) / UTM 19N` (`EPSG:6348`) and `NAD83 / UTM 19N` (`EPSG:26919`) during batch vector reprojection.

---

## 5. Data Sources & Repository Structure
* **Hydrography & Elevation:** USGS NHDPlus High Resolution (`01030003` Lower Kennebec) & USGS 3DEP 10m DEM
* **Land Cover:** USGS Annual NLCD Collection 1 (`1985`, `2005`, `2025`)
* **Infrastructure & Conservation:** Maine GeoLibrary (`Maine Conserved Lands`, `Townships Polygon`), MaineDOT (`Public Roads`, `Cross Culverts`), Maine DIFW (`Stream Habitat Viewer Crossings`)

```text
wood_turtle_kennebec_connectivity/
├── 01_raw_downloads/          # Original state & federal source archives (gitignored)
├── 02_processed_utm19n/       # Clipped & standardized EPSG:26919 GeoPackages + trajectory CSV
├── 03_raster_analysis/        # DEM, Slope %, Aspect °, NLCD 1985/2005/2025, Suitability & Change GeoTIFFs
├── 04_final_layouts/          # 300 DPI Print Layout PNG/PDF & DataPlotly trajectory chart
├── wood_turtle_kennebec.qgz   # Master QGIS project file (relative paths)
└── README.md                  # Project documentation, methodology & findings
```

