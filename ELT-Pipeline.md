**The data pipeline for the Regional Entity Database involves various resources and transformation stages. This wiki page provides an overview of said resources and stages.**

### The ELT Pipeline features ten key stages:
1. Gather public data.

2. Decompress public data.

3. Upload public data into S3 bucket ("Airflow_Workbucket").

4. Copy data from S3 bucket into REDB's "staging_1" schema.

5. Compare parcels between "staging_1" schema and "staging_2" schema.
Any parcels that exists in "staging_2", but do not exists in "staging_1" are added to the "staging_2.dead_parcels" table.
6. "staging_2" then becomes an exact copy of "staging_1".

7. The data in "staging_2" is then transferred into "Core (Current)" schema, undergoing any necessary transformations.

8. Tables in "Core (History)" schema are updated with tables from "Core (Current)" schema via appending new data.

9. "current" and "dead" flags are updated in "Core (History)" schema based on "staging_2.dead_parcels".

10. Repeat steps 1-9 on a weekly (tentative) schedule.

## Below is an image that portrays the entirety of the ELT pipeline.
<img src="https://github.com/stlrda/REDB-Workflows/blob/theo/development/REDB%20-%20Data%20Pipeline%20Overview.png" height="350">

### Gather public data


### Decompress public data


### Upload public data into S3 bucket


### Copy data from S3 bucket into REDB's "staging_1" schema


### Compare parcels between "staging_1" schema and "staging_2" schema


### "staging_2" then becomes an exact copy of "staging_1"


### Data in "staging_2" is then transferred into "Core (Current)"


### Tables in "Core (History)" are updated with tables from "Core (Current)"


### "current" and "dead" flags are updated in "Core (History)"