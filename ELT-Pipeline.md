**The data pipeline for the Regional Entity Database involves various resources and transformation stages. This wiki page provides an overview of said resources and stages.**

_This page is still a work in progress._

### The ELT Pipeline features eight key stages:
1. Gather, decompress, and upload public data into S3 bucket (a.k.a. "Airflow_Workbucket")

2. Copy data from S3 bucket into REDB's "staging_1" schema.

3. Compare the data in staging_1 schema (current week's data) to staging_2 schema (previous week's data).

4. Any data present in staging_1 that is missing from staging_2 is inserted into core (or labeled as current if it was previously added to core)

5. Any data missing from staging_1 that was present in staging_2 is updated in core as being no longer current (Addresses and legal entities are also marked as removed)

6. Compare parcels, buildings, and units listed in staging_1 to core.  Any that are present in some form in staging_1 are listed as such in core and any missing from staging_1 are marked as removed in core. (This is a separate step because core can house multiple versions of the same parcel/building/unit)

7. Staging_2 tables are dropped.  Staging_1 tables are copied into staging_2 and then dropped from staging_1.  

8. Repeat steps 1-7 on a weekly (tentative) schedule.

## Below is an image that portrays the entirety of the ELT pipeline.
<img src="https://github.com/stlrda/REDB-Workflows/blob/theo/development/REDB%20-%20Data%20Pipeline%20Overview.png" height="350">


