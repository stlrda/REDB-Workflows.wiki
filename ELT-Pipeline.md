**The data pipeline for the Regional Entity Database involves various resources and transformation stages. This wiki page provides an overview of said resources and stages.**

### The ELT Pipeline features eight key stages:
1. Gather, decompress, and upload public data into S3 bucket (a.k.a. "Airflow_Workbucket")

2. Copy data from S3 bucket into REDB's "staging_1" schema.

3. Compare parcels between "staging_1" schema and "staging_2" schema.
Any parcels that exists in "staging_2", but do not exists in "staging_1" are added to the "staging_2.dead_parcels" table.

4. "staging_2" then becomes an exact copy of "staging_1".

5. New data from "staging_2" is then appended onto "Core (History)" schema, undergoing any necessary transformations.

6. "current" and "dead" flags are updated in "Core (History)" schema based on "staging_2.dead_parcels".

7. Data from "Core (History)" with the "current_flag" set to true is then reflected in the "Core (Current)" schema. 

8. Repeat steps 1-7 on a weekly (tentative) schedule.

## Below is an image that portrays the entirety of the ELT pipeline.
<img src="https://github.com/stlrda/REDB-Workflows/blob/theo/development/REDB%20-%20Data%20Pipeline%20Overview.png" height="350">

### Gather, decompress, and upload public data into S3 bucket
Datasets are downloaded, decompressed, and uploaded by one Python script "transfer_to_s3.py"<br/>
https://github.com/stlrda/REDB-Workflows/blob/master/scripts/transfer_to_s3.py

The datasets being retrieved are listed @ https://github.com/stlrda/REDB-Workflows/blob/master/resources/redb_source_databases_all-info.csv


### Copy data from S3 bucket into REDB's "staging_1" schema


### Compare parcels between "staging_1" schema and "staging_2" schema


### "staging_2" then becomes an exact copy of "staging_1"


### Data in "staging_2" is then appended onto "Core (History)"
Details on the transformations performed when transferring data from staging_2 to core can be found in the comments of the sql code located in https://github.com/stlrda/REDB-Workflows/tree/master/sql/inserts 


### "current" and "dead" flags are updated in "Core (History)"


### Tables in "Core (Current)" are updated with tables from "Core (History)"


