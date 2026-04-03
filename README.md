## 🚌 A Spatial Analysis of Transportation Equity in Rural and Indigenous Communities in Alberta

Transportation access significantly influences the social, economic, and environmental well-being of communities, however, many rural Indigenous populations in Alberta face substantial barriers that limit their mobility and access to essential services such as healthcare and education. This project aims to develop a comprehensive strategy to improve public transportation access for these underserved communities by leveraging GIS. Through the integration of demographic, spatial, and infrastructure data, we will identify key service gaps and propose targeted solutions, including new transit routes and proposed areas for new transportation infrastructure development. Accessibility criteria will focus on public transit availability, proximity to essential services, travel times, and environmental sustainability. The project outcomes include an interactive ArcGIS StoryMap for visualizing findings, along with a comprehensive report detailing the methodology and actionable strategies. By addressing the operational and infrastructural challenges faced by rural and Indigenous communities, this project seeks to foster equity, reduce social isolation, and improve the quality of life for rural and Indigenous populations in Alberta.


This project was completed as part of the **University of Toronto GGR442H5 Capstone Project** in collaboration with *Integrated Travel Research & Development (ITRD)*.

---

## 📌 Objectives

*   Identify **Indigenous and rural communities** with limited access to public transportation
*   Evaluate **walkable access to public transit** (3, 5, 10 minutes)
*   Detect **underserved areas** using service area analysis
*   Determine **environmentally and topographically suitable locations** for new transit infrastructure
*   Provide **actionable recommendations** to support equitable transportation planning

## 🧭 Study Area

- Province: **Alberta, Canada**
- Case Study Cities:
  - **Lethbridge**
  - **Fort McMurray**

These cities were selected due to their proximity to high-density Indigenous communities.


## 📂 Data Sources

The following datasets were utilized for this project's analysis and visualization:

*   **Fort McMurray Transit GTFS:** [Transitland](https://www.transit.land)
*   **Lethbridge Transit GTFS:** [Lethbridge Open Data](https://opendata.lethbridge.ca/documents/e5ce3aa182114d66926d06ba732fb668/about])
*   **Hospital Locations:** [University of Toronto Library](https://utoronto.maps.arcgis.com/home/item.html?id=5cf77acae012484abd92b79ce3ea9dd0)
*   **Alberta Provincial Electoral Boundaries (Indigenous Population Data):** [Univeristy of Lethbridge Library](https://library.ulethbridge.ca/spatial_data/alberta_data)
*   **Alberta Electoral Divisions:** [Alberta Geospatial Portal](https://geospatial.alberta.ca/portal/home/item.html?id=85b227849e194a87994399f51acd2038)
*   **Land-use/Land-cover Classification of Alberta:** [Alberta Geological Survey (AGS)](https://ags.aer.ca/publication/dig-2021-0019)
*   **Alberta Provincial Digital Elevation Model:** [Ablerta Open Data](https://open.alberta.ca)
*   **Alberta Roads:** [Ablerta Open Data](https://open.alberta.ca)
*   **Alberta Railways:** [University of Toronto Library](https://utoronto.maps.arcgis.com)


## 🛠 Methodology

The project utilized ArcGIS Pro for geoprocessing and spatial analysis. The core methodology is divided into two main components: a **Service Area Analysis** to identify current accessibility gaps and a **Suitability Analysis** to propose new infrastructure locations.

### Data Collection & Preparation
We gathered several key datasets for Alberta, Canada:
*   **Demographic Data:** Alberta Provincial Electoral Boundaries and Divisions were spatially joined to determine Indigenous population density.
*   **Public Transit Data:** General Transit Feed Specification (GTFS) data (e.g., `stops.txt`, `routes.txt`, `trips.txt`) for cities including Lethbridge and Fort McMurray.
*   **Geographic Factors:** Land-use/land-cover classification (from Sentinel-2 imagery) and a Digital Elevation Model (DEM) were sourced to assess terrain and land cover suitability.
*   **Essential Services:** Hospital locations were used as key destinations for accessibility analysis.

### Service Area Analysis
This analysis assessed the spatial relationship between existing bus stops/routes and essential services like hospitals.

*   **Tools Used:** GTFS Stops to Feature, GTFS Shapes to Feature, Make Service Area Analysis Layer, Add Locations, and Solve tools in ArcGIS Pro ModelBuilder.
*   **Key Criterion:** Defined walking time cutoffs of **3, 5, and 10 minutes** to bus stops to evaluate pedestrian accessibility.

### Suitability Analysis
To address the identified gaps, a suitability analysis was conducted to determine optimal locations for new transit infrastructure (e.g., bus stops or rail stations).

*   **Criteria Prioritization:**
    *   **Prioritized Land Covers:** Flat, open areas requiring less preparation (e.g., Grassland, Agriculture, Exposed/Barren Land) were prioritized to minimize cost and environmental impact.
    *   **Excluded Land Covers:** Environmentally sensitive areas (e.g., Wetlands, Forests, Bryoids) were excluded due to ecological importance.
    *   **Elevation:** A 25M DEM was used to assess terrain and elevation changes.
*   **Tools Used:** The "Extract by Mask" tool was used in ModelBuilder to narrow down land cover classifications specifically within the Indigenous communities' boundaries.

### Data Visualization
Findings from both analyses were visualized using maps to highlight population density, existing routes, service areas, and suitable development sites.



## 🚀 Key Results & Insights

*  **Service Area Analysis** revealed that while most urban areas had reasonable access to public transportation, nearby Indigenous communities often fell outside walkable accessibility ranges, highlighting gaps in existing service coverage.
<p align="center"> <img width="867" height="669" alt="service area map" src="https://github.com/user-attachments/assets/1da38a25-e00e-4d58-97af-6fe08b13094c" />

*  **Suitability Analysis** identified optimal locations for new transit infrastructure by balancing efficient placement with environmental sustainability criteria.
<p align="center"> <img width="824" height="636" alt="suitable area map" src="https://github.com/user-attachments/assets/94c1dc55-76ed-4262-86d4-1e89320e602e" />
  
*  Automated the entire analysis workflow using **ModelBuilder** in ArcGIS Pro, enhancing efficiency, consistency, and reproducibility for future research.
<p align="center"> <img width="827" height="396" alt="underserved area" src="https://github.com/user-attachments/assets/c5ae76a0-1c0c-4ff4-ace4-1336e479d9c7" />
<p align="center"> <img width="827" height="396" alt="underserved area"<img width="961" height="489" alt="service area" src="https://github.com/user-attachments/assets/87dc4cae-a5e6-4bb1-a8fb-e0cb8d17e13a" /> 
<p align="center"> <img width="817" height="421" alt="suitable area" src="https://github.com/user-attachments/assets/5cb10146-703e-4324-84ac-9dda6479eb88" />



For a detailed exploration of the findings and maps, please refer to the [full report](./Final_Report.pdf).

## 👥 Contributors
- [**Sunggu Park**](https://www.linkedin.com/in/sunggu-park/)
- [**Thadsha Pancharatnam**](https://www.linkedin.com/in/thadshap/)
- [**Vedi Mistry**](https://www.linkedin.com/in/vedi-m-03a06629a/)
- [**Sze Yui Chan**](https://www.linkedin.com/in/sze-yui-chan-6638b8242/)

Supervisor: [**Tingting Zhu**](https://www.geography.utoronto.ca/people/directories/all-faculty/tingting-zhu)

Research Mentor: [**Vern Raincock**](https://www.linkedin.com/in/vern-raincock-54733078/?originalSubdomain=ca)
