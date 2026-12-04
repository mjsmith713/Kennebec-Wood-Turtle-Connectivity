## Data Acquisition & Engineering Log (Bottlenecks & Resolutions)

During data mining for the **Kennebec Highlands & Belgrade Stream Wood Turtle Connectivity Model**, several real-world spatial data bottlenecks were encountered and resolved prior to geoprocessing in QGIS (`EPSG:26919`):

1. **Administrative Boundary Geometry Mismatch (Maine GeoLibrary)**
   * **Bottleneck:** Initial township download (`Maine_Boundaries_Town_and_Townships_Lines`) contained polyline boundaries without polygon topology or municipal attributes needed for spatial clipping.
   * **Resolution:** Audited attribute schema (`F6`), identified line vs. polygon layer variants, and sourced `Maine_Boundaries_Town_and_Townships_Polygon`. Filtered to our 6 target municipalities (`Readfield`, `Belgrade`, `Mount Vernon`, `Rome`, `Vienna`, `Augusta`) via SQL expression and exported to `study_area_towns.gpkg` (`EPSG:26919`).

2. **Web Viewer Redirects vs. Underlying Feature Services (Maine Stream Habitat Viewer)**
   * **Bottleneck:** Direct search queries led to an interactive ArcGIS web experience (`https://cgis-solutions.com`) lacking bulk export tools, and the ArcGIS Hub endpoint defaulted to Layer 13 (`Heritage Fish Waters`) rather than road-stream crossings.
   * **Resolution:** Inspected the parent ArcGIS REST Feature Service hierarchy, navigated to Layer 0 (`Crossings`), and supplemented ecological barrier data with `MaineDOT_Cross_Culverts` to capture both state-highway engineering infrastructure and wildlife passage ratings.

3. **API Search Timeouts & Format Locks (USGS National Map Downloader)**
   * **Bottleneck:** Interactive `HU-8 Subbasin` queries for NHDPlus High Resolution (`01030003` — Lower Kennebec) returned zero products due to bounding-box/staging index mismatches, and Shapefile/GeoPackage toggles were disabled in the GUI.
   * **Resolution:** Bypassed the web map front end via the **USGS Amazon S3 Staged Products Directory** (`https://amazonaws.com`), directly retrieving `NHD_H_01030003_HU8_GPKG.zip` in native GeoPackage format and verifying watershed coverage against county boundaries.

4. **Tile Seam & Extent Truncation (NOAA Data Access Viewer & MRLC NLCD)**
   * **Bottleneck:** Kennebec County straddles the seam between two NLCD CONUS tiles (`H30V04` and `H31V04`) and two USGS LiDAR DEM collections (`2020 South Coastal` and `2022 South Central`), resulting in partial study-area coverage from initial bounding-box exports.
   * **Resolution:** Sourced the full-coverage `Annual_NLCD_LndCov_2025` tile via **USGS EarthExplorer** (`Nearest Neighbour` resampling to preserve categorical land-cover integers) and acquired a seamless `USGS 3DEP 10m` DEM via the **QGIS OpenTopography DEM Downloader** plugin, eliminating tile-edge artifacts.

5. **Datum Realization & CRS Standardization (`EPSG:6348` vs. `EPSG:26919`)**
   * **Bottleneck:** Raw layers arrived across mixed coordinate systems (`EPSG:4269` geographic degrees, `EPSG:3857` Web Mercator, and `EPSG:6348` `NAD83(2011) / UTM zone 19N`), triggering datum transformation prompts during batch reprojection.
   * **Resolution:** Verified sub-meter equivalence between `NAD83(2011)` (`EPSG:6348`) and `NAD83` (`EPSG:26919`) in central Maine, standardized all vectors (`Reproject Layer`) and rasters (`Warp / Clip Raster by Mask Layer`) to `EPSG:26919` (meters), and enforced relative project paths (`wood_turtle_kennebec.qgz`).
