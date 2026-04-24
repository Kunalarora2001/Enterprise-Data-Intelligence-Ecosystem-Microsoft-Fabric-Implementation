# Enterprise-Data-Intelligence-Ecosystem-Microsoft-Fabric-Implementation
This project demonstrates an enterprise-grade data intelligence ecosystem built on Microsoft Fabric using a Medallion Architecture to automate the journey from raw data to actionable executive insights.

The primary objective was to solve the common business challenge of "Data Lag"—the delay between a real-world event and its appearance on a business dashboard. By leveraging **PySpark**, **Data Factory Orchestration**, and **Direct Lake** technology, I have achieved a near-zero latency path to insight.

## Architecture: The Medallion Framework
I implemented a three-tier logical separation to ensure the data is audit-ready and scalable:

* **Bronze (Raw):** Captures source API data in its native JSON format. Preserves the "Single Source of Truth."
* **Silver (Validated):** High-performance Delta tables where data is cleansed, schemas are enforced, and technical metadata is normalised.
* **Gold (Enriched):** The curated intelligence layer, enriched with spatial transformations and significance classification for C-suite decision-making.

## Technical Deep Dive

### 1. Automated Ingestion (Bronze Layer)
* **Tooling:** PySpark / REST API
* **Logic:** Developed a modular ingestion engine that handles REST API calls dynamically. 
* **Impact:** By implementing **Incremental Loading** via dynamic parameterisation, the system only fetches new records, significantly reducing compute costs and preventing data duplication in OneLake.

### 2. Transformation & Cleansing (Silver Layer)
* **Tooling:** Spark SQL / Spark 3.4
* **Logic:** Normalised "Unix Millisecond" timestamps into standard UTC Business Timestamps.
* **Impact:** Standardised data formats to foster a **Self-Service Analytics** culture, allowing analysts to query data immediately using standard SQL date filters without further manipulation.

### 3. Spatial Intelligence (Gold Layer)
* **Tooling:** Custom Fabric Environments / Python UDFs
* **Logic:** Configured a custom runtime to support the `reverse_geocoder` library. Built a **User Defined Function (UDF)** to map raw GPS coordinates to specific Country Codes.
* **Impact:** Transformed technical coordinates into geographic intelligence, enabling localized alerting and significance classification (Low/Moderate/High).

### 4. Orchestration & Visibility
* **Orchestration:** Built a **Data Factory Pipeline** using dynamic expressions (`@formatDateTime`) to automate daily "look-back" ingestion. The system is entirely self-sufficient and resilient.
* **BI Delivery:** Utilised **Power BI Direct Lake mode**. This technical breakthrough allows the dashboard to read directly from OneLake Delta tables, bypassing the need for traditional data refreshes and providing a "Live Pulse" of global activity.

## Repository Structure
```text
├── 01_Bronze_Ingestion.ipynb    # API Ingestion & Raw Landing
├── 02_Silver_Cleansing.ipynb    # Transformation & Schema Enforcement
├── 03_Gold_Enrichment.ipynb     # Spatial Intelligence & UDFs
├── Worldwide_Earthquake.pbix    # Power BI Dashboard (Direct Lake)
└── screenshots/                 # Technical snapshots of the Fabric Environment
