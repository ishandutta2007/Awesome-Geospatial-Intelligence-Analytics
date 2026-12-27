<div align="center">

![Awesome Geospatial Intelligence & Analytics Banner](assets/banner.svg)

# 🌍 Awesome Geospatial Intelligence & Analytics

**Curated List of GEOINT SaaS Platforms, Satellite Imagery Analysis, Spatial Data Science & Open-Source GIS Projects**  
*Focused on Earth Observation (EO), Remote Sensing, Spatial SQL, GeoAI, Location Intelligence & Cloud-Native Geospatial (STAC, COG, GeoParquet)*  

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Geospatial-Intelligence-Analytics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Geospatial-Intelligence-Analytics?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Geospatial-Intelligence-Analytics/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Geospatial-Intelligence-Analytics?style=flat-square&color=blue" alt="GitHub Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Geospatial-Intelligence-Analytics/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Last updated: December 2026**

</div>

This repository tracks notable **SaaS platforms** and **open-source GitHub projects** for **Geospatial Intelligence & Analytics (GEOINT)**. These tools process multi-spectral and SAR satellite imagery, analyze massive vector and raster datasets, run spatial machine learning (GeoAI) models, monitor global supply chains and environmental changes, and render interactive 3D/2D geospatial visualizations.

**Open-source emphasis**: This list highlights major active projects for self-hosted GIS, cloud-native raster/vector processing (**STAC**, **COG**, **GeoParquet**), spatial SQL databases, and satellite computer vision — ideal for GEOINT analysts, remote sensing scientists, urban planners, and developers building transparent, vendor-lock-in-free geospatial pipelines.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🛰️ SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Geospatial Intelligence (GEOINT)** market is valued at **$26.4B–$35.7B in 2026** (within a broader **Geospatial Analytics** market exceeding **$108B+**, growing at ~12–13% CAGR). The sector exhibits **moderate concentration at the top**—anchored by established GIS and defense-analytics leaders like Esri, Palantir, Hexagon, and Trimble—while remaining **moderately fragmented** across specialized cloud-native spatial data platforms, satellite constellations, and emerging GeoAI startups.

---

## 🛰️ SaaS / Hosted Platforms

*Sorted by Company Size (Valuation / Annual Revenue, descending).*

| Platform | Description | Company Size (Valuation / Revenue) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Foundry / Gotham Geospatial](https://palantir.com)** | Enterprise operational intelligence platform fusing multi-source satellite imagery, AIS/ADS-B telemetry, and vector maps for defense, supply chain, and crisis response analytics. | ~$350B–$420B+ market cap; ~$4.48B FY25 revenue (guided ~$8.15B FY26) | ~$10,000+ (scoped enterprise pilot; full production contracts $100,000s+/yr) | No public free tier; time-bound 1–3 month enterprise pilot licenses available by sales approval |
| **[Esri ArcGIS Online & Enterprise](https://esri.com)** | Industry-standard cloud and enterprise GIS suite for spatial analytics, 3D mapping, remote sensing workflows, and enterprise location intelligence. | ~$1.3B–$1.5B+ est. annual revenue (Private, multi-billion EV) | Annual subscription based on User Types (e.g., Creator, Professional; quote-based) | 21-day free trial (with 30-day grace period post-trial to upgrade and keep maps/data) |
| **[Mapbox](https://mapbox.com)** | Developer-centric location data and mapping platform providing vector tiles, global geocoding, navigation SDKs, and high-performance spatial rendering. | Unicorn valuation ($1B+); tens of millions+ ARR (Private) | $5.00 / 1,000 web map loads; $0.75 / 1,000 geocoding requests; $2.00 / 1,000 routing requests | Free forever up to 50,000 web map loads/mo, 25,000 mobile MAUs/mo, 100,000 geocoding/routing requests/mo, 50,000 static images/mo (credit card required) |
| **[Nearmap](https://nearmap.com)** | High-resolution aerial imagery, oblique photography, 3D reality meshes, and AI-derived property/infrastructure attribute layers for urban and insurance analytics. | ~$250M–$300M+ est. annual revenue (PE-backed by Thoma Bravo) | ~$4,000–$8,500+/yr (entry-level annual subscription, varies by region and coverage) | No self-serve free tier; temporary free trial/evaluation for a specific AOI available upon request via sales |
| **[Planet Insights Platform](https://planet.com)** | High-frequency daily satellite monitoring and analytics platform offering analysis-ready planetary variables, change detection, and global Tasking APIs. | ~$210M–$280M FY26 revenue (guided ~$430M–$435M FY27; Public, NYSE: PL) | $1,100/yr (Insights Flex starter tier) | 30-day free trial (no credit card required) with 3,000 monitoring credits, Planet Sandbox sample data, and Sentinel/Landsat access (non-commercial) |
| **[Descartes Labs (EarthDaily)](https://descarteslabs.com)** | Cloud-scale planetary data refinery and machine learning platform built to ingest, calibrate, and model petabytes of multi-sensor Earth observation data. | ~$200M–$220M historical valuation; ~$12M–$17M est. revenue (Acquired by EarthDaily) | ~$25,000–$100,000+/yr (custom enterprise contracts based on compute, seats, and data) | No self-serve free tier or trial; custom demo or proof-of-concept via sales |
| **[CARTO](https://carto.com)** | Cloud-native location intelligence platform built directly on modern data warehouses (BigQuery, Snowflake, Databricks) for spatial SQL analytics and large-scale map visualization. | ~$130M–$190M est. valuation; ~$27M–$29M est. ARR (Private) | $0 (developer/evaluation) or custom Enterprise tiers (Small, Medium, Strategic) | 30-day free trial for cloud-native spatial analytics and workspace features |
| **[EarthDaily Analytics](https://earthdaily.com)** | End-to-end Earth observation and AI analytics platform delivering radiometrically calibrated daily multispectral data for agriculture, ESG, and defense intelligence. | $60M+ primary funding; multi-million B2B revenue (Private, Antarctica Capital) | Enterprise quote-only (minimum 100 km² AOI for certain push data feeds) | Free open access to EarthPlatform for searching/visualizing open EO datasets and sample imagery; limited API/platform evaluations via sales |
| **[Satellogic](https://satellogic.com)** | Sub-meter resolution Earth observation constellation and cloud analytics platform delivering rapid revisit imagery and automated feature extraction APIs. | ~$40M–$50M+ market cap; ~$17.7M FY25 revenue (~$40M+ 2026 run-rate; Public, NASDAQ: SATL) | $4/km² (archive, min 4 km²); $8/km² (standard area tasking, min 50 km²); $10/km² (POI tasking, min 25 km²) | Free trial account on Aleph platform with archive search/preview (>7 days old) and watermarked sample downloads |
| **[Orbital Insight (Privateer)](https://orbitalinsight.com)** | Geospatial analytics platform combining computer vision, SAR/optical satellite imagery, and anonymized mobile/AIS geolocation data to track global economic activity. | ~$19M est. Privateer revenue ($73M funding; Orbital Insight acquired by Privateer) | Enterprise quote-only (no public rate card; folded into Privateer Elements/Wayfinder) | No self-serve free tier or trial; custom demo or proof-of-concept via enterprise sales |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Leaflet](https://github.com/Leaflet/Leaflet)** <a href="https://github.com/Leaflet/Leaflet/stargazers"><img src="https://img.shields.io/github/stars/Leaflet/Leaflet?style=social&color=white" alt="GitHub_Stars"/></a>  
  Lightweight, mobile-friendly open-source JavaScript library for interactive 2D web maps with a vast plugin ecosystem.

- **[CesiumJS](https://github.com/CesiumGS/cesium)** <a href="https://github.com/CesiumGS/cesium/stargazers"><img src="https://img.shields.io/github/stars/CesiumGS/cesium?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source JavaScript library for world-class 3D globes and 2D maps supporting 3D Tiles, terrain streaming, and time-dynamic satellite/sensor visualization.

- **[QGIS](https://github.com/qgis/QGIS)** <a href="https://github.com/qgis/QGIS/stargazers"><img src="https://img.shields.io/github/stars/qgis/QGIS?style=social&color=white" alt="GitHub_Stars"/></a>  
  Premier open-source desktop GIS application for viewing, editing, analyzing, and publishing geospatial vector and raster datasets with an extensive Python plugin ecosystem.

- **[deck.gl](https://github.com/visgl/deck.gl)** <a href="https://github.com/visgl/deck.gl/stargazers"><img src="https://img.shields.io/github/stars/visgl/deck.gl?style=social&color=white" alt="GitHub_Stars"/></a>  
  GPU-powered WebGL2/WebGPU data visualization framework built for high-performance rendering of massive geospatial point clouds, trajectories, and 3D layers.

- **[OpenLayers](https://github.com/openlayers/openlayers)** <a href="https://github.com/openlayers/openlayers/stargazers"><img src="https://img.shields.io/github/stars/openlayers/openlayers?style=social&color=white" alt="GitHub_Stars"/></a>  
  High-performance, feature-packed JavaScript library for displaying map data in web browsers across OGC standards, vector tiles, and raster layers.

- **[MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js)** <a href="https://github.com/maplibre/maplibre-gl-js/stargazers"><img src="https://img.shields.io/github/stars/maplibre/maplibre-gl-js?style=social&color=white" alt="GitHub_Stars"/></a>  
  Community-governed, open-source TypeScript library for rendering interactive, hardware-accelerated vector tile maps in web browsers and mobile apps.

- **[Kepler.gl](https://github.com/keplergl/kepler.gl)** <a href="https://github.com/keplergl/kepler.gl/stargazers"><img src="https://img.shields.io/github/stars/keplergl/kepler.gl?style=social&color=white" alt="GitHub_Stars"/></a>  
  Data-agnostic, high-performance web application built on deck.gl for exploratory spatial data analysis of large-scale geolocation datasets.

- **[Turf.js](https://github.com/Turfjs/turf)** <a href="https://github.com/Turfjs/turf/stargazers"><img src="https://img.shields.io/github/stars/Turfjs/turf?style=social&color=white" alt="GitHub_Stars"/></a>  
  Modular geospatial analysis engine written in JavaScript/TypeScript for advanced spatial operations, buffering, intersections, and GeoJSON processing.

- **[GDAL / OGR](https://github.com/OSGeo/gdal)** <a href="https://github.com/OSGeo/gdal/stargazers"><img src="https://img.shields.io/github/stars/OSGeo/gdal?style=social&color=white" alt="GitHub_Stars"/></a>  
  Foundational open-source translator library for raster and vector geospatial data formats, powering virtually every modern GIS and remote sensing pipeline.

- **[GeoPandas](https://github.com/geopandas/geopandas)** <a href="https://github.com/geopandas/geopandas/stargazers"><img src="https://img.shields.io/github/stars/geopandas/geopandas?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source Python library extending pandas datatypes to allow spatial operations on geometric types, built on Shapely, Fiona, and PyProj.

- **[GeoServer](https://github.com/geoserver/geoserver)** <a href="https://github.com/geoserver/geoserver/stargazers"><img src="https://img.shields.io/github/stars/geoserver/geoserver?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source Java server enabling users to share, process, and edit geospatial data using open OGC standards (WMS, WFS, WCS, WMTS).

- **[TorchGeo](https://github.com/microsoft/torchgeo)** <a href="https://github.com/microsoft/torchgeo/stargazers"><img src="https://img.shields.io/github/stars/microsoft/torchgeo?style=social&color=white" alt="GitHub_Stars"/></a>  
  PyTorch domain library providing datasets, samplers, transforms, and pre-trained foundation models specifically designed for geospatial and satellite imagery.

- **[SamGeo (Segment Geospatial)](https://github.com/opengeos/segment-geospatial)** <a href="https://github.com/opengeos/segment-geospatial/stargazers"><img src="https://img.shields.io/github/stars/opengeos/segment-geospatial?style=social&color=white" alt="GitHub_Stars"/></a>  
  Python package for segmenting geospatial data and satellite imagery with Meta's Segment Anything Model (SAM) and foundation vision models.

- **[Leafmap](https://github.com/opengeos/leafmap)** <a href="https://github.com/opengeos/leafmap/stargazers"><img src="https://img.shields.io/github/stars/opengeos/leafmap?style=social&color=white" alt="GitHub_Stars"/></a>  
  Python package for interactive geospatial analysis and mapping in Jupyter environments with minimal coding.

- **[Rasterio](https://github.com/rasterio/rasterio)** <a href="https://github.com/rasterio/rasterio/stargazers"><img src="https://img.shields.io/github/stars/rasterio/rasterio?style=social&color=white" alt="GitHub_Stars"/></a>  
  Pythonic interface to GDAL for reading, writing, reprojecting, and analyzing Cloud-Optimized GeoTIFFs (COGs) and multi-band satellite imagery.

- **[Apache Sedona (GeoSpark)](https://github.com/apache/sedona)** <a href="https://github.com/apache/sedona/stargazers"><img src="https://img.shields.io/github/stars/apache/sedona?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cluster computing framework extending Apache Spark and Flink with distributed spatial SQL, spatial joins, and out-of-core raster/vector analytics at petabyte scale.

- **[PostGIS](https://github.com/postgis/postgis)** <a href="https://github.com/postgis/postgis/stargazers"><img src="https://img.shields.io/github/stars/postgis/postgis?style=social&color=white" alt="GitHub_Stars"/></a>  
  Industry-standard spatial database extender for PostgreSQL adding support for geographic objects, spatial indexing (GiST/SP-GiST), and hundreds of location SQL functions.

- **[PROJ](https://github.com/OSGeo/proj.4)** <a href="https://github.com/OSGeo/proj.4/stargazers"><img src="https://img.shields.io/github/stars/OSGeo/proj.4?style=social&color=white" alt="GitHub_Stars"/></a>  
  Generic coordinate transformation software that transforms geospatial coordinates from one coordinate reference system (CRS) to another.

- **[TiTiler](https://github.com/developmentseed/titiler)** <a href="https://github.com/developmentseed/titiler/stargazers"><img src="https://img.shields.io/github/stars/developmentseed/titiler?style=social&color=white" alt="GitHub_Stars"/></a>  
  Modern, lightweight dynamic tile server built on FastAPI and Rasterio/GDAL for Cloud-Optimized GeoTIFFs (COGs), STAC items, and mosaicJSONs.

- **[GRASS GIS](https://github.com/OSGeo/grass)** <a href="https://github.com/OSGeo/grass/stargazers"><img src="https://img.shields.io/github/stars/OSGeo/grass?style=social&color=white" alt="GitHub_Stars"/></a>  
  Powerful open-source GIS suite for geospatial data management, image processing, spatial modeling, and terrain/hydrological analysis.

- **[DuckDB Spatial](https://github.com/duckdb/duckdb-spatial)** <a href="https://github.com/duckdb/duckdb-spatial/stargazers"><img src="https://img.shields.io/github/stars/duckdb/duckdb-spatial?style=social&color=white" alt="GitHub_Stars"/></a>  
  Geospatial extension for DuckDB enabling blazing-fast in-process spatial SQL analytics over GeoParquet, Shapefiles, and FlatGeobuf.

- **[OpenDataCube (ODC)](https://github.com/opendatacube/datacube-core)** <a href="https://github.com/opendatacube/datacube-core/stargazers"><img src="https://img.shields.io/github/stars/opendatacube/datacube-core?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source geospatial data management and analysis software suite built to index and perform time-series analytics over multi-dimensional satellite archives.

- **[pgstac](https://github.com/stac-utils/pgstac)** <a href="https://github.com/stac-utils/pgstac/stargazers"><img src="https://img.shields.io/github/stars/stac-utils/pgstac?style=social&color=white" alt="GitHub_Stars"/></a>  
  PostgreSQL schema and functions implementing the SpatioTemporal Asset Catalog (STAC) specification for indexing and querying Earth observation imagery.

> 💡 **Frameworks for building custom systems**: Combine **PostGIS**, **DuckDB Spatial**, or **Apache Sedona** (spatial storage & distributed SQL) with **pgstac + TiTiler** (cloud-native satellite imagery catalog & dynamic tiling), **TorchGeo / SamGeo** (geospatial AI), and **MapLibre GL JS** or **CesiumJS + deck.gl** for a full-stack open-source GEOINT platform.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a Pull Request with a short explanation.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Geospatial-Intelligence-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Geospatial-Intelligence-Analytics&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Geospatial Intelligence & Analytics**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new GEOINT tools
- 📢 **Sharing** it with your geospatial & remote sensing community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Geospatial intelligence workflows must comply with satellite imagery licensing terms, national security/export control regulations, and location privacy laws.
