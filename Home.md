`execute-sync` is a standalone tool for efficiently pulling data from Execute, using Execute's fetch APIs, and pushing that data into a 3rd party database/warehouse.

Currently supported are:
* [[Snowflake]]
* [[SQL Server & Azure SQL]]
* [[SQLite]] - primarily for local testing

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
  B2 -->|Push Document Data| D1

  subgraph Snowflake
    D1[STAGE]
    D2[FILE_FORMAT]
    D3[<b>Pipeline</b><br>Ingest to EXECUTE_DOCUMENTS]
    D4[<b>Table</b><br>EXECUTE_DOCUMENTS]

    D3 -->|INSERT| D4
    D4 --> V1[<b>View</b><br>EXECUTE_DOCUMENTS_LATEST_ALL_VERSIONS]
    V1 --> V2[<b>View</b><br>EXECUTE_DOCUMENTS_LATEST]
    V2 -->AFE[<b>View</b><br>AFE Table]
    V2 --> AFE_ESTIMATES[<b>View</b><br>AFE_ESTIMATES Table]
  end

  D2 --> D1
  D1 --> D3

  style A1 fill:#e0f7fa,stroke:#000
  style B2 fill:#dcedc8,stroke:#000
  style D4 fill:#c8e6c9,stroke:#000
  style D3 fill:#ffcdd2,stroke:#000
  style D1 fill:#f0f4c3,stroke:#000
  style V1 stroke-dasharray: 5 5
  style V2 stroke-dasharray: 5 5
  style AFE stroke-dasharray: 5 5
  style AFE_ESTIMATES stroke-dasharray: 5 5

```