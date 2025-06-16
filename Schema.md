Execute manages "Documents" like AFEs, Wells, Jobs, Users, Partners, AFE Types, ...

Execute-Sync writes Documents to the `EXECUTE_DOCUMENTS` table.

# The `EXECUTE_DOCUMENTS` Table

The `EXECUTE_DOCUMENTS` table contains raw document data in JSON form and while it can be used directly, typically it's easier to make use of the simplified helper views (created by `execute-sync create_views`).

| Column | Type | Null | Description |
|---|---|---|---|
| `BATCH_DATE` | Timestamp | No | Identifies the sync batch this record was uploaded in.  Note that the same record (type, id, version) may exist multiple times in `EXECUTE_DOCUMENTS` and `BATCH_DATE` can be used to select the most recent. |
| `TYPE` | VARCHAR(50) | No | The Document Type for this record (i.e. AFE, WELL, RTX, ...) |
| `ID` | VARCHAR(50) | No | The Document ID for this record (GUID) |
| `VERSION` | INTEGER | No | The Version for this record.  Each user edit in Execute advances the Version number. | 
| `CHUNK` | INTEGER | No | Typically `0`, but for very large docuemnt types (such as Schedules), the document may be broken into many "chunks" which are reassembled by the helper views.  This allows us to work around column size limitations. |
| `AUTHOR` | VARCHAR(50) | Yes | The Document ID for the user who created this version of the document.  Note that some historical records may have no author. |
| `DATE`| TIMESTAMP | No | The date this version of the document was created. |
| `DELETED` | BOOLEAN | No | Is this document deleted? |
| `DATA` | JSON | No | Document data in JSON form |

PK (BATCH_DATE, TYPE, ID, VERSION, CHUNK)


# Document Helper Views

Execute-Sync can create "helper views" which flatten Execute's documents into a series of user-friendly views.

The following diagram is a simplified AFE-based example that explains how these views are created and related.

```mermaid
erDiagram
    AFE {
        string DOCUMENT_ID PK
        metadata metadata "_DELETED, _VERSION, _AUTHOR, _DATE"
        string DESCRIPTION
        string TOTAL_GROSS_ESTIMATE
    }

    AFE_CUSTOM {
        string DOCUMENT_ID PK "FK(WELL.DOCUMENT_ID)"
        string AFE_TYPE "FK(LUT_AFE_TYPE.DOCUMENT_ID)"
    }

    AFE_PARTNER {
        string DOCUMENT_ID PK "FK(JOB.DOCUMENT_ID)"
        string LISTITEM_ID PK
        string COMPANY "FK(PARTNER.DOCUMENT_ID)"
        decimal PARTNER_WI 
    }

    AFE_PARTNER_CUSTOM {
        string DOCUMENT_ID PK "FK(AFE_PARTNER.DOCUMENT_ID)"
        string LISTITEM_ID PK "FK(AFE_PARTNER.LISTITEM_ID)"
        string CONTACT_NAME
    }

    PARTNER {
        string DOCUMENT_ID PK
        metadata metadata "_DELETED, _VERSION, _AUTHOR, _DATE"
        string COMNAME 
    }


    LUT_AFE_TYPE {
        string DOCUMENT_ID PK
        metadata metadata "_DELETED, _VERSION, _AUTHOR, _DATE"
        string NAME
    }

    AFE ||--|| AFE_CUSTOM : has
    AFE_PARTNER ||--|| AFE_PARTNER_CUSTOM : has
    AFE ||--o{ AFE_PARTNER : has
    AFE_CUSTOM }o--|| LUT_AFE_TYPE : is
    AFE_PARTNER }o--|| PARTNER : is

```

In the above diagram:
* `AFE`, `LUT_AFE_TYPE` and `PARTNER` are top-level document tables.  These tables contain one row for the **current** version of each document of that type.
    * Top-level tables include additional meta-data columns `_DELETED`, `_AUTHOR`, `_VERSION` and `_DATE`
* In addition, documents often have child tables (prefixed with the table name for the top-level table).  i.e. `AFE_CUSTOM`, `AFE_PARTNER`, `AFE_PARTNER_CUSTOM` in the above diagram
    * Custom fields on standard Execute document types are stored in the `_CUSTOM` table (i.e. `AFE_CUSTOM`).  Rows in this table are ALWAYS 1:1 with the parent table (i.e. for every AFE, there is a matching `AFE_CUSTOM` record)
* List fields (such as `AFE_TYPE` above) stored the `DOCUMENT_ID` of the associated document.  Because the warehouse schema is composed of views, there are no FKs to rely on here, but the parent table can be easily determined in the Execute front-end.
