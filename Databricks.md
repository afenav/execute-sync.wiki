# Overview

Execute-Sync includes basic support for pushing Execute data into Databricks.  

```mermaid
flowchart TD
  subgraph Execute Service
  
    A1[UI]
    A2[Fetch API]
    A3[Database]
    A1-->A3
    A2-->A3
  end

  subgraph Customer_Utility_Box
    B2[Execute Sync]
    B2 <-->|Read/Store| last_sync_date[last_sync_date.txt]
  end

  B2 -->|GET Schema + Updates<br>since last_sync_date<br>HTTPs| A2
  B2 -->|Push Document Data| D4

  subgraph Databricks
    D4[<b>Table</b><br>EXECUTE_DOCUMENTS]

    D4 --> V1[<b>View</b><br>EXECUTE_DOCUMENTS_LATEST_ALL_VERSIONS]
    V1 --> V2[<b>View</b><br>EXECUTE_DOCUMENTS_LATEST]
    V2 -->AFE[<b>View</b><br>AFE Table]
    V2 --> AFE_ESTIMATES[<b>View</b><br>AFE_ESTIMATES Table]
  end


  style A1 fill:#e0f7fa,stroke:#000
  style B2 fill:#dcedc8,stroke:#000
  style D4 fill:#c8e6c9,stroke:#000
  style V1 stroke-dasharray: 5 5
  style V2 stroke-dasharray: 5 5
  style AFE stroke-dasharray: 5 5
  style AFE_ESTIMATES stroke-dasharray: 5 5

```

# Connection String

The DSN should be in the format:

```
databricks://token:{TOKEN}@{HOST}?http_path={HTTP_PATH}&catalog={CATALOG}&schema={SCHEMA}
```

1. `{TOKEN}` is the personal access token authorized to connect to/write to the warehouse database.
2. `{HOST}` the databricks hostname (i.e. `adb-???.azuredatabricks.net`).
3. `{HTTP_PATH}` is the HTTP Path for the environment.
4. `{CATALOG}` is the catalog (i.e. `spark_catalog`).
5. `{SCHEMA}` is the empty schema to write to.


i.e. A basic `.env` file would look like...

```
# Example: SQL Server (using SQL Server Authentication)
EXECUTESYNC_DATABASE_TYPE=DATABRICKS
EXECUTESYNC_DATABASE_DSN=databricks://token:dapi....@adb-.....azuredatabricks.net?http_path=/sql/1.0/warehouses/....&catalog=spark_catalog&schema=execute
EXECUTESYNC_EXECUTE_URL=https://executedemo....
EXECUTESYNC_EXECUTE_APIKEY_ID=...
EXECUTESYNC_EXECUTE_APIKEY_SECRET=...
```

