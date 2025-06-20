# Overview

Execute-Sync can push Execute data into SQL Server/Azure SQL.  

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

  subgraph SQL_Server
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

With Snowflake no longer supporting password-based authentication, the preferred mechanism for Execute Sync is `snowflake-jwt`.  Generating and formatting a certificate is tricky, so `execute-sync gen` is an easy option for creating the certificate in the required formats.


The DSN should be in the format:

```
sqlserver://{USER}:{PASSWORD}@{HOST}:{PORT}?database={DATABASE}
```

or the following (if running on Windows with Windows Authentication):

```
sqlserver://{HOST}:{PORT}?database={DATABASE}&trusted_connection=yes
```

1. `{USER}` is the name of the SQL Server user.  This user must have full permissions to the Database/Schema.  It will need permission to create/update views, and tables.
2. `{HOST}` the host/instance of the SQL Server database / Azure SQL hostname.
3. `{DATABASE}` is the EMPTY target database that Execute Sync should write to.  The `{USER}` will permissions to manage this database/schema.


i.e. A basic `.env` file would look like...

```
# Example: SQL Server (using SQL Server Authentication)
EXECUTESYNC_DATABASE_TYPE=MSSQL
EXECUTESYNC_DATABASE_DSN=sqlserver://username:password@localhost:1433?database=MyDatabase
EXECUTESYNC_EXECUTE_URL=https://executedemo....
EXECUTESYNC_EXECUTE_APIKEY_ID=...
EXECUTESYNC_EXECUTE_APIKEY_SECRET=...
```

```
# Example: SQL Server (using Windows Authentication)
EXECUTESYNC_DATABASE_TYPE=MSSQL
EXECUTESYNC_DATABASE_DSN=sqlserver://localhost:1433?database=MyDatabase&trusted_connection=yes
EXECUTESYNC_EXECUTE_URL=https://executedemo....
EXECUTESYNC_EXECUTE_APIKEY_ID=...
EXECUTESYNC_EXECUTE_APIKEY_SECRET=...
```

## Self-signed SQL Server TLS Certificates

If running against a SQL Server instance with a self-signed certificate, execute-sync may fail to connect.

Adding the following environment variable (or in .env) may be required to resolve the issue.

```
GODEBUG=x509negativeserial=1
```
