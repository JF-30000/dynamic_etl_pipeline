## Dynamic ETL Pipeline for Time-Series Data

Author: Jim Fischer

This project simulates an enterprise scenario where historical data is stored across multiple identically structured SQL Server databases partitioned by year, region, or product line.

**Problem**
Manually querying and exporting data across 20+ schemas or databases is time-consuming, error-prone, and not scalable.

**Solution**
A fully automated ETL pipeline that:
- Dynamically discovers relevant databases and tables using flexible patterns
- Builds a federated SQL query using UNION ALL wrapped in a composable CTE
- Loads results into a consolidated pandas DataFrame
- Writes to a target SQL Server database using batch inserts and real-time progress tracking

**Tech Stack**
- Python (`pandas`, `sqlalchemy`, `threading`)
- SQL Server (via `pyodbc`)
- Configurable using URI-based connections

**Features**
- Schema-agnostic & scalable: supports 100s of source tables
- Non-blocking runtime feedback: shows elapsed time and row-level progress
- Safe & robust: includes error handling for query and insert failures