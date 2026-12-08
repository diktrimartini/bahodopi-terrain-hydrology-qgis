# Bahodopi Terrain & Hydrology Analysisi (QGIS)
This project involves analyzing topographic contours, slope gradients, 3D terrain modeling, and hydrology for the **Bahodopi District, Morowali Regency, Central Sulawesi**, using the mapping software **QGIS**.

## Analysis Results Map
### 1. Contour Map
A depiction of contour lines with 50-meter intervals to illustrate variations in ground elevation, including elevation labels and the density of the lines in the area.
![Contour Map](01_Bahodopi_Contour_Map.jpeg)
### 2. Elevation Map
The classification of regional elevation—ranging from coastal areas to highlands—is represented through the use of different colors. Low-lying and coastal regions are indicated in blue, while higher-altitude areas are shown in shades ranging from orange to brownish.
![Elevatio Map](02_Bahodopi_Elevation_Map.jpeg)
### 3. Permodelan Medan 3D (3D Terran View)
A three-dimensional representation of the morphological conditions of the land surface.
![3D View Map](03_Bahodopi_3D_view_Map.jpeg)
### 4. Slope Map
The analysis of slope steepness is divided into five classifications, which indicate that a large portion of the area has steep slopes. Areas colored green represent gentle slopes, while those in dark orange represent very steep slopes.
![Slope Map](04_Bahodopi_Slope_Map.jpeg)
### 5. River Catchment Map
Delineation of the watershed boundaries, showing the presence of 7 (seven) main river channel networks.
![River Catchment Map](05_Bahodopi_River_Catchment_Map.jpeg)

## Technical Summary
* **Study Location:** Bahodopi District, Morowali Regency, Central Sulawesi, Indonesia
* **Software:** QGIS
* **Scope of Analysis:**
  * Initial data acquisition via download from DEMNAS (https://tanahair.indonesia.go.id/).
  * Generation of contour lines and elevation data using the *Raster > Extraction > Contour* function.
  * Slope analysis using the *Raster > Analysis > Slope* feature.
  * 3D visual modeling using the *View > New 3D Map View* feature (terrain based on a DEM layer).
  * Hydrological analysis and watershed delineation, including *Fill Sink* correction, determination of stream orders (Strahler Stream Order) of level 3 and above, identification of outlet points (3 discharging into the coast to the northeast, 1 to the southeast and 3 to the southwest), and delineation of catchment areas (upslope areas) using the SAGA toolbox.
 
 ---
 > [!NOTE]
 > This project was created as a practice exercise and as a learning portfolio for spatial analysis using QGIS.
