### Where we're getting the data from:
As of 5/18/2020, all of our data is being retrieved from https://www.stlouis-mo.gov/data/

Specifics of each dataset can be found at the following path:\
**"REDB-Workflows/resources/redb_source_databases_all-info.csv"**

Dataset information can also be accessed directly by visiting the link below:
https://github.com/stlrda/REDB-Workflows/blob/master/resources/redb_source_databases_all-info.csv

### How we're getting the data:
As of 5/18/2020, the Python script **"transfer_to_s3.py"** is what we use to retrieve each of our data sources. Once the data sources are retrieved, we unzip them (if necessary) and upload them into an S3 bucket which serves as an intermediary storage location for other stages of our data retrieval and transformation process.

The aforementioned Python script can be found at the path:<br/>
**"REDB-Workflows/scripts/transfer_to_s3.py"**<br/>
Alternatively, you can access the Python code directly by visiting the following link:<br/>
https://github.com/stlrda/REDB-Workflows/blob/master/scripts/transfer_to_s3.py