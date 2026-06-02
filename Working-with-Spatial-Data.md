# Working with Geospatial Data

Spatial analysis allows researchers to turn geographic data into meaningful variables for empirical research. Many economic outcomes are fundamentally tied to **location** — distance influences trade, migration, and information flows; externalities like pollution, congestion, and crime spread across space; and policies such as zoning or environmental regulation shape where economic activity occurs.

## 1. Setting Up Spatial Tools in R
### Installation

Install the core spatial packages directly from CRAN:

```{r}
install.packages(c("sf", "terra", "tmap", "ggplot2"))
```

**Key packages:**

* **sf** – simple features for vector data (points, lines, polygons).

* **terra** – raster data handling (gridded surfaces, satellite imagery).

* **tmap** – cartographic map making.

* **ggplot2** – general-purpose data visualization with support for spatial layers.

**Key functions:**

* **sf::sf_use_s2(FALSE)** - unless you are conducting large scale global analysis, turn off spherical geometry at the beginning of the script to speed up processing. Spherical geometry treats coordinates as points on a sphere (rather than a flat plane) for accurate area and distance calculations on the global scale. For local and regional analysis, spherical geometry is unnecessary and slows down spatial operations.

## 2. Basics

### Spatial Data Types

* **Vector data:** discrete features (points, lines, polygons).
     * Examples: City locations, roads, administrative boundaries

* **Raster data:** continuous surfaces stored as pixel grids.
     * Example: Satellite imagery of temperature or air pollution

### Common Spatial Data Formats

* **Vector** 

  * Shapefile (.shp + .dbf + .shx)

  * GeoJSON (.geojson)

  * GeoPackage (.gpkg)

* **Raster**
  * TIFF (.tif)
  * netcdf (.nc)
  * HDF (.hdf)
  * GRIB (.grib/.grb)

### Importing Spatial Data

* **Vector:**
  * st_read("file.shp") (sf)

* **Raster:**
  * rast("file.tif") (terra)


### Coordinate Reference Systems (CRS)  

A CRS defines how the two-dimensional coordinates in your dataset (latitude/longitude or projected x/y) relate to actual locations on the earth’s curved surface. Choosing the right CRS is critical — mismatches can produce wrong distances, areas, or spatial joins.

**Key types and when to use them:**

- **UTM Zone or local projected CRS**  
  - Best for: mapping locally (smaller regions), calculating very small distances (< 10 km)

- **Equal-Area Projections (e.g., Albers Equal Area, EPSG:5070)**  
  - Best for: area calculations (e.g., % cropland, land cover, deforestation).  

- **Equidistant Conic / Local Projections**  
  - Best for: accurate distances across large areas (states, countries).  

***You might choose to use a different CRS for calculations versus for plotting, but always ensure that your layers are in the same CRS and always report the CRS and projection that you have used.***



**Relevant operations:**

* Use st_crs() (sf) or crs() (terra) to check the CRS of your data.

* Use st_transform() or project() to convert between CRS.

---

## 3. Core Vector Operations (sf)

Vector operations manipulate and describe features like points, lines, and polygons.

### Single Feature Operations

* **Area:**
  * Surface area of polygons (e.g., counties, parks)
  * Use: st_area()

* **Length:**
  * Total length of lines (e.g., roads, rivers)
  * Use: st_length()

* **Centroid:**
   * Center point of a polygon (important for calculating distance!)
   * Use: st_centroid()

* **Buffers:**
Create zones around features, e.g.:

```{r}
st_buffer(power_plants, dist = 10000)  # 10 km buffer
```

### Within-Layer Operations

* **Contiguity / Adjacency:** Define neighboring features.

* **Dissolve / Aggregate:** Merge features by attribute (e.g., counties into regions).

### Across-Layer Operations

* **Containment:** Check if one feature lies within another.

* **Overlap / Intersect:** Find shared areas between layers.

* **Distance / Nearest Feature:** Compute distances between features.  
  - **Geodesic (great-circle) distance:**  
    * Most rigorous for global and cross-country analysis; accounts for the earth’s curvature.  
    * Example: calculating shipping routes across the Atlantic.
  - **Planar Euclidean distance (projected CRS):**  
    * Appropriate for local and regional studies; requires reprojecting to a local CRS (e.g., UTM).  
    * Preserves accuracy for distances, buffers, and areas at smaller scales (< 100 km).  
    * Example: calculating whether a household is within 5 km of a facility.  
  - **Equidistant projections:**  
    * Used when you need accurate distances across *large areas* (e.g., multiple states or countries).  
    * Example: analyzing how hurricane exposure varies along the US coast. 
  - **Network distance (roads, rivers, or travel time):**  
    * More realistic when accessibility depends on infrastructure or terrain.  
    * Requires specialized tools (`sfnetworks`, `dodgr`, or `gdistance`).  
    * Example: time to nearest hurricane shelter accounting for road networks.  

* **Filter / Clip:** Keep only features meeting spatial conditions or trim to boundaries.

---

## 4. Core Raster Operations (terra)

Raster operations handle continuous spatial surfaces (e.g., pollution, elevation).

### Single-Layer Operations

* **Classification / Thresholding:** Turn continuous pixels into categories.

* **Local Transformations:** Apply functions to each pixel (log, rescale, cap values).

### Neighborhood Operations

* **Focal (moving window):** Smooth, detect edges, or find local maxima.

* **Aggregation:** Reduce resolution by summarizing blocks of pixels.

### Multi-Layer Operations

* **Mosaicing:** Merge adjacent rasters into one.

* **Temporal Compositing:** Summarize across time (mean, max, etc.).

* **Resampling:** Match resolution and extent across datasets.

### Raster–Vector Interactions

* **Extraction:** Pull raster values at points or summarize within polygons.

* **Cropping / Masking / Trimming:** Restrict rasters to vector boundaries or regions of interest.

---

## 5. Visualization (tmap & ggplot2)
### tmap

* **Cartography-focused:** built for static and interactive maps.

* **Syntax:**

```{r}
tm_shape(polygons) +
  tm_fill("population") +
  tm_borders()
```

* Includes map elements (legends, scale bars, north arrows).

* Switch between static and interactive with tmap_mode("plot") or tmap_mode("view").

### ggplot2

* **General-purpose visualization** with spatial support via geom_sf().

* Ideal for combining spatial data with other plots.

* Example:

```{r}
ggplot(data = polygons) +
  geom_sf(aes(fill = population))
```

**Comparison:**

* Use **tmap** for publication-ready or interactive maps.

* Use **ggplot2** when integrating spatial and non-spatial plots.

---

## 6. Choosing between Census Geographic Files: Cartographic Boundary vs. TIGER/Line

When working with US administrative boundaries (states, counties, tracts, block groups) from the Census Bureau, you choose between two versions of the same geography:

* **TIGER/Line (TL) files:** the full-resolution legal boundaries. Very high vertex density — especially along coastlines and rivers — which means longer processing time, higher memory use, and more topology errors requiring `st_make_valid()`.

* **Cartographic Boundary (CB) files:** pre-simplified versions of the same geographies (available with `cb = TRUE` in `tigris`). Lighter, faster, and less error-prone.

**When to use each:**

* Use **CB files** for most analysis and mapping — including residential assignment (e.g., matching addresses or grid cells to counties). Their smoothed coastlines also reduce the problem of coastal points falling into artificial gaps between land and water polygons.

* Use **TL files** only when you need exact legal boundaries (e.g., precise area calculations along a coastline or jurisdictional edge).

---

## 7. Example Application: Using Distance Calculations to Examine Disparities in Access to Hurricane Shelters

We have two main datasets: one dataset containing the longitude and latitude coordinates of every hurricane shelter in Horry County, South Carolina (vector) and the Environmental Impacts Frame (EIF), which contains sociodemographic information on a 0.01 degree grid level (also vector). We want to examine how access (distance) to hurricane shelters varies by demographic group.

We can do this using sf in R with just a few simple operations.

1. Align the CRS of the EIF (earlier filtered to just Horry County to reduce run time) and the hurricane shelter data

```{r}
# Align CRS
if (st_crs(horry) != st_crs(shelters_sf)) {
  shelters_sf <- st_transform(shelters_sf, st_crs(horry))
}
```

2. Use st_nearest_feature() to match each EIF grid cell to its nearest shelter

```{r}
# Align CRS
if (st_crs(horry) != st_crs(shelters_sf)) {
  shelters_sf <- st_transform(shelters_sf, st_crs(horry))
}
```

3. Use st_distance() to compute the great-circle distance to that shelter, and then convert into miles to create the variable dist_shelter_miles


```{r}
# Great-circle distance in meters
dist_m <- st_distance(horry, shelters_sf[nn_idx, , drop = FALSE], by_element = TRUE)

# Convert to miles and attach
horry <- horry %>%
  mutate(dist_shelter_miles = as.numeric(units::set_units(dist_m, "mi")))
```

4) Calculate population-weighted average distance to nearest hurricane shelter by race
```{r}
race_avgs <- horry %>%
  st_drop_geometry() %>%
  summarise(
    w_avg_white_mi = weighted.mean(dist_shelter_miles, n_white, na.rm = TRUE),
    w_avg_black_mi = weighted.mean(dist_shelter_miles, n_black, na.rm = TRUE),
    w_avg_hispanic_mi = weighted.mean(dist_shelter_miles, n_hispanic, na.rm = TRUE)
  )
```


---


## 8. Additional Resources

* [sf manual](https://cran.r-project.org/web/packages/sf/sf.pdf)

* [sf cheat sheet](https://rstudio.github.io/cheatsheets/sf.pdf)

* [terra manual](https://cran.r-project.org/web/packages/terra/terra.pdf)

* [tmap manual](https://cran.r-project.org/web/packages/tmap/tmap.pdf)

* [ggplot2 manual](https://cran.r-project.org/web/packages/ggplot2/ggplot2.pdf)