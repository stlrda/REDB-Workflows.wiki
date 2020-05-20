### **An overview of each DAG.**

**CreateCore**<br/>
`Will create "core" schema in REDB with all tables and table definitions if they don't already exist (tables will be empty).`

**CreateParcelTbl** (Deprecated)<br/>
This DAG is being replaced by "InsertCoreData"

**CreateStaging2Dag**<br/>
`Will create "staging_2" schema in REDB with all tables and table definitions if they don't already exist (tables will be empty).`

**InsertCoreData**<br/>
`Will populate each table in REDB's "core" schema.`

**InstallDependencies** (Deprecated)<br/>
This DAG has been moved to https://github.com/stlrda/Airflow-AdminTools

**SourcesToS3**<br/>
`Will download, unzip, and upload all data sources into S3.`

**UpdateStaging2Dag**<br/>
`Updates all tables in "staging_2" schema including "staging_2.dead_parcels".`

**s3ToStaging1**<br/>
`Will transfer each file in S3 to REDB's "staging_1" schema. Different file types are broken up into separate tasks.`