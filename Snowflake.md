# Overview

Execute-Sync can push Execute data into Snowflake.  Currently, execute-sync pushes Execute data to an internal stage, and then uses [SnowPipe](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-intro) to push records into `EXECUTE_DOCUMENTS`.  This has the advantage of not requiring a running Warehouse while ingesting Execute data (note the `prune` activity does require an active warehouse).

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

# Connection String

With Snowflake no longer supporting password-based authentication, the preferred mechanism for Execute Sync is `snowflake-jwt`.  Generating and formatting a certificate is tricky, so `execute-sync gen` is an easy option for creating the certificate in the required formats.

The DSN should be in the format:

```
{USER}@{HOST}/{DATABASE}/{SCHEMA}?warehouse={WAREHOUSE}&authenticator=SNOWFLAKE_JWT&privateKey={PRIVATE_KEY}
```

1. `{USER}` is the name of the Snowflake user.  This user must have full permissions to the Database/Schema.  It will need permission to create/update views, tables, stages, formats and pipes, as well as upload files to the stage.   It will also need to have the public key associated with it.
2. `{HOST}` is usually of the format `ORGANIZATION_NAME-ACCOUNT_NAME` (i.e. `123-ABC` or `123-abc.snowflakecomputing.com`)
3. `{DATABASE}` and `{SCHEMA}` is the EMPTY target database that Execute Sync should write to.  The `{USER}` will permissions to manage this database/schema.
2. `{PRIVATE_KEY}` is the PEM private key without the `----BEGIN...` header/footer and without line-breaks.
  * Note: if generating a key manually, make sure you change any `/` to `_` and `+` to `-`


i.e. A basic `.env` file would look like...

```
EXECUTESYNC_DATABASE_TYPE=SNOWFLAKE
EXECUTESYNC_DATABASE_DSN=execute@???-???/execute/public?warehouse=execute_wh&authenticator=SNOWFLAKE_JWT&privateKey=MIIEvQI
EXECUTESYNC_EXECUTE_URL=https://executedemo.quorumsoftware.com
EXECUTESYNC_EXECUTE_APIKEY_ID=...
EXECUTESYNC_EXECUTE_APIKEY_SECRET=...
```

# Snowflake Permissions

A starting point for a basic setup could look like the following:

```sql
CREATE DATABASE EXECUTE_DEV;

CREATE ROLE EXECUTE_DEV_API;

CREATE WAREHOUSE EXECUTE_DEV_WH
WAREHOUSE_SIZE = 'XSMALL'
AUTO_SUSPEND = 60
AUTO_RESUME = TRUE
INITIALLY_SUSPENDED = TRUE;

GRANT USAGE ON WAREHOUSE EXECUTE_DEV_WH TO ROLE EXECUTE_DEV_API;
GRANT ALL PRIVILEGES ON DATABASE EXECUTE_DEV TO ROLE EXECUTE_DEV_API;
GRANT USAGE ON ALL SCHEMAS IN DATABASE EXECUTE_DEV TO ROLE EXECUTE_DEV_API;
GRANT ALL PRIVILEGES ON ALL SCHEMAS IN DATABASE EXECUTE_DEV TO ROLE EXECUTE_DEV_API;
GRANT ALL PRIVILEGES ON FUTURE SCHEMAS IN DATABASE EXECUTE_DEV TO ROLE EXECUTE_DEV_API;
GRANT ALL PRIVILEGES ON ALL TABLES IN DATABASE EXECUTE_DEV TO ROLE EXECUTE_DEV_API;
GRANT ALL PRIVILEGES ON FUTURE TABLES IN DATABASE EXECUTE_DEV TO ROLE EXECUTE_DEV_API;

CREATE USER EXECUTE_DEV
TYPE = service
RSA_PUBLIC_KEY='-----BEGIN PUBLIC KEY-----
....
-----END PUBLIC KEY-----'
DEFAULT_ROLE = 'EXECUTE_DEV_API'
DEFAULT_WAREHOUSE = 'EXECUTE_DEV_WH';

GRANT ROLE EXECUTE_DEV_API TO USER EXECUTE_DEV;
```
