# Where homes, people and vacancy diverge in Scotland's neighbourhoods

Data and code for:

> Yang, Y., Yuan, X. and Wang, M. (2026) Where homes, people and vacancy diverge in Scotland's neighbourhoods. *Environment and Planning B: Urban Analytics and City Science*. https://doi.org/10.1177/23998083261518902

A permanent archived copy of this repository is on figshare: https://doi.org/10.6084/m9.figshare.35134588

![Figure 1](figure1.png)

*Figure 1. (a) Combinations of vacancy-rate, dwelling-stock and population change in Scotland's 2011 Data Zones, 2018–2023. (b) Trivariate map of the same changes, with five city panels.*

This repository holds the input data and the Python code for the derived variables, the statistics quoted in the article and the parts of Figure 1.

## Contents

| Path | Description |
|---|---|
| `figure1.ipynb` | Notebook that reads the data, derives the 2018–2023 changes, classifies them and draws the parts of Figure 1. |
| `figure1.png` | Figure 1 as published. |
| `data/` | Input files, listed below. The notebook reads them from a `data/` subfolder or, if there is none, from its own folder. |

## Data

| File | Content | Source |
|---|---|---|
| `household_estimates_2014_2023_2011dz.xlsx` | Dwellings and vacant dwellings by 2011 Data Zone, September 2014 to 2023; the 2018 and 2023 sheets are used | National Records of Scotland, Small Area Statistics on Households and Dwellings. https://www.nrscotland.gov.uk/publications/small-area-statistics-on-households-and-dwellings/ |
| `population_2018_2011dz.xlsx` | Mid-2018 population by 2011 Data Zone (rebased, corrected release) | National Records of Scotland, Rebased Small Area Population Estimates for 2011 to 2021 (2011 Data Zones). https://www.nrscotland.gov.uk/publications/rebased-small-area-population-estimates-for-2011-to-2021-2011-data-zones/ |
| `population_2023_2011dz.xlsx` | Mid-2023 population by 2011 Data Zone | National Records of Scotland, Small Area Population Estimates, Mid-2023 and Mid-2024 (2011 Data Zones). https://www.nrscotland.gov.uk/publications/small-area-population-estimates-mid-2023-and-mid-2024-2011-data-zones/ |
| `data_zone_boundaries_2011.zip` | Data Zone Boundaries 2011 (shapefile) | Scottish Government. https://spatialdata.gov.scot/geonetwork/srv/api/records/7d3e8709-98fa-4d71-867c-d5c8293823f2 |
| `hillshade_scotland.tif` | Hillshade of Scotland at about 290 m resolution, EPSG:27700. Band 1 is the shade and band 2 the mask of the Data Zone extent. Derived from OS Terrain 50 | Ordnance Survey, OS Terrain 50. https://www.ordnancesurvey.co.uk/products/os-terrain-50 |
| `ne_10m_ocean.zip`, `ne_10m_admin_0_countries.zip` | Sea and country polygons at 1:10m, used for the surroundings of the map | Natural Earth. https://www.naturalearthdata.com/ |

The statistical and boundary files are used as published, without editing. The hillshade is a derived product and is supplied ready to use, because the source elevation model is distributed as a large number of separate tiles.

## Running the code

1. Install Python 3.10, Jupyter and the packages listed below.
2. Open `figure1.ipynb` from this folder and run all cells. This takes about two minutes and writes three 300 dpi images to this folder: `figure1a_parallel_sets.png`, `figure1b_map.png` and `figure1b_city_panels.png`.

Package versions used: numpy 2.2.6, pandas 2.3.1, geopandas 1.1.1, shapely 2.1.1, pyproj 3.7.1, pyogrio 0.11.1, rasterio 1.4.4, matplotlib 3.10.5, openpyxl 3.1.5.

The notebook checks that every source covers the same 6,976 Data Zones before joining them. Three Data Zones had no dwellings in 2018 or 2023, so their vacancy rate is undefined; the classification covers the remaining 6,973. The last cell prints the statistics quoted in the text.

## Licences

National Records of Scotland and Scottish Government data are Crown copyright and are reused under the Open Government Licence v3.0 (https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). The hillshade contains OS data © Crown copyright and database right 2024, also under the Open Government Licence v3.0. Natural Earth data are in the public domain.
