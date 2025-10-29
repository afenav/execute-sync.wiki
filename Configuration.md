Running `execute-sync -h` lists available configuration options/arguments:

```
GLOBAL OPTIONS:
   --execute-url value, -u value    The Execute API URL [$EXECUTESYNC_EXECUTE_URL]
   --execute-key-id value           The Execute API Key ID [$EXECUTESYNC_EXECUTE_APIKEY_ID]
   --execute-key-secret value       The Execute API Key Secret [$EXECUTESYNC_EXECUTE_APIKEY_SECRET]
   --max-documents value, -m value  Maximum number of documents to fetch (default: 10000) [$EXECUTESYNC_MAX_DOCUMENTS]
   --database-type value            Type of database connection [$EXECUTESYNC_DATABASE_TYPE]
   --database-dsn value             DSN for database connection [$EXECUTESYNC_DATABASE_DSN]
   --state-dir value, -d value      Directory to store state files (default: .) [$EXECUTESYNC_STATE_DIR]
   --wait value                     Wait time in seconds (default: 600) [$EXECUTESYNC_WAIT]
   --chunk-size value, -c value     Chunk size for processing large data (default: 10000) [$EXECUTESYNC_CHUNK_SIZE]
   --include-calcs, -x              Include calculated values in fetch (default: false) [$EXECUTESYNC_INCLUDE_CALCS]
   --hide-inactive, -a              Don't include inactive fields in helper views (default: false) [$EXECUTESYNC_HIDE_INACTIVE]
   --log-level value, -l value      Log level: quiet, info, debug (default: info) [$EXECUTESYNC_LOG_LEVEL]
   --log-file value                 Write logs to this file instead of STDERR [$EXECUTESYNC_LOG_FILE]
```

# Minimum Configuration 

The minimum configuration required for Execute-Sync is:
1. Execute Connection Information
    * Execute API URL
    * Execute API Key ID
    * Execute API Key Secret
2. Warehouse Database Connection Information
    * Database DSN
    * Database Type

> **NOTE**: Execute-Sync uses an the Execute API to fetch data and is subject to whatever permissions are configured in your system.  Typically this means you want to ensure that the API Key user has view rights for any documents you wish to sync into your warehouse.

# Configuration Modes

Most configuration settings can be configured via. environment variables, a `.env` file in the current working directory, or via. CLI arguments.

## Environment Variables
Execute-Sync looks for settings via. environment variables (prefixed with `EXECUTESYNC_`).

```
export EXECUTESYNC_DATABASE_TYPE=GOSQLITE
export EXECUTESYNC_DATABASE_DSN=./execute.sqlite
export EXECUTESYNC_EXECUTE_URL=https://executedemo.demo.com
export EXECUTESYNC_EXECUTE_APIKEY_ID=b19...
export EXECUTESYNC_EXECUTE_APIKEY_SECRET=bkL...
export EXECUTESYNC_WAIT=10
```

You can confirm that Execute-Sync sees this configuration with:

```
execute-sync config
```

And you can kick-off a sync with:

```
execute-sync sync
```

This mode is probably most commonly used for containerized environments.

## `.env` or `config.env` File

Execute-Sync looks for a file called `.env`, and then `config.env` in the current working directory as a source of configuration (rather than environment variables or command-line arguments).

Here is a sample file which will take effect if placed in the current working directory.

```
EXECUTESYNC_DATABASE_TYPE=GOSQLITE
EXECUTESYNC_DATABASE_DSN=./execute.sqlite
EXECUTESYNC_EXECUTE_URL=https://executedemo.demo.com
EXECUTESYNC_EXECUTE_APIKEY_ID=b19...
EXECUTESYNC_EXECUTE_APIKEY_SECRET=bkL...
EXECUTESYNC_WAIT=10
```

You can confirm that Execute-Sync sees this configuration with:

```
execute-sync config
```

And you can kick-off a sync with:

```
execute-sync sync
```

## Command Line Arguments

Finally, Execute-Sync supports setting all configuration values via. command-line arguments.

```
execute-sync \
  --database-type=GOSQLITE \
  --database-dsn=./execute.sqlite \
  --execute-url=https://executedemo.demo.com \
  --execute-key-id=b19... \
  --execute-key-secret=bkL... \
  --wait 10 \
  sync
```

Note: It's usually not a best practice to specify secrets such as the DSN or SECRET as CLI arguments since those are often visible in process lists.

# Performance Tuning

The performance of Execute-Sync can be fine-tuned using the following settings:

* **Max Documents** controls the maximum number of documents that Execute will pull down/ingest at a time.  If you are having trouble with timeouts, lowering this value may help.
* **Chunk Size** controls how Execute breaks up very large JSON documents (primarily Schedules).  Lowering this value will resolve issues where the sync fails with a column size exceeded type error.
* **Wait** controls the polling frequency for Sync-mode.  Execute will wait for {Wait} seconds between each sync run.

# Logging

By default, Execute-Sync logs status/warnings/errors to STRERR.

* **Log Level** allows adjusting what level of log messages are included:
   * info - is the default and logs informational messages and warnings/errors
   * quiet - only logs warnings and errors.  Successful runs should show nothing.
   * debug - is used for troubleshooting and includes detailed execution logs (including code callers and raw HTTP responses from Execute)

* **Log File** allows appending logs to a file.  Note this disables ANSI colors, and does not include any sort of log rotation scheme.

# Calculations

It is possible to include calculated fields from Execute by specifying the **Include Calcs** option.

In your `.env` file or `config.env` or environment variable file:

```
EXECUTESYNC_INCLUDE_CALCS=true
```

Or via. command line:

```
execute-sync --include-calcs push -f
```

When enabling this setting, it's best to do a full-resync with `execute-sync clone` to ensure the underlying data includes calculated values, and the helper views are configured to show them.

Note that because Execute-Sync's default sync/push mechanism only pulls data for documents which changed (someone created a new version and hit save) since the last sync, it will not include documents whose calculated field value changes due to a time-based element, or a change on another related document.  If calculated field values are required in the warehouse, a compromise may be to force a full push every night `execute-sync push -f`.