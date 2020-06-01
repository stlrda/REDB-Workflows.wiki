**The data pipeline for the Regional Entity Database involves various resources and transformation stages. This wiki page provides an overview of said resources and stages.**

The ELT Pipeline features seven key stages:
1. Gather public data
2. Decompress public data
3. Upload public data into an S3 bucket
4. Copy data from S3 bucket into REDB's "staging_1" schema
5. Compare parcels between "staging_1" schema and "staging_2" schema.
Any parcels that exists in "staging_2", but do not exists in "staging_1" are added to the "Core" schema's "dead_parcels" table.
6. "staging_2" then becomes an exact copy of "staging_1"
7. "staging_2" 

Below is an image that portrays the entirety of the ELT pipeline. 
![](https://github.com/stlrda/REDB-Workflows/blob/theo/development/REDB%20-%20Data%20Pipeline%20Overview.png?s=2000)

