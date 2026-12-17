# Neobank-data-engineering-project

Background ->
  - NeoBank generates large volume of data from core banking systems, payment gateways, and external credit bureaus.
  - Data is stored across **multiple platforms and formats**, making unified analytics difficult.
  - Business teams require **quick insights into customer activity, risk, and branch performance.**

Problem ->
  - Banking data exists in **multiple disconnected sources**, creating data silos.
  - Manual pipelines make data processing slow, complex, and hard to scale.
  - Business users **lack self-service analytics** for operational and risk insights.

Solution Approach ->
  - Built a **metadata-driven framework** on Databricks using Medallion Architecture (Bronze, Silver, Gold).
  - Integrated SQL Server and cloud storage data sources into a unified analytics platform.
  - Created interactive **dashboards** and **Genie AI interface** for business users to query data easily.
