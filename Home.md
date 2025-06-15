`execute-sync` is a standalone tool for efficiently pulling data from Execute, using Execute's fetch APIs, and pushing that data into a 3rd party database/warehouse.  It can be run as a standalone executable or with [[Docker]] (preferred).

The general approach is...
1. Execute-Sync connects to Execute (over HTTPS, using an API Key) and fetches all documents (AFE, WELL, PARTNER, USER, ...) that have changed since the last sync date (stored in `last_sync_date.txt`)
2. Records are **appended** to the `EXECUTE_DOCUMENTS` table and marked with a `BATCH_DATE`.  This means that the same document will exist in the `EXECUTE_DOCUMENTS` table multiple times.  (this streamlines the upload of data by avoiding the need to upsert)
    * If a document is modified, a new version will be uploaded (with a larger VERSION number)
    * If a force sync is run (or the `last_sync_date` is reset), the latest version of each document will be appended to the table with a later `BATCH_DATE`
    * The prune command `execute-sync prune` can be used to clear out records that are duplicated across multiple batches
2. [Optionally] Helper views can be created (using `execute-sync create_views`) which simplify querying data by filtering out historical records and flattening the JSON structure
    1. The `EXECUTE_DOCUMENTS_LATEST_ALL_VERSIONS` view returns the record with the latest `BATCH_DATE` for each `VERSION` of the documents
    2. The `EXECUTE_DOCUMENTS_LATEST` view returns the latest `VERSION` for each document
    3. Helper Views (such as `AFE`, `AFE_CUSTOM`, `WELL`, ...) flatten the JSON into more user-friendly views

```mermaid
flowchart LR
  X[Execute Service]

  subgraph Customer_Utility_Box
    B2[Execute Sync]
    B2 <-->|Read/Store| last_sync_date[last_sync_date.txt]
  end

  B2 -->|GET Schema + Updates<br>since last_sync_date<br>HTTPs| X
  B2 -->|Push Document Data| D4

  subgraph Warehouse
    D4[<b>Table</b><br>EXECUTE_DOCUMENTS]

    D4 --> V1[<b>View</b><br>EXECUTE_DOCUMENTS_LATEST_ALL_VERSIONS]
    V1 --> V2[<b>View</b><br>EXECUTE_DOCUMENTS_LATEST]
    V2 -->AFE[<b>View</b><br>AFE Table]
    V2 --> AFE_ESTIMATES[<b>View</b><br>AFE_ESTIMATES Table]
  end


  style X fill:#e0f7fa,stroke:#000
  style B2 fill:#dcedc8,stroke:#000
  style V1 stroke-dasharray: 5 5
  style V2 stroke-dasharray: 5 5
  style AFE stroke-dasharray: 5 5
  style AFE_ESTIMATES stroke-dasharray: 5 5

```

Currently supported target database platforms are:
* [[Snowflake]]
* [[SQL Server & Azure SQL]]
* [[SQLite]] - primarily for local testing

