# What is the Gridded EIF?

Derived from the Census Bureau's confidential Environmental Impacts Frame (EIF) microdata, the Gridded EIF is an experimental dataset fixed on an  0.01-degree grid -- approximately 1.2 square kilometers -- for North America. The dataset contains granular information on demographic counts by age, sex, race and ethnicity as well as counts of the population by race and ethnicity and household income decile. This highly-detailed data allows researchers to investigate issues on a more concentrated level.

# Where can I find the Gridded EIF on Dropbox?

The data is located in the following directory: Environmental Inequality Lab Shared Workspace/Data/Gridded_EIF. There are a variety of different files included in this folder, and you may need to pick and choose which ones are necessary for your own project. The subfolders (i.e., Age_Race_Sex, Race_Income, and Pollution) contain .parquet files. These files are in a column-oriented data storage format that supports efficient compression and retrieval. These subfolders contain parquet files for many years. If using the parquet files for a Real Time Analysis or a current-year project, use the most recent parquet files.

If not part of The Lab Dropbox, you can also retrieve these files from [the Census website](https://www2.census.gov/ces/
gridded_eif/).

# How to use the Gridded EIF

In order to use the Gridded EIF with the Dropbox data, please download and use R, as it is most compatible with spatial data. Please refer to the [working with spatial data page](https://github.com/jonathancolmer/lab-guide/wiki/Working-with-Spatial-Data#working-with-geospatial-data) for information about how to work with spatial data more generally. For a Gridded EIF merge, please download the following packages:
*  arrow to read Parquet files
*  dplyr and tidyr for data wrangling, part of the tidyverse


Typically, the Gridded EIF will need to be merged with a map or spatial information of some kind (i.e., a shapefile) in order to glean important characteristics of how individuals are grouped by area. Shapefiles can also be found in The Lab Dropbox, under Environmental Inequality Lab Shared Workspace/Real-Time/shapefiles. These are the most recent shapefiles in the Dropbox.

To first join the gridded EIF with a shapefile, you will need to use a version of the .rda file contained in the Gridded_EIF folder. Typically, you will use all_gridpoints.rda, although other gridpoint files also exist in the folder debating on the boundaries you may be interested in exploring (CBSAs and counties).

In order to ensure that a merge will go through, you will also need to clean the gridpoints file, renaming longitude and latitude from their standard names in the Gridded EIF (pm25_grid_x and pm25_grid_y) and converting these into numeric variables. You will also need to ensure that the CRS identifiers in the Gridded EIF match the ones in the shapefiles. The initial merge can look something like the following:

```r
# ============================================
# Load shapefiles and transform CRS
# ============================================

# Counties
counties <- st_read(file.path(shapefiles_loc, "cb_2018_us_county_500k/cb_2018_us_county_500k.shp"))
counties <- st_transform(counties, crs = 4326)

# States
states <- st_read(file.path(shapefiles_loc, "cb_2023_us_state_500k/cb_2023_us_state_500k.shp"))
states <- st_transform(states, crs = 4326)

# ============================================
# Load EIF gridpoints and prepare for spatial join
# ============================================

load(file.path(gp, "all_gridpoints.rda"))
all_gridpoints$lon <- as.numeric(as.character(all_gridpoints$pm25_grid_x))
all_gridpoints$lat <- as.numeric(as.character(all_gridpoints$pm25_grid_y))

all_gridpoints_sf <- st_as_sf(all_gridpoints, coords = c("lon", "lat"), crs = 4326)

# ============================================
# Spatial join with states
# ============================================

all_gridpoints_sf <- st_transform(all_gridpoints_sf, st_crs(states))
all_gridpoints_sf <- st_join(all_gridpoints_sf, states, join = st_within)

# ============================================
# Spatial join with counties
# ============================================

all_gridpoints_sf <- st_transform(all_gridpoints_sf, st_crs(counties))
all_gridpoints_sf <- st_join(all_gridpoints_sf, counties, join = st_within)

# Convert the sf object to a terra SpatVector for spatial operations
all_gridpoints_sp <- as(all_gridpoints_sf, "Spatial")
all_gridpoints_vect <- terra::vect(all_gridpoints_sf)

```
## Adding additional gridpoints information (i.e., Age_Race_Sex, Race_Income, Pollution)

After this initial merge, you can also add in more specific information. This may look like the following:

```r
# Convert spatial gridpoints to a data frame for easy merge
all_gridpoints_df <- as.data.frame(all_gridpoints_sp)
all_gridpoints_df$lat <- as.numeric(all_gridpoints_df$lat)
all_gridpoints_df$lon <- as.numeric(all_gridpoints_df$lon)

# Read in population and demographic data at the grid level (EIF parquet files)
grid_race_sex_age <- read_parquet(paste0(eif_loc_age, "gridded_v5a_pop_ageracesexeif_2024_realtime.parquet")) %>% ungroup()
grid_race_income <- read_parquet(paste0(eif_loc_inc, "gridded_v5a_pop_race_incomeeif_2024_realtime.parquet")) %>% ungroup()

# Merge the heat risk values with the demographic data
merged_income <- left_join(grid_race_income, all_gridpoints_df, by = c("pm25_grid_x", "pm25_grid_y"))
merged_demographics <- left_join(grid_race_sex_age, all_gridpoints_df, by = c("pm25_grid_x", "pm25_grid_y"))


```
