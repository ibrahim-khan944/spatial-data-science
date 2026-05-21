# Applied Spatial Data Science Portfolio

Welcome to my 4-month intensive portfolio repository. This space tracks my daily execution, code outputs, and major projects of applied spatial data science.

## 👤 About Me
* **Role:** Student / Aspiring Spatial Data Scientist
* **Focus:** Python, Pandas, GIS (QGIS, GeoPandas), Web GIS, and Remote Sensing
* **Goal:** Building production-ready skills for industry internships and international research opportunities.

---

## 🛠 Tech Stack
* **Languages:** Python (Pandas, GeoPandas, Matplotlib)
* **GIS & Remote Sensing:** QGIS, Raster Analysis
* **Web GIS:** Leaflet.js, Flask, HTML/CSS

---

## 📈 4-Month Roadmap Tracker

### 🟢 Month 1: Foundations (Python & Data)



### 🟢 Month 1: Foundations (Python & Data)
* [x] [Week 1: Python Core](./month-01-foundations/week-01-python/) → Basic logic, loops, and data structures.
* [x] [Week 2: Pandas Data Thinking](./month-01-foundations/week-02-pandas/) → Data manipulation using the worldcities dataset. ([Read Week 2 Reflection](./month-1-foundations/week-2-pandas/week2_reflection.md))
* [ ] **Week 3: Visualization & Cleaning** → Exploratory data analysis and charts.
* [ ] **Week 4: GIS Foundations** → Coordinate reference systems (CRS), styling, and map layout in QGIS.

### 🟢 Month 2: Spatial Python & Project 1
* [ ] **Week 5: GeoPandas** → Spatial geometries and vector data handling.
* [ ] **Week 6: Spatial Analysis** → Buffering, intersections, and proximity metrics.
* [ ] **Week 7: Spatial Statistics** → Data distribution and spatial patterns.
* [ ] **Project 1: Emergency Coverage System** → *[Link to project folder when complete]*

### 🟢 Month 3: Web GIS & Project 2
* [ ] **Week 9: Frontend Mapping** → Leaflet.js, markers, and GeoJSON layers.
* [ ] **Week 10: Backend Development** → Building APIs with Flask.
* [ ] **Week 11: System Integration** → Connecting Flask backend to interactive frontend maps.
* [ ] **Project 2: Live Web GIS Application** → *[Link to project folder when complete]*

### 🟢 Month 4: Remote Sensing & Project 3
* [ ] **Week 13: Raster & NDVI** → Satellite imagery analysis and vegetation index computation.
* [ ] **Week 14: Change Detection** → Multi-temporal environmental analysis.
* [ ] **Project 3: Environmental Monitoring System** → *[Link to project folder when complete]*

---

## 💼 Core Projects Portfolio

### 1. Emergency Coverage System (Month 2)
* **Objective:** Optimize allocation of emergency services using network and spatial proximity analysis.
* **Tools:** GeoPandas, QGIS, Shapely.
* **Status:** Upcoming.

### 2. Live Web GIS Application (Month 3)
* **Objective:** Interactive web map rendering real-time or localized spatial parameters.
* **Tools:** Leaflet.js, Flask, Python.
* **Status:** Upcoming.

### 3. Environmental Monitoring System (Month 4)
* **Objective:** Assess environmental degradation or land cover change over time using satellite imagery.
* **Tools:** Rasterio, Earth observation datasets.
* **Status:** Upcoming.






# Applied Spatial Data Science Portfolio

A structured, 4-month execution-level roadmap designed to build production-ready skills in Spatial Data Science, GIS development, and Remote Sensing. 

## 🧭 Portfolio Objective
* **Goal:** Bridge the gap between computational data science (Python, Pandas) and Geospatial analytics (GeoPandas, QGIS, Web GIS, Remote Sensing).
* **Execution Rule:** Learn → Practice → Output → Document daily.

---

## 📅 Roadmap Overview & Progress Tracking

| Phase | Core Focus | Status |
| :--- | :--- | :--- |
| **Month 1** | Python & Data Foundations | 🟡 In Progress (Week 3) |
| **Month 2** | Spatial Python & Analysis | 🔴 Upcoming |
| **Month 3** | Web GIS & Application Development | 🔴 Upcoming |
| **Month 4** | Remote Sensing & Career Execution | 🔴 Upcoming |

---

## 🟢 Month 1: Python & Data Foundations

### 🔹 Week 1: Python (Computational Thinking)
Foundational programming concepts focused on logic flow, data structures, and functional programming.
* **Day 1:** Variables & Expressions (`variables.py`)
* **Day 2:** Strings, Lists, & User Inputs (`lists.py`)
* **Day 3:** Loops and Iterative Control (`loops.py`)
* **Day 4:** Conditionals and Decision Logic (`conditions.py`)
* **Day 5:** Modular Programming with Functions (`functions.py`)
* **Day 6:** Integrated Basics Script (`mini_project.py`)

### 🔹 Week 2: Pandas (Data Manipulation & Urban Analysis)
Advanced manipulation of structured tabular data using a global cities population dataset. 
*📄 [Detailed Week 2 Reflection & Command Log](./month-1-foundations/week-2-pandas/week2_reflection.md)*

* **Day 1: CSV + DataFrame Basics**
  * Loaded world cities data via `read_csv()`, handled row/column data clipping using `set_option()`, and audited dimensional boundaries with `shape`.
* **Day 2: Filtering + Conditions**
  * Extracted categorical rows using complex logical masks (`&`, `|`, `~`), `isin()`, and regex-based text parsing via `str.contains()`. Shifted indexing frames using `set_index()`.
* **Day 3: Sorting + Operational Math**
  * Enforced type casting via `pd.to_numeric(errors="coerce")`, stripped empty records with `dropna()`, handled value tallies via `value_counts()`, and built custom horizontal distribution charts (`plt.barh()`).
* **Day 4: Grouping & Aggregations**
  * Segmented global datasets into country-level profiles using `groupby()`. Applied multi-feature statistical summaries (`count`, `mean`, `median`, `max`) natively using the `agg()` pipeline.
* **Day 5: Data Quality Audit & Cleaning**
  * Mapped and handled missingness using `isna().sum()` vectorized over dataset scale lengths. Imputed target numeric metrics using median baselines and stripped system duplicates using `drop_duplicates()`.
* **Day 6: Mini Project: Population & Urban Isolation Analysis**
  * Executed an optimized sub-national scale analysis of Pakistan's provincial city distribution. Isolated peak index metrics using `idxmax()` and engineered a custom urban dominance metric to rank spatial agglomerations.

### 🔹 Week 3: Visualization & Core Cleaning
* **Status:** 🟡 Current Focus
* **Objectives:** Matplotlib data visualization and operational pipelines.

### 🔹 Week 4: GIS Foundations (QGIS)
* **Status:** 🔴 Upcoming
* **Objectives:** Vector layers, CRS translation, map layouts, and cartographic design.

---

## 🟡 Month 2: Spatial Python (Geospatial Core)
* **Week 5:** GeoPandas (Vector processing, shapefile/GeoJSON integration, coordinate handling)
* **Week 6:** Spatial Analysis (Buffers, spatial joins, intersection overlays)
* **Week 7:** Spatial Statistics (Distributions, clustering, spatial patterns)
* **💼 Project 1: Emergency Coverage System** (Comprehensive technical write-up upcoming)

---

## 🔴 Month 3: Web GIS (Full-Stack Mapping)
* **Week 9:** Frontend Maps (Leaflet.js engine, GeoJSON layer mapping)
* **Week 10:** Backend APIs (Flask server routing, spatial endpoint streaming)
* **Week 11:** Integration Lab (Asynchronous fetch pipelines)
* **💼 Project 2: Live Web GIS Application**

---

## 🔴 Month 4: Remote Sensing & Earth Observation
* **Week 13:** Raster Math & NDVI Profiles (Satellite data analysis, band arithmetic via Rasterio)
* **Week 14:** Spatial Change Detection Pipelines
* **💼 Project 3: Environmental Monitoring System**

---
*This repository serves as a live, verified portfolio for career and academic verification.*