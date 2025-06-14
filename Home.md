`execute-sync` is a standalone tool for pulling data from Execute, using Execute's fetch APIs, and pushing that data into a 3rd party database/warehouse.

Currently supported are:
* [Snowflake](db/snowflake)
* [SQL Server & Azure SQL](db/azure)
* [SQLite](db/sqlite) - primarily for local testing