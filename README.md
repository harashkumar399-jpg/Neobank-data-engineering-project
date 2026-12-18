# Neobank-data-engineering-project

**Background ->**
  - NeoBank generates large volume of data from core banking systems, payment gateways, and external credit bureaus.
  - Data is stored across **multiple platforms and formats**, making unified analytics difficult.
  - Business teams require **quick insights into customer activity, risk, and branch performance.**

**Problem ->**
  - Banking data exists in **multiple disconnected sources**, creating data silos.
  - Manual pipelines make data processing slow, complex, and hard to scale.
  - Business users **lack self-service analytics** for operational and risk insights.

**Solution Approach ->**
  - Built a **metadata-driven framework** on Databricks using Medallion Architecture (Bronze, Silver, Gold).
  - Integrated SQL Server and cloud storage data sources into a unified analytics platform.
  - Created interactive **dashboards** and **Genie AI interface** for business users to query data easily.

**System Architecture ->**
  - The following diagram illustrates the end-to-end Databricks data engineering architecture, including data ingestion, orchestration, Medallion Architecture, governance, and data consumption.

<p align="center">
<img width="1750" height="899" alt="image" src="https://github.com/user-attachments/assets/81cb2c6d-238e-4937-be96-cf0630452293" />
</p>

**Metadata-Driven Framework –> Database Schema**

The metadata-driven framework uses a centralized metadata management system to control and monitor data ingestion and pipeline execution.

  - **Tables:** Stores source and target table configurations, schemas, and ingestion details.
  - **Table Parameters:** Maintains configurable parameters for individual tables.
  - **Table Watermarks:** Tracks the last processed watermark value to support incremental data loading.
  - **Pipeline Runs:** Maintains execution history, status, record counts, and error details.

These metadata tables enable scalable, reusable, and efficient data pipeline orchestration in Databricks.

### Entity Relationship Diagram
<p align="center">
<img width="1568" height="1003" alt="image" src="https://github.com/user-attachments/assets/4b71265a-4f3a-4139-a50f-43b4c51893d6" />
</p>
