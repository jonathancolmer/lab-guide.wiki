# What is the Environmental Impacts Frame?

The Census Environmental Impacts Frame (EIF) is a confidential microdata infrastructure that links _individual-level_ socioeconomic data and residential histories with high-resolution (1 km by 1 km grid cell) pollution data. Unlike the publicly available Gridded EIF (which aggregates to ~1 km² grid cells and contains only population counts), the EIF provides individual-level observations, enabling analyses that are not feasible with place-based aggregate data. The EIF is accessible to approved researchers through Federal Statistical Research Data Centers (FSRDCs). For a full description of the EIF's construction, coverage, and research applications, see [[Voorheis et al. (2025)](https://www2.census.gov/ces/wp/2025/CES-WP-25-36.pdf)](https://www2.census.gov/ces/wp/2025/CES-WP-25-36.pdf).

The EIF consists of two core modules: a time-invariant **demographic spine** (sourced from the Census Numident, containing date of birth, place of birth, date of death where applicable, sex, race, and ethnicity) and an annual **Residential History File** (RHF) that assigns a primary residential address to each individual in each year, drawn from a hierarchy of administrative data sources (IRS 1040s, Medicare, 1099s, MAF-ARF, HUD, NCOA, VSGI). Individuals are uniquely identified by Protected Identification Keys (PIKs). Individuals with residential history have an associated MAFID (residential address identifier) and geographic coordinates (`best_longitude` and `best_latitude`) linked to that MAFID. When no MAFID is available, coordinates are instead the population-weighted centroid of the individual's ZIP code.


# Merging Demographic Data

The demographic spine provides age, sex, race/ethnicity, and mortality information. Merge the spine to `eif_locations`, then filter out deceased individuals and anyone implausibly old (110+, who likely died before universal digitization of death certificates by SSA):

```r
##### Demographic Data #####

# Merge EIF locations to spine, exclude dead people
eif_locations <- left_join(eif_locations, skinny_spine)
eif_locations <- eif_locations %>% filter(death_date_final > as.numeric(paste0(year, "1231")) | is.na(death_date_final))

# Exclude anyone without a death date who is over 110 -- these are mostly people
# who died before universal digitization of death certificates by SSA
eif_locations <- eif_locations %>% filter(numi_birth_date_final >= as.numeric(paste0(year-110, "0101")))

# Remove spine from memory
rm(skinny_spine)
gc()
```

### Income data

Income comes from the IRS databank (`db_small`). Filter to primary filers (`pik == pik_p`) to avoid double-counting within tax units, and keep only non-missing adjusted gross income (`adjgross`):

```r
# Clean the databank - keep only AGI (adjgross) and filter to primary filers
# (pik_p) to avoid double-counting
db_small <- db_small %>%
  filter(pik == pik_p, !is.na(adjgross)) %>%
  dplyr::select(pik, adjgross)

# Merge the databank to the EIF
eif_locations <- left_join(eif_locations, db_small)

rm(db_small)
gc()
```

Household income is the sum of `adjgross` (the mean in the case of > 10 primary filers per mafid, to avoid implausibly large values) within `best_mafid` (since filtering to primary filers avoids double-counting within tax units). Set household income to NA in cases where `best_mafid` is NA. 

```
eif_locations <- eif_locations %>%
  group_by(best_mafid) %>% # group by household
  mutate(
    n_permafid = n(),
    household_income = sum(adjgross, na.rm = TRUE)
  ) %>%
  ungroup() %>%
  mutate(
    household_income = if_else(n_permafid>10, household_income/n_permafid, household_income), # take the mean where n in a given best_mafid > 10
    household_income = ifelse(household_income <= 0, NA, household_income), # set non-positive AGIs to NA 
    household_income = if_else(is.na(best_mafid), NA_real_, household_income) # set household_income to NA where best_mafid is NA
  ) %>%
  select(-n_permafid)

```

_**The 2023 databank is a special case and requires additional handling to avoid duplicate values.**_ In contrast to the 1999--2022 databanks, the 2023 databank is simply a pull from the raw 1040s with just AGI and variable names relabeled to match the databank. As such, individuals who both appear as a dependent and filed their own return appear twice. Immediately deduplicate by assigning those individuals to their "dependent" return:

```
databank_2023_deduplicated <- databank_2023_withduplicates %>%
  arrange(desc(adjgross)) %>%
  distinct(pik, .keep_all = TRUE)


```

# Merging Geographic Identifiers

### Census tract and county

Census tract (`GEOID`) and county (`cty_fips`) identifiers are assigned via the `mafx_blocks` crosswalk, which links MAFIDs to Census blocks. The CONUS restriction (excluding AK, HI, and territories) is applied here:

```r
# Merge in county and census tract identifiers
mafx_blocks <- data.table::fread("/projects/data/mafx_blocks.csv", data.table = F)

eif_locations <- left_join(eif_locations, mafx_blocks %>%
                    mutate(cty_fips = 1000 * TAB2010BLKST + TAB2010BLKCOU) %>%
                    mutate(
                        GEOID = paste0(
                            sprintf("%02d", TAB2010BLKST),
                            sprintf("%03d", TAB2010BLKCOU),
                            sprintf("%06d", TAB2010BLKTRACT))) %>%
                    rename(best_mafid = MAFID) %>%
                    filter(!TAB2010BLKST %in% c(2, 15, 60, 66, 69, 72, 78)) %>%
                    dplyr::select(best_mafid, cty_fips, GEOID, TAB2010BLKST))

# Remove mafx_blocks from memory
rm(mafx_blocks)
gc()
```

### ZIP/ZCTA

ZIP codes are assigned via the `maf_zip` crosswalk, which links MAFIDs to `LOCZIP`:

```r
# Merge ZIP codes to eif_locations
eif_locations <- eif_locations %>%
  left_join(maf_zip %>% dplyr::select(MAFID, LOCZIP),
            by = c("best_mafid" = "MAFID"))
```

**Important:** `maf_zip` covers postal and organizational MAFIDs, not residential ones. Most EIF individuals will not match `maf_zip` directly — ZIP coverage will structurally be lower than tract/county coverage. The spatial fallback (described below) is the primary ZCTA assignment mechanism for residential individuals.

### Cleaning the ZIP shapefile

The ZIP/ZCTA boundary file needs some pre-processing. Many ZIP codes in `maf_zip` have no corresponding ZCTA polygon because ZCTAs are built from physical mail delivery routes — PO Box-only ZIPs, university ZIPs, and other organizational ZIPs have no geographic footprint. To handle this, identify unmatched ZIPs and do a point-in-polygon join using the MAFID's coordinates to assign the containing ZCTA:

```r
##### Administrative Boundaries #####

# ---- Clean ZIP Shape File ----
# Convert ZCTA5CE10 (ZIP code) from string to integer
zip_bounds <- zip_bounds %>%
  mutate(ZCTA5CE10 = as.integer(ZCTA5CE10))

# ---- Identify unmatched ZIPs ----
unmatched <- maf_zip %>%
  filter(!LOCZIP %in% zip_bounds$ZCTA5CE10)

matched <- maf_zip %>%
  filter(LOCZIP %in% zip_bounds$ZCTA5CE10)

# ---- Convert unmatched to sf, set CRS to 4326 (WGS84), transform to 5070 ----
unmatched_sf <- unmatched %>%
  filter(!is.na(OFLON), !is.na(OFLAT)) %>%
  mutate(OFLON = as.numeric(OFLON),
         OFLAT = as.numeric(OFLAT)) %>%
  filter(!is.na(OFLON), !is.na(OFLAT)) %>%
  st_as_sf(coords = c("OFLON", "OFLAT"), crs = 4326) %>%
  st_transform(st_crs(zip_bounds))  # reproject to 5070

# ---- Point-in-polygon join ----
rescued <- unmatched_sf %>%
  st_join(zip_bounds %>% select(ZCTA5CE10, geometry),
          join = st_within) %>%
  st_drop_geometry() %>%
  mutate(LOCZIP = ZCTA5CE10) %>%
  select(-ZCTA5CE10)

# ---- Rebuild clean maf_zip ----
maf_zip <- bind_rows(matched, rescued)
```

# Merging Pollution Data

Grid-cell-level pollution values are merged to individuals via the 0.01-degree grid cell identifiers (`pm25_grid_x` and `pm25_grid_y`). These are assigned by rounding each individual's coordinates and snapping to the nearest grid cell center:

```r
# ---- Merge the pollution data with the EIF ----

# Assign 1 km grid cell ids to the EIF
eif_locations <- eif_locations %>%
  mutate(lat_round = round(best_latitude, 2),
         long_round = round(best_longitude, 2)) %>%
  mutate(pm25_grid_x = as.character(ifelse(long_round < best_longitude, long_round + 0.005, long_round - 0.005)),
         pm25_grid_y = as.character(ifelse(lat_round < best_latitude, lat_round + 0.005, lat_round - 0.005))) %>%
  dplyr::select(-lat_round, -long_round)

# Merge PM2.5, O3, and NO2 with the EIF
eif_locations <- left_join(eif_locations, eif_pollution %>%
                    dplyr::select(pm25_grid_x, pm25_grid_y, O3_sedac, NO2_sedac, pm25_ACAG_gwr))

# Remove eif_pollution from memory
rm(eif_pollution)
gc()

# Merge RSEI data with the EIF
eif_locations <- left_join(eif_locations, eif_rsei %>%
                    dplyr::select(pm25_grid_x, pm25_grid_y, rsei_toxconc))
```

### Assigning Pollution at Different Aggregation Levels

To assign pollution at coarser aggregation levels (census tract, ZIP/ZCTA, county), compute geographic means from the _**raw pollution rasters**_ and join them to individuals via geographic identifiers (`GEOID` for tracts, `LOCZIP` for ZCTAs, `cty_fips` for counties). Note that the gridded pollution data _only contains populated grid cells_. By consequence, any analysis that draws on the Gridded EIF for tract- or county-level averages will include populated areas only, implicitly population-weighting the results.

If you wish to calculate **geographically weighted means** — i.e., the true average pollution level across an entire tract or county, regardless of whether anyone lives there — you should instead use the `exactextractr` package with the relevant shapefile and _raw pollution raster_. The `exact_extract()` function handles area-weighting for grid cells that straddle polygon boundaries, which is important for smaller geographies like census tracts. 

```r
library(exactextractr)

# Compute area-weighted mean PM2.5 for each census tract
tract_pm25 <- exact_extract(pm25_raster, conus_tracts, fun = "mean", append_cols = "GEOID") %>%
  rename(pm25_tract = mean)

# Join back to individuals
eif_locations <- eif_locations %>%
  left_join(tract_pm25, by = "GEOID")
```


# Spatial Fallback for Unmatched Records

Some individuals will fail the `mafx_blocks` or `maf_zip` crosswalk lookups and have NA for `GEOID`, `LOCZIP`, or both. These records still have `best_longitude` and `best_latitude` and can be assigned geographic identifiers through a spatial fallback. The fallback converts coordinates to `sf` point geometries and does point-in-polygon joins against tract and ZCTA boundaries.

To manage memory, the join is done on **unique coordinate pairs** rather than individual-level records, and results are joined back by coordinates.

Before performing any spatial joins, fix invalid geometries in the boundary shapefiles. Some of the shapefiles have topology issues — self-intersections, slivers — that cause `TopologyException` errors during `st_within`. Always call `st_make_valid()` on polygon layers before spatial joins:

```r
conus_tracts <- st_make_valid(conus_tracts)
zip_bounds <- st_make_valid(zip_bounds)
```

### Tract and ZIP spatial joins

```r
# ---- Spatial fallback for unmatched admin boundaries ----

# Extract only the unique coordinates that need tract assignment
coords_needing_geoid <- eif_locations %>%
  filter(is.na(GEOID), !is.na(best_latitude), !is.na(best_longitude)) %>%
  distinct(best_longitude, best_latitude) %>%
  st_as_sf(coords = c("best_longitude", "best_latitude"),
           crs = 4326, remove = FALSE) %>%
  st_transform(5070)

# Tract spatial join
if (nrow(coords_needing_geoid) > 0) {
  coords_needing_geoid <- st_join(coords_needing_geoid,
                                  conus_tracts[, c("GEOID", "geometry")] %>%
                                    rename(GEOID_spatial = GEOID),
                                  join = st_within,
                                  left = TRUE)
  message("tract join complete")
}

# Extract unique coordinates that need ZIP assignment
coords_needing_zip <- eif_locations %>%
  filter(is.na(LOCZIP), !is.na(best_latitude), !is.na(best_longitude)) %>%
  distinct(best_longitude, best_latitude) %>%
  st_as_sf(coords = c("best_longitude", "best_latitude"),
           crs = 4326, remove = FALSE) %>%
  st_transform(5070)

# ZIP spatial join
if (nrow(coords_needing_zip) > 0) {
  coords_needing_zip <- st_join(coords_needing_zip,
                                zip_bounds[, c("ZCTA5CE10", "geometry")],
                                join = st_within,
                                left = TRUE)
  message("ZIP join complete")
}
```

### Two-pass strategy: `st_within` + `st_nearest_feature`

`st_within` is strict — a point sitting exactly on the border between two polygons is not considered "within" either of them, producing NA. ZCTAs can also have genuine coverage gaps (water bodies, unpopulated areas) where no polygon exists. To handle these edge cases, add a second-pass rescue using `st_nearest_feature`:

```r
  # Second-pass rescue for boundary-edge points that st_within missed
  still_missing <- is.na(coords_needing_zip$ZCTA5CE10)
  if (sum(still_missing) > 0) {
    nearest_idx <- st_nearest_feature(coords_needing_zip[still_missing, ],
                                      zip_bounds)
    coords_needing_zip$ZCTA5CE10[still_missing] <-
      zip_bounds$ZCTA5CE10[nearest_idx]
  }
  message("ZIP nearest-feature rescue complete")
```

### Patching results back into `eif_locations`

Build lookup tables from the spatial join results and join them back to the full individual-level dataset by coordinates:

```r
# Build lookup tables
geoid_lookup <- coords_needing_geoid %>%
  st_drop_geometry() %>%
  select(best_longitude, best_latitude, GEOID_spatial)

zip_lookup <- coords_needing_zip %>%
  st_drop_geometry() %>%
  select(best_longitude, best_latitude, ZCTA5CE10)

rm(coords_needing_geoid, coords_needing_zip)
gc()

# Patch results back into eif_locations
eif_locations <- eif_locations %>%
  left_join(geoid_lookup, by = c("best_longitude", "best_latitude")) %>%
  left_join(zip_lookup, by = c("best_longitude", "best_latitude")) %>%
  mutate(
    GEOID = if_else(is.na(GEOID), GEOID_spatial, GEOID),
    cty_fips = if_else(
      is.na(cty_fips) & !is.na(GEOID),
      as.numeric(substr(GEOID, 1, 5)),
      cty_fips
    ),
    TAB2010BLKST = if_else(
      is.na(TAB2010BLKST) & !is.na(GEOID),
      as.numeric(substr(GEOID, 1, 2)),
      TAB2010BLKST
    ),
    LOCZIP = if_else(is.na(LOCZIP), ZCTA5CE10, LOCZIP)
  ) %>%
  select(-GEOID_spatial, -ZCTA5CE10)

rm(geoid_lookup, zip_lookup)
gc()

message("spatial fallback complete")
```


# Restricting to the Contiguous U.S.

Filtering on state FIPS alone (`TAB2010BLKST`) is insufficient for a CONUS restriction — records that failed the `mafx_blocks` crosswalk have NA for `TAB2010BLKST` and will pass through `filter(!TAB2010BLKST %in% c(2, 15, ...))` undetected, even if they are located in Alaska or Hawaii.

The solution is a hybrid approach: the FIPS filter in the `mafx_blocks` join (shown above) handles crosswalk-matched records, while a coordinate-based spatial filter handles the crosswalk failures:

```r
# Spatial CONUS check for records that failed the crosswalk
unique_conus_coords <- eif_locations %>%
  filter(!is.na(best_latitude) & !is.na(best_longitude)) %>%
  filter(is.na(TAB2010BLKST)) %>%
  distinct(best_latitude, best_longitude) %>%
  st_as_sf(coords = c("best_longitude", "best_latitude"), crs = 4326, remove = FALSE) %>%
  st_transform(5070) %>%
  st_filter(national_poly_conus_sf) %>%
  st_drop_geometry()

eif_locations <- bind_rows(
  eif_locations %>% filter(is.na(best_latitude) | is.na(best_longitude)),
  eif_locations %>% filter(!is.na(TAB2010BLKST)),
  eif_locations %>%
    filter(!is.na(best_latitude) & !is.na(best_longitude) & is.na(TAB2010BLKST)) %>%
    semi_join(unique_conus_coords, by = c("best_latitude", "best_longitude"))
)
```


# Working with Large Data

The EIF is a large and memory-intensive data frame. Depending on the analysis and the sample, scripts can take tens of hours to run. Here are some best practices to reduce run time and avoid inefficiencies.

### Save intermediate files throughout the pipeline

This way, if you need to debug, you can simply load in an intermediate file as opposed to rerunning from scratch. Save intermediate files using `write_dataset()` or `write_parquet()` from the `arrow` package. Then open them using `open_dataset()` and `collect()`:

```r
# Save
arrow::write_parquet(eif_locations, paste0("/projects/.../eif_locations_clean_", year, ".parquet"))

# Load
eif_locations <- arrow::open_dataset("/projects/.../eif_locations_clean_2016.parquet") %>% collect()
```

If your data include a geometry column, call `st_drop_geometry()` before any Arrow write step to avoid errors.

### Impose restrictions early

Apply any sample restrictions (CONUS filter, age filter, etc.) as early in the pipeline as possible so downstream joins and spatial operations run on a smaller dataset. For instance, if your analysis focuses solely on the contiguous U.S., do not expend compute time processing Puerto Rico, Hawaii, and Alaska.

### Use `select()` before `collect()` for Arrow datasets

When computing summary tables from large Parquet files, you often cannot `collect()` the entire dataset into memory. But Arrow's native `summarise()` has compatibility issues with some column types (notably PM2.5 from NetCDF and RSEI from CSV sources, which silently return NA). The workaround is to `select()` only the columns you need, then `collect()`, then summarise in R:

```r
age_table <- open_dataset("eif_locations_withpollution.parquet") %>%
  filter(age > 0 & age <= 80) %>%
  select(age, pm25_ACAG_gwr, rsei_toxconc, NO2_sedac, O3_sedac,
         pm25_tract, rsei_tract, no2_tract, o3_tract) %>%
  collect() %>%
  group_by(age) %>%
  summarise(
    mean_pm25_grid = mean(pm25_ACAG_gwr, na.rm = TRUE),
    # ...
  )
```

### Deduplicate before spatial operations

For spatial joins on individual-level data, collapse to unique coordinate pairs first (`distinct(best_longitude, best_latitude)`), perform the join, and then join the results back. Many individuals share the same MAFID and therefore the same coordinates, so this can reduce the number of point-in-polygon lookups from hundreds of millions to a few million.

### Clean up large objects

Use `rm()` followed by `gc()` after large objects are no longer needed, as shown throughout the code examples above.

### Use cartographic boundary files where appropriate

Where appropriate for your analysis, use **Cartographic Boundary (CB)** shapefiles (available via `tigris` with `cb = TRUE`) instead of TIGER/Line (TL) shapefiles. TL files have much higher vertex density (especially along coastlines), resulting in significantly longer processing time, higher memory usage, and more topology issues requiring `st_make_valid()`. CB files are pre-simplified for analysis and are better for residential assignment tasks on both accuracy and performance — their smoothed coastlines actually reduce the problem of coastal addresses falling into artificial gaps between land polygons and water.

Do **not** use `st_simplify()` on boundary shapefiles intended for geographic assignment — vertex removal shifts boundary edges and can cause misclassification. CB files are already appropriately simplified.

### Avoid DuckDB for mixed-source pollution data

DuckDB (`to_duckdb()`) can silently return NULL for columns whose metadata originates from certain file formats (NetCDF, CSV). If summary statistics come back as NA for some pollutants but not others, this is the likely cause. Use Arrow's native operations instead.


# Submitting Jobs on the Server

Jobs on the IRE HPC cluster are submitted via the `qR` wrapper, which submits your R script as a PBS batch job and ensures you receive log files. The general pattern is:

```bash
qR your_script.R
```

This produces two log files in your logs directory:
- `{jobid}.hpc-login.rm.census.gov.OU` — stdout (output from `print()`, `cat()`)
- `{jobid}.hpc-login.rm.census.gov.ER` — stderr (output from `message()`, warnings, and errors)

For processing multiple years simultaneously, create year-specific wrapper scripts (e.g., `2000.R`) that hardcode `year <- 2000` and source the main script, then submit them in a bash loop:

```bash
for y in $(seq 2000 2001 2002 2003 2004 2005 2006 2007); do
  qR ${y}.R
done
```

### Leave `message()` calls throughout the script

Insert `message()` calls at key checkpoints so you can see where in the code the job is when you check the `.ER` log:

```r
message("loaded eif_locations")
# ... processing ...
message("tract join complete")
# ... processing ...
message("ZIP join complete")
```

### Use `tidylog` to diagnose join and filter problems

The `tidylog` package wraps `dplyr` functions and automatically prints a summary of what each operation actually did — how many rows matched, how many were dropped, how many columns were added. This is invaluable for diagnosing silent data issues in batch jobs. Just load it at the top of your script:

```r
library(tidylog)
```

Then run your joins normally. `tidylog` will print output like:

```
left_join: added one column (LOCZIP)
           > rows only in eif_locations: 40,000,000
           > rows only in maf_zip:       2,000,000
           > matched rows:               331,000,000
           > ===
           > rows total:                 371,000,000
```

The key numbers to look at are:
- **matched rows** — how many actually joined
- **rows only in eif_locations** — unmatched records (expected for `maf_zip`, worth investigating for `mafx_blocks`)
- **rows total** — if this differs from your starting `nrow(eif_locations)`, rows are being duplicated or dropped, meaning something unexpected is happening in the join

Since `tidylog` output goes to stderr, it will appear in your `.ER` log file alongside your `message()` calls, giving you a complete picture of what the script did without having to add manual diagnostic code everywhere.