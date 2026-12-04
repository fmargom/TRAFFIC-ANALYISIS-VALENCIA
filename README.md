# Valencia Urban Traffic & Air Quality Analysis (2019–2024)

This repository showcases my individual work within the group project **"Air Quality Study in Valencia"** (*BSc in Data Science, Universitat Politècnica de València — UPV, 2024–2025*). While the full team project studied how air pollution relates to weather, building emissions, and green spaces, this repository focuses specifically on my **urban traffic data engineering, exploration, and mobility analysis**.

> 🏆 **Awarded the highest project grade in the entire Data Science graduating cohort: 9.9 / 10.**

---

## 🎯 What This Project Does

Using real-world sensor data from **1,129 electromagnetic traffic loops** across the city of Valencia, this project answers practical urban mobility questions:
- **When and where does Valencia get congested?** (hourly rush-hour peaks, weekday vs. weekend behavior, holiday/summer drops)
- **How can city roads be grouped by traffic behavior?** (segmenting avenues, arterial roads, and residential streets)
- **How does traffic actually affect air pollution?** (combining traffic volume, air-quality stations, and wind direction to see how emissions travel)

The map below shows the spatial distribution of the **1,129 traffic sensors** across Valencia's main avenues and access roads:

<p align="center">
  <img src="images/mapa.png" width="600px" />
</p>

---

## 🧠 What This Project Demonstrates (For Recruiters)

This project highlights my ability to handle **large-scale, messy real-world data** from raw collection to clear, actionable insights:

- **Working with Real, Non-Public Municipal Data:** Requested and processed proprietary 5-minute sensor data provided by **ETRA** and **Valencia City Council**, cleaning and aggregating millions of rows into reliable hourly metrics.
- **Bilingual Data Stack (`Python` + `R`):** Used **Python** (`pandas`, scraping, notebooks) for data collection, cleaning, and coordinate preparation, and **R** (`dplyr`, `ggplot2`, `FactoMineR`, `cluster`) for statistical modeling, dimensionality reduction, and publication-quality visualizations.
- **Unsupervised Learning & Multivariate Analysis:** Applied **PCA** and **K-Means clustering** to uncover hidden mobility patterns and explain how wind direction carries traffic emissions toward specific monitoring stations.
- **Clear Storytelling & Reproducible Reporting:** Documented every stage in self-contained **R Markdown** reports compiled to HTML so stakeholders can inspect charts and conclusions directly.

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" height="42"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" height="42"/>
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" height="42"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" height="42"/>
  <img src="https://img.shields.io/badge/ggplot2-276DC3?style=for-the-badge&logo=r&logoColor=white" height="42"/>
  <img src="https://img.shields.io/badge/dplyr-1A162D?style=for-the-badge&logo=r&logoColor=white" height="42"/>
  <img src="https://img.shields.io/badge/FactoMineR-0099CC?style=for-the-badge&logo=r&logoColor=white" height="42"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" height="42"/>
</p>

---

## 📊 Data Used

The traffic dataset was formally requested from **ETRA** and **Valencia City Council** (not publicly redistributable):
- **Original granularity:** 5-minute intervals
- **Measurement points:** 1,129 electromagnetic traffic loops across Valencia
- **Key variables:** Traffic intensity (vehicles/hour), road occupancy (%), average speed (km/h), sensor reliability, and GPS coordinates (latitude, longitude)

All 5-minute readings were cleaned and aggregated into **hourly datasets** to study city-wide mobility trends and align with hourly air-quality and weather measurements.

---

## 🔍 Analysis Walkthrough

Each stage of the 2023 Valencia traffic study is documented in a compiled R Markdown HTML report:

### 1. Sensor Overview & Spatial Mapping
- Mapped all 1,129 traffic loops across the city, confirming dense coverage along major avenues and city entry/exit corridors.
- Explored distributions and relationships between **intensity, occupancy, average speed, and sensor reliability**.

<p align="center">
  <img src="images/dist1.png" width="48%" />
  <img src="images/dist2.png" width="48%" />
</p>

*Left: Hourly, weekly, and monthly evolution of traffic intensity and occupancy. Right: Relationships between intensity, occupancy, and speed.*

### 2. Hourly Aggregation & Temporal Patterns
- Converted 5-minute sensor logs into **hourly time series**.
- Identified clear mobility cycles:
  - **Daily:** Morning and evening rush-hour peaks (7–8 AM and 6 PM); quietest hours between 10 PM and 6 AM.
  - **Weekly:** Lower volume on weekends, with Friday spikes driven by outbound city travel.
  - **Monthly:** Noticeable drops in April (Easter holidays) and August (summer break).

### 3. Cross-Analysis with Air-Quality Stations
- Selected **4 key study zones** pairing nearby traffic loops with air-quality monitoring stations (*Molí del Sol*, *Pista de Silla*, *Politécnico*, *Av. Francia*).
- Built a unified hourly dataset combining traffic, air pollutants, and **wind direction**.

### 4. Multivariate Relationships (PCA)
- Applied **Principal Component Analysis (PCA)** across traffic and pollution variables to uncover shared patterns.
- Confirmed that traffic peaks align closely with spikes in key pollutants such as **NOx** and **particulate matter (PM)**.

### 5. Joint Clustering of Traffic, Pollution & Wind
- Used **K-Means clustering** to group road segments and hours with similar behavior:
  - **High-traffic / high-pollution clusters**, amplified when wind pushes emissions toward monitoring stations.
  - **Low-activity clusters** (nights and weekends).
  - **Intermediate patterns** on congested urban arteries.
- **Notable finding:** At the *Politécnico* station, westerly and southwesterly winds carry emissions directly from major nearby avenues toward the sensor.

<p align="center">
  <img src="images/vias.png" width="48%" />
  <img src="images/clust.png" width="48%" />
</p>

*Left: Map of traffic sensors colored by road type. Right: Cluster diagram grouping roads with similar traffic behavior.*

---

## 📁 Repository Structure

- **`R-markdowns (html)/`** — Compiled HTML reports ready to view with all charts and conclusions:
  - `Resumen_Mapa.html` — Initial mapping and overview of the 1,129 traffic sensors
  - `A_horario.html` — Hourly aggregation and daily/weekly/monthly patterns
  - `Distribuciones.html` — Variable distributions (intensity, occupancy, speed)
  - `Clust_Vias.html` — Road segmentation via clustering
  - `Cruce_con.html` — Merging traffic with nearby pollution and wind stations
  - `Relaciones_con.html` — PCA and correlations between traffic and pollutants
  - `Agrupaciones_con.html` — Joint clustering of traffic, pollution, and wind
- **`R-markdowns (raw)/`** — Original `.Rmd` source files with full code and intermediate steps.
- **`scrappers/`** — Python scripts and notebooks for scraping external weather and environmental data.
- **`notebooks/`** — Python notebooks used for data cleaning, optimization, coordinate generation, and dataset preparation.

---

## 👤 Author

**Fernando Martínez Gómez** — [GitHub](https://github.com/fmargom) · [LinkedIn](https://www.linkedin.com/in/fmargom/) · [Email](mailto:fermago2005@gmail.com)
