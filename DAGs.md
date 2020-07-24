### **An overview of each DAG.**

**REDB_Setup**<br/>
This DAG is designed to run only once. It provides the initial setup for REDB. The DAG executes tasks that achieve the following results:
* Will create "staging_1", "staging_2", and "core" schemas.
* Will create table definitions for "core" schema.
* Will create SQL functions necessary for setup.
* Will insert data into "core" tables that are necessary for setup.

**REDB_ELT**<br/>
This DAG contains all of the workflow's weekly extract, load, and transform tasks. The DAG executes more than 20 tasks in sequential order, each of which can be grouped into a few categories.
* Download data from city resources then upload said data into an S3 bucket.
* Extract city data from S3 bucket and load into REDB "staging_1".
* Replace functions necessary for weekly changes to REDB.
* Insert new data into REDB's "core" schema.
* Update data in REDB's "core" schema, if necessary.
* Replace data in "staging_2" schema with data from "staging_1" schema.
