The script "mdb_to_postgres.py" aims to collect all of the Access databases stored in the S3 bucket and copy their data into the Regional Entity Database's "staging_1" schema. The script will create the staging_1 schema if it doesn't exists.

Because the script will be executed on an Ubuntu operating system and is not inherently capable of interacting with Microsoft's Access files, a third party library "mdbtools" had to be used in order to interact with the Access files.
mdbtools has a potentially program breaking bug. This bug has been documented in mdbtool's GitHub repository, however the bug has not been resolved. To counteract this, the function "merge_split_rows" was created. A breakdown of the algorithm used in this function can be found below.

mdbtools GitHub repository (the aforementioned bug is listed at the bottom of mdbtools/mdb-export.txt):
https://github.com/brianb/mdbtools/blob/master/doc/mdb-export.txt

merge_split_rows
(WIP)

Another tool that has been essential to this script's functionality. The library "meza" was used to streamline the process of using mdbtools. As of (5/8/2020), however, the full library isn't being installed. Instead, one of meza's functions (read_mdb) has been appropriated as "generate_rows".

meza:
https://github.com/reubano/meza/blob/master/meza/io.py