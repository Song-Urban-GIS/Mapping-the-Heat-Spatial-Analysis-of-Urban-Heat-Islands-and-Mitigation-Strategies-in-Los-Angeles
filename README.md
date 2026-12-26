# Mapping the Heat in Los Angeles

A census-tract analysis of heat, tree canopy, and household income across Los Angeles County. It asks a practical question: where should cooling measures come first?

**[View the interactive StoryMap](https://arcg.is/0uz0ya1)**

![Map of Los Angeles census tracts by how many of three conditions they meet: high heat, low tree canopy, and low income](map_priority_tracts.jpg)

*Dark red tracts are in the hottest, lowest-canopy, and lowest-income quarters of the county at the same time.*

## Key findings

- **101 of 2,454 tracts** meet all three conditions. About **390,000 people** live in them, mostly in South LA and Southeast LA County.
- Average heat severity is **2.58** (on a 0–5 scale) in the lowest-income quarter of tracts and **1.23** in the highest-income quarter.
- Tree canopy covers **11.1%** of the land in the lowest-income quarter and **23.2%** in the highest-income quarter.
- 99 of the 101 priority tracts also score at or above the 75th percentile in the draft CalEnviroScreen 5.0.

![Heat severity map of the Los Angeles area, summer 2025](map_heat_severity.jpg)

*Areas with no color are at or below the city average, or outside the urban area.*

## Data

| Dataset | Source |
| --- | --- |
| [Heat severity, summer 2025](https://www.arcgis.com/home/item.html?id=3fc192ec2582417e95bc833b6c6cbef8) (derived from Landsat 8) | Trust for Public Land |
| [Tree canopy by census tract](https://www.arcgis.com/home/item.html?id=87ed4ed088f14b07be2dcff51500f68f) (2020 imagery) | Los Angeles County Enterprise GIS |
| Median household income (ACS 5-year estimates) | U.S. Census Bureau |
| [CalEnviroScreen 5.0](https://data.ca.gov/dataset/draft-calenviroscreen-5-0) (draft, 2026) | California OEHHA |

The combined tract layer is public: [LA County Heat, Tree Canopy and Income by Census Tract](https://www.arcgis.com/home/item.html?id=d082dbfd20a445a99a9a62cf27a1895e).

## Method

1. Averaged the heat severity raster within each census tract, counting areas at or below the city average as 0.
2. Joined heat, tree canopy, and median household income by tract ID.
3. Compared average heat and canopy across income groups and measured rank correlations.
4. Marked tracts in the hottest quarter, the lowest-canopy quarter (10% or less), and the lowest-income quarter ($66,565 or less), then counted how many conditions each tract meets.

## Limitations

- The heat data describe relative surface heat seen by satellite, not the air temperature people feel.
- The priority tracts depend on cutoffs within this dataset. Different cutoffs would change the list.
- The analysis shows correlation, not cause. Distance from the coast, elevation, and building density were not tested.

## About

Created by Jeonghyun Song, B.A. Urban Studies, University of California, Irvine.

This project began as coursework for Technology and Smart Cities (Winter 2025). It was rebuilt in December 2026 with tract-level data and new maps in ArcGIS Online. AI tools assisted with the calculations and editing.

Related project: [Quantifying Green Equity](https://storymaps.arcgis.com/stories/73f87fce185d4cc9b179c98cbc165b47), on tree canopy and income in Los Angeles.
