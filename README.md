# NYC Urban Spatial Analysis Pipeline

**Author:** Krishan Kumar Gupta | MS Computer Engineering, NYU Tandon  
**Contact:** kg3868@nyu.edu

## Overview

A Python-based spatial ETL pipeline demonstrating geospatial data processing, QA/QC, data integration, and interactive web map visualization using NYC urban indicator data.

This project was built to demonstrate competency in:
- Spatial data QA/QC and cleaning
- ETL workflows for geospatial datasets
- GeoJSON generation for web mapping
- Interactive Leaflet.js map visualization
- Borough-level spatial aggregation and reporting

## Project Structure

```
nyc-urban-spatial-analysis/
├── nyc_spatial_analysis.py      # Main ETL pipeline
├── nyc_urban_data_clean.csv     # Cleaned output dataset
├── nyc_urban_data.geojson       # GeoJSON for web mapping
├── nyc_urban_map.html           # Interactive Leaflet map
└── README.md
```

## Pipeline Steps

1. **Data Generation** - Synthetic NYC neighborhood dataset with urban indicators (green space %, flood risk score, public organization count)
2. **Spatial QA/QC** - Bounding box validation, duplicate detection, missing coordinate flags, value range checks
3. **Spatial Aggregation** - Borough-level summary statistics
4. **CSV Export** - Clean structured dataset export
5. **GeoJSON Generation** - Feature collection for web mapping integration
6. **Interactive Map** - Leaflet.js choropleth map with popup details and flood risk color coding

## Key Features

- **QA/QC checks:** Bounding box validation, duplicate detection, attribute range validation, completeness flags
- **GeoJSON output:** Compatible with QGIS, ArcGIS, Mapbox, and web mapping frameworks
- **Interactive map:** Color-coded flood risk markers, circle size scaled by public org count, clickable popups
- **Borough aggregation:** Average green space %, flood risk scores, and total organization counts

## Technologies

- Python (no external GIS dependencies required)
- GeoJSON (RFC 7946)
- Leaflet.js (web mapping)
- OpenStreetMap tiles

## How to Run

```bash
python nyc_spatial_analysis.py
```

Outputs: `nyc_urban_data_clean.csv`, `nyc_urban_data.geojson`, `nyc_urban_map.html`

Open `nyc_urban_map.html` in any browser to view the interactive map.

## Related Work

Also see: [NYC Open Data Rodent Infestation Analysis](https://github.com/akashchauhanweb/nycOpenDataAnalysisOnRodentInfestation) — collaborative NYC Open Data analysis project.
