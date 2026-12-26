# Awesome-Geospatial-Intelligence-Analytics

# Awesome-Geospatial-Intelligence-Analytics

## Top Geospatial Intelligence & Analytics Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Earth Observation, Satellite Imagery Analysis, Spatial Data Science & Location Intelligence*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Geospatial Intelligence & Analytics (GEOINT)**. These tools process multi-spectral and SAR satellite imagery, analyze massive vector and raster datasets, run spatial machine learning models, monitor supply chains and environmental changes, and render interactive 3D/2D geospatial visualizations.



**Examples** include Palantir Geospatial Analytics, Esri ArcGIS, CARTO, Mapbox, Orbital Insight, Descartes Labs, Planet Insights, EarthDaily, Satellogic, and Nearmap (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted GIS, cloud-native raster/vector processing (STAC, COG, GeoParquet), spatial SQL databases, and satellite computer vision — ideal for GEOINT analysts, remote sensing scientists, urban planners, and developers building transparent, vendor-lock-in-free geospatial pipelines.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Palantir Foundry / Gotham Geospatial](https://palantir.com)** | Enterprise operational intelligence platform fusing multi-source satellite imagery, AIS/ADS-B telemetry, and vector maps for defense, supply chain, and crisis response analytics. | ~$10,000+ (scoped enterprise pilot; full production contracts $100,000s+/yr) | No public free tier; time-bound 1–3 month enterprise pilot licenses available by sales approval |
| **[Esri ArcGIS Online & Enterprise](https://esri.com)** | Industry-standard cloud and enterprise GIS suite for spatial analytics, 3D mapping, remote sensing workflows, and enterprise location intelligence. | Annual subscription based on User Types (e.g., Creator, Professional; quote-based) | 21-day free trial (with 30-day grace period post-trial to upgrade and keep maps/data) |
| **[CARTO](https://carto.com)** | Cloud-native location intelligence platform built directly on modern data warehouses (BigQuery, Snowflake, Databricks) for spatial SQL analytics and large-scale map visualization. | $0 (developer/evaluation) or custom Enterprise tiers (Small, Medium, Strategic) | 30-day free trial for cloud-native spatial analytics and workspace features |
| **[Mapbox](https://mapbox.com)** | Developer-centric location data and mapping platform providing vector tiles, global geocoding, navigation SDKs, and high-performance spatial rendering. | $5.00 / 1,000 web map loads; $0.75 / 1,000 geocoding requests; $2.00 / 1,000 routing requests | Free forever up to 50,000 web map loads/mo, 25,000 mobile MAUs/mo, 100,000 geocoding/routing requests/mo, 50,000 static images/mo (credit card required) |
| **[Orbital Insight (Privateer)](https://orbitalinsight.com)** | Geospatial analytics platform combining computer vision, SAR/optical satellite imagery, and anonymized mobile/AIS geolocation data to track global economic activity. | Enterprise quote-only (no public rate card; folded into Privateer Elements/Wayfinder) | No self-serve free tier or trial; custom demo or proof-of-concept via enterprise sales |
| **[Descartes Labs (EarthDaily)](https://descarteslabs.com)** | Cloud-scale planetary data refinery and machine learning platform built to ingest, calibrate, and model petabytes of multi-sensor Earth observation data. | ~$25,000–$100,000+/yr (custom enterprise contracts based on compute, seats, and data) | No self-serve free tier or trial; custom demo or proof-of-concept via sales |
| **[Planet Insights Platform](https://planet.com)** | High-frequency daily satellite monitoring and analytics platform offering analysis-ready planetary variables, change detection, and global Tasking APIs. | $1,100/yr (Insights Flex starter tier) | 30-day free trial (no credit card required) with 3,000 monitoring credits, Planet Sandbox sample data, and Sentinel/Landsat access (non-commercial) |
| **[EarthDaily Analytics](https://earthdaily.com)** | End-to-end Earth observation and AI analytics platform delivering radiometrically calibrated daily multispectral data for agriculture, ESG, and defense intelligence. | Enterprise quote-only (minimum 100 km² AOI for certain push data feeds) | Free open access to EarthPlatform for searching/visualizing open EO datasets and sample imagery; limited API/platform evaluations via sales |
| **[Satellogic](https://satellogic.com)** | Sub-meter resolution Earth observation constellation and cloud analytics platform delivering rapid revisit imagery and automated feature extraction APIs. | $4/km² (archive, min 4 km²); $8/km² (standard area tasking, min 50 km²); $10/km² (POI tasking, min 25 km²) | Free trial account on Aleph platform with archive search/preview (>7 days old) and watermarked sample downloads |
| **[Nearmap](https://nearmap.com)** | High-resolution aerial imagery, oblique photography, 3D reality meshes, and AI-derived property/infrastructure attribute layers for urban and insurance analytics. | ~$4,000–$8,500+/yr (entry-level annual subscription, varies by region and coverage) | No self-serve free tier; temporary free trial/evaluation for a specific AOI available upon request via sales |





## Open-Source GitHub Projects



- **[QGIS](https://github.com)**  

  Premier open-source desktop GIS application for viewing, editing, analyzing, and publishing geospatial vector and raster datasets with an extensive Python plugin ecosystem.



- **[PostGIS](https://github.com)**  

  Industry-standard spatial database extender for PostgreSQL adding support for geographic objects, spatial indexing (GiST/SP-GiST), and hundreds of location SQL functions.



- **[Apache Sedona (GeoSpark)](https://github.com)**  

  Cluster computing framework extending Apache Spark and Flink with distributed spatial SQL, spatial joins, and out-of-core raster/vector analytics at petabyte scale.



- **[GDAL / OGR](https://github.com)**  

  Foundational open-source translator library for raster and vector geospatial data formats, powering virtually every modern GIS and remote sensing pipeline.



- **[GeoPandas](https://github.com)**  

  Open-source Python library extending pandas datatypes to allow spatial operations on geometric types, built on Shapely, Fiona, and PyProj.



- **[Rasterio](https://github.com)**  

  Pythonic interface to GDAL for reading, writing, reprojecting, and analyzing Cloud-Optimized GeoTIFFs (COGs) and multi-band satellite imagery.



- **[deck.gl](https://github.com)**  

  GPU-powered WebGL2/WebGPU data visualization framework built for high-performance rendering of massive geospatial point clouds, trajectories, and 3D layers.



- **[Kepler.gl](https://github.com)**  

  Data-agnostic, high-performance web application built on deck.gl for exploratory spatial data analysis of large-scale geolocation datasets.



- **[MapLibre GL JS](https://github.com)**  

  Community-governed, open-source TypeScript library for rendering interactive, hardware-accelerated vector tile maps in web browsers and mobile apps.



- **[CesiumJS](https://github.com)**  

  Open-source JavaScript library for world-class 3D globes and 2D maps supporting 3D Tiles, terrain streaming, and time-dynamic satellite/sensor visualization.



- **[GeoServer](https://github.com)**  

  Open-source Java server enabling users to share, process, and edit geospatial data using open OGC standards (WMS, WFS, WCS, WMTS).



- **[STAC (SpatioTemporal Asset Catalog) Ecosystem / pgstac](https://github.com)**  

  Open specification and PostgreSQL backend standardizing how Earth observation imagery, SAR data, and geospatial assets are indexed and queried.



- **[OpenDataCube (ODC)](https://github.com)**  

  Open-source geospatial data management and analysis software suite built to index and perform time-series analytics over multi-dimensional satellite archives.



- **[TorchGeo](https://github.com)**  

  PyTorch domain library providing datasets, samplers, transforms, and pre-trained foundation models specifically designed for geospatial and satellite imagery.



- **[Leafmap & SamGeo (OpenGeos)](https://github.com)**  

  Open-source Python packages for interactive geospatial analysis in Jupyter notebooks and zero-shot segmentation of satellite/aerial imagery using Segment Anything.



- **[H3 (Uber Hexagonal Spatial Index)](https://github.com)**  

  Open-source hexagonal hierarchical geospatial indexing system enabling ultra-fast spatial aggregation, movement modeling, and machine learning feature engineering.



- **[DuckDB Spatial](https://github.com)**  

  High-speed in-process analytical SQL extension supporting GeoParquet, spatial joins, and planar geometry processing without heavyweight server overhead.



- **[TiTiler](https://github.com)**  

  Modern, FastAPI-based dynamic tile server engineered to render Cloud-Optimized GeoTIFFs (COGs) and STAC items on the fly.



- **[GRASS GIS](https://github.com)**  

  Powerful open-source GIS engine specializing in raster processing, hydrological modeling, LiDAR point cloud analysis, and spatiotemporal remote sensing.



- **[Orfeo ToolBox (OTB)](https://github.com)**  

  Open-source C++ library and CLI suite built by CNES for high-resolution optical and SAR satellite image processing, orthorectification, and object-based classification.



### Additional Strong Open-Source Options



- **[WhiteboxTools](https://github.com)** for advanced LiDAR, geomorphometric, and hydrological spatial analysis.

- **[PDAL (Point Data Abstraction Library)](https://github.com)** for translating, filtering, and processing massive 3D point cloud datasets.

- **[PMTiles / Tippecanoe](https://github.com)** for serverless, single-file cloud-native vector and raster map tiles stored directly on object storage (S3/GCS).

- **[SNAP (ESA Sentinel Application Platform)](https://github.com)** for Sentinel-1 SAR interferometry, Sentinel-2 multispectral processing, and ocean color analytics.

- Many community **GeoParquet**, **Zarr / Xarray**, and **Sentinel-2 / Landsat STAC** notebooks for scalable cloud-native Earth observation workflows.



**Frameworks for building custom systems**: Combine **PostGIS** or **Apache Sedona** (spatial storage & distributed SQL) with **pgstac + TiTiler** (cloud-native satellite imagery catalog & dynamic tiling), **TorchGeo / SamGeo** (geospatial AI), and **MapLibre GL JS** or **CesiumJS + deck.gl** for a full-stack open-source GEOINT platform.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Geospatial intelligence workflows must comply with satellite imagery licensing terms, national security/export control regulations, and location privacy laws.
