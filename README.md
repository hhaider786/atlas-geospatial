# ATLAS — A Geospatial Data Service for Visualization and Transactional Operations

**Bachelor's Final Year Project** | Information Technology University, Lahore | 2022–2023

**Accepted by the Punjab Information Technology Board (PITB) for national-level deployment.**

> **Code availability:** Source code is under NDA with PITB. This repo documents the full system architecture, engineering decisions, and outcomes — giving readers a complete picture of what was built and why.

---

## Overview

ATLAS is a full-stack geospatial data platform built to solve a real infrastructure problem at PITB: the organisation relied on expensive Google Maps APIs for geospatial visualisation, and lacked a standardised, scalable approach for managing spatial data across multiple government projects.

ATLAS provides a web-based interface for geospatial data visualisation and transactional operations, built entirely on open-source tooling with no per-API-call cost.

---

## The Problem

- PITB relied on Google Maps APIs — expensive when deployed across multiple projects
- Existing open-source GIS servers (MapServer, GeoServer) did not natively support NoSQL databases
- No standardised central data repository — each project required a new database and pipeline from scratch
- GIS-based projects in Pakistan lacked flexible schema support, limiting adaptability to varying spatial data structures

---

## Architecture

```
Client (React + OpenLayers / Leaflet)
        │
        ▼
Backbone Server (Node.js)
        │
   ┌────┴────┐
   ▼         ▼
GeoServer   Custom WFS-T Service
(WFS/WMS/  (Parser → Adapter → Serializer)
 WCS)           │
        ┌───────┴───────┐
        ▼               ▼
  PostgreSQL/        MongoDB
  PostGIS           (Working layers
  (Master data      per project,
  repository)       flexible schema)
```

### Three-Layer Architecture

| Layer | Component | Role |
|---|---|---|
| **Client** | React + OpenLayers / Leaflet | Interactive map rendering, geospatial UI |
| **Service** | GeoServer (WFS/WMS/WCS) | Standard OGC map service delivery |
| **Data** | PostgreSQL/PostGIS + MongoDB | Master repository + flexible project layers |

### Custom WFS-T Implementation

GeoServer does not natively support WFS-Transactional operations against NoSQL databases. ATLAS includes a custom WFS-T service built in Node.js:

- **Parser:** Converts incoming XML/GML feature requests to a dictionary-like JavaScript structure using a push-parse-pop stack algorithm (adapted from the OpenLayers API pattern)
- **Adapter:** Translates parsed feature data into MongoDB operations
- **Serializer:** Returns OGC-compliant GML/XML responses

This WFS-T implementation is the first of its kind to support MongoDB as a backend for GeoServer, making it a standalone module that can be integrated into other mapping tools.

### Dual-Database Strategy

| Database | Role | Why |
|---|---|---|
| **PostgreSQL + PostGIS** | Master geospatial data warehouse | 1000+ spatial functions, data integrity, admin control |
| **MongoDB** | Per-project working layers | Flexible schema, horizontal scalability, 10× query performance on geospatial aggregations |

The system copies layers from PostgreSQL to MongoDB per project workspace, giving each project a flexible, isolated working environment while preserving the master data.

---

## Performance

Benchmarked against findings from *Agarwal & Rajan (2017), FOSS4G Conference*:

- MongoDB performed **~10× faster** than PostgreSQL on geospatial aggregation queries at scale
- MongoDB Index outperformed PostGIS Index on both vegetarian-area and distinct-cuisine queries across 5–298 restaurant datasets

This validated the dual-database approach for high-volume national geospatial workloads.

---

## Tech Stack

| Category | Technology |
|---|---|
| **Frontend** | React, OpenLayers, Leaflet, GeoJSON |
| **Backend** | Node.js (custom WFS-T service) |
| **GIS Server** | GeoServer (WFS, WMS, WCS, OGC standard) |
| **Databases** | PostgreSQL, PostGIS, MongoDB |
| **Data Formats** | GeoJSON, KML, TIFF, Shapefiles, GML/XML |
| **Architecture** | Three-layer (Client / GeoServer / Data), custom WFS-T |

---

## Outcome

- **Accepted by PITB** for national-level deployment in Pakistan
- Eliminated dependency on paid Google Maps APIs for geospatial visualisation
- Delivered a scalable, open-source platform supporting data scientists, researchers, and government decision-makers
- 4% similarity index (Turnitin) — original research

---

## Team

| Member | Student ID |
|---|---|
| **Muhammad Haider Mustafa** (Team Lead) | BSCS19032 |
| Muhammad Ali | BSCS19062 |
| Ahmed Sheraz | BSCS19049 |
| Ali Ahmed | BSCS19043 |

**Supervisor:** Ms. Momina Azam, ITU Lahore
**Committee:** Dr. Muhammad Adnan Siddique, Ms. Maria Zubair

---

## Note on Code Availability

**Source code is not publicly available.** A non-disclosure agreement (NDA) was signed with the Punjab Information Technology Board (PITB) as part of the national deployment acceptance. The full codebase resides on a machine in Pakistan and is subject to PITB's IP terms.

This is intentional — not incomplete work. The architecture document above covers the system design, engineering decisions, and outcomes in sufficient detail to evaluate the depth and complexity of the project. The custom WFS-T service, dual-database architecture, and performance benchmarks represent the substantive technical contributions.

If you are a recruiter or engineer reviewing this project and want to discuss the implementation further, please reach out directly.

---

## Skills Demonstrated

- Full-stack geospatial web engineering
- Custom OGC protocol implementation (WFS-T)
- Dual-database architecture design (SQL + NoSQL)
- Open-source GIS tooling (GeoServer, PostGIS)
- React frontend with interactive map rendering (OpenLayers, Leaflet)
- Node.js backend service development
- Spatial data pipeline design
- Performance benchmarking and database selection under real-world constraints
