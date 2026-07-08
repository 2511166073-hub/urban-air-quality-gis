# 🌍 Urban Air Quality GIS Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![PostGIS](https://img.shields.io/badge/PostGIS-Enabled-green.svg)](https://postgis.net/)

> A comprehensive Full-Stack GIS solution for real-time monitoring, analysis, and visualization of urban air quality data. Built with modern open-source technologies.

## 🚀 Features
- **Data Ingestion:** Automated ETL pipelines fetching data from OpenAQ API and local sensors.
- **Spatial Database:** Robust storage and querying using **PostgreSQL** with **PostGIS** extension.
- **Backend API:** High-performance RESTful API built with **FastAPI** and **GeoAlchemy2**.
- **Frontend Dashboard:** Interactive web map using **React** and **MapLibre GL/Leaflet**.
- **Real-time Processing:** Near-real-time data updates via **Redis** pub/sub or **Airflow** scheduling.
- **Containerization:** Fully dockerized environment for easy deployment.

## 🏗️ Architecture
*(Sẽ cập nhật sơ đồ kiến trúc tại đây sau khi hoàn thành GĐ2)*

## 🛠️ Tech Stack
| Category | Technologies |
| :--- | :--- |
| **Language** | Python 3.10+, JavaScript (ES6+) |
| **GIS Core** | GeoPandas, Shapely, PostGIS, QGIS |
| **Backend** | FastAPI, Uvicorn, SQLAlchemy, GeoAlchemy2 |
| **Frontend** | React, MapLibre GL / Leaflet, Chart.js |
| **Database** | PostgreSQL, Redis (Caching/PubSub) |
| **DevOps** | Docker, Docker Compose, GitHub Actions, AWS (EC2/RDS/S3) |
| **ETL & Orchestration** | Apache Airflow, Great Expectations |

## 📂 Project Structure
```bash
urban-air-quality-gis/
├── data/                  # Raw and processed spatial data
│   ├── raw/               # Original CSV/JSON from APIs
│   └── processed/         # Cleaned GeoJSON/GPKG files
├── src/                   # Source code
│   ├── etl/               # ETL scripts (Extract, Transform, Load)
│   ├── api/               # FastAPI backend application
│   └── frontend/          # React dashboard application
├── notebooks/             # Jupyter notebooks for exploration & analysis
├── docs/                  # Documentation and architecture diagrams
├── tests/                 # Unit and integration tests
├── docker-compose.yml     # Multi-container setup
├── requirements.txt       # Python dependencies
└── README.md              # Project overview
