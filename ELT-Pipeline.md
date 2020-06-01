**The data pipeline for the Regional Entity Database involves various resources and transformation stages. This wiki page provides an overview of said resources and stages.**

The ELT Pipeline features seven key stages:
1. Gather public data
2. Decompress public data
3. Upload public data into an S3 bucket
4. Copy data from S3 bucket into REDB's "staging_1" schema
5. Update "dead_parcels" table in "staging_2" schema
6. Copy data from "staging_1" schema into "staging_2" schema
7. Update "Core (History)" and "Core" schemas

Below is an image that portrays the entirety of the ELT pipeline. 
![](https://github.com/stlrda/REDB-Workflows/blob/theo/development/REDB%20-%20Data%20Pipeline%20Overview.png)

