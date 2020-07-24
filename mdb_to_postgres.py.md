# Use of mdbtools
The script "mdb_to_postgres.py" aims to collect all of the Access databases stored in the S3 bucket and copy their data into the Regional Entity Database's "staging_1" schema. The script will create the staging_1 schema if it doesn't exists.

Because the script will be executed on an Ubuntu operating system and is not inherently capable of interacting with Microsoft's Access files, a third party library "mdbtools" had to be used in order to interact with the Access files.
mdbtools does not properly process data featuring linebreaks. This bug has been mentioned in mdbtool's GitHub repository and will likely go unresolved. To counteract this, the function "merge_split_rows" was created. We have since then recognized a native Python parsing tool that parses the data retrieved by mdbtools such that it circumvents the issue, however specifics on "merge_split_rows" can be found in earlier commits of this wiki page if a similar bug reemerges.

mdbtools GitHub repository (the aforementioned bug is listed at the bottom of mdbtools/mdb-export.txt):
https://github.com/brianb/mdbtools/blob/master/doc/mdb-export.txt

# RAM Considerations
The script is broken up into a few key functions, principal among them being "initialize_csv" and "append_csv". Both functions write batches of data to a csv that is then used to copy data into the database. These functions are written in such a way that the amount of data being used by RAM is variable and thus can be minimized to suit limited capacities.
Call the function with smaller batches (via the "limit" argument) to experiment with RAM usage:<br/>

`initialize_csv(table, columns, rows, limit=50_000)`