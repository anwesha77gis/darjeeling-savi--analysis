#  Soil Adjusted Vegetation Index (SAVI) Analysis

## Overview

This project presents a **Soil Adjusted Vegetation Index (SAVI)** map of **Darjeeling District, West Bengal**, generated from satellite imagery to assess vegetation health while minimizing the influence of soil brightness. SAVI is particularly effective in areas with sparse vegetation, where exposed soil can significantly affect vegetation index values.

The output map classifies vegetation into different density classes, allowing for improved interpretation of vegetation cover, barren land, bare soil, and water bodies.



## Objectives

- Generate a SAVI map from multispectral satellite imagery.
- Assess vegetation health across Darjeeling District.
- Reduce soil background effects in vegetation analysis.
- Classify vegetation into different density categories.
- Produce a thematic map suitable for visualization and environmental assessment.


## SAVI Formula

The SAVI is calculated using the following equation:

\[
SAVI = \frac{(NIR - Red)}{(NIR + Red + L)} \times (1 + L)
\]

Where:

- **NIR** = Near Infrared Band
- **Red** = Red Band
- **L** = Soil brightness correction factor (commonly 0.5)



## SAVI Classification

| Class | Description |
|--------|-------------|
| Water Body | Water bodies |
| Bare Rock | Rocky surfaces |
| Barren Land | Land with little or no vegetation |
| Bare Soil | Exposed soil |
| Very Sparse Vegetation | Very low vegetation cover |
| Sparse Vegetation | Low vegetation density |
| Moderate Vegetation | Moderate vegetation cover |
| Good Vegetation | Healthy vegetation |
| Dense Vegetation | Dense and healthy vegetation |


## Map Features

The map includes:

- District Boundary
- North Arrow
- Scale Bar
- SAVI Classification Legend
- Vegetation Density Distribution



## Software Used

- QGIS
- ArcGIS Pro 
- Python 
- GDAL



## Data Source

Satellite imagery used for this project can be obtained from:

- Sentinel-2 (Copernicus Programme)
- Landsat 8/9 (USGS)

Replace this section with the exact satellite imagery source and acquisition date used in your analysis.


## Project Structure

```
darjeeling-savi-analysis/
│
├── README.md
├── maps/
│   └── darjeeling_savi_map.jpg
├── data/
│   ├── raw/
│   └── processed/
├── results/
├── scripts/
└── docs/


## Output

The primary output is a classified SAVI map illustrating vegetation density across Darjeeling District.


## Applications

This analysis can be used for:

- Vegetation Monitoring
- Forest Management
- Agricultural Assessment
- Land Cover Mapping
- Soil and Vegetation Analysis
- Environmental Monitoring
- Ecological Studies
- Natural Resource Management


## Future Improvements

- Seasonal SAVI comparison
- Time-series vegetation monitoring
- Land cover classification
- Change detection analysis
- Accuracy assessment
- Integration with additional vegetation indices (NDVI, EVI)


## Author

Anwesha Das

GIS & Remote Sensing Enthusiast
