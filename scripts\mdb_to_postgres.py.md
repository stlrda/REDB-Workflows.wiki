# Use of mdbtools
The script "mdb_to_postgres.py" aims to collect all of the Access databases stored in the S3 bucket and copy their data into the Regional Entity Database's "staging_1" schema. The script will create the staging_1 schema if it doesn't exists.

Because the script will be executed on an Ubuntu operating system and is not inherently capable of interacting with Microsoft's Access files, a third party library "mdbtools" had to be used in order to interact with the Access files.
mdbtools has a potentially program breaking bug. This bug has been mentioned in mdbtool's GitHub repository, however the bug has not been resolved. To counteract this, the function "merge_split_rows" was created. A breakdown of the algorithm used in this function can be found below.

mdbtools GitHub repository (the aforementioned bug is listed at the bottom of mdbtools/mdb-export.txt):
https://github.com/brianb/mdbtools/blob/master/doc/mdb-export.txt




# merge_split_rows:
This function is designed to reform a table row that was split in half when being read using mdbtools's mdb-export.
mdb-export assumes (so to speak) that each row is being separated by a linebreak / newline. In reality, linebreaks / newlines are sometimes present in the data itself (i.e. a row's field).

With functions such as meza.io's "read_mdb" or our appropriation "generate_rows", each row is returned as a Python Dictionary wherein the key / value pair mirrors the table columns and values, respectively (e.g. { "column1" : "value1", ...} ). In such a case, rows split in halve by a newline is assumed to be a row with fewer columns than normal, this kind of row / dictionary is being referred to as a "broken row".

When the program encounters a broken row, the rest of that row's data is separated into the proceeding iteration. The next iteration can either have the entirety of the broken row's remaining data OR it can be yet another broken row in-and-of-itself if another linebreak is present in another field. In such an event, the initial broken row now has data split across multiple iterations.

In addition to linebreak separating row data into multiple iterations, it also introduces a couple oddities in the following dictionaries. Firstly, because the columns / keys are always assigned the same order, dictionaries following a broken row will not use the correct keys for their respective values. The first value in a dictionary proceeding a broken row will be assigned to the first column in the table. However, said value is actually data that initially belonged to the value in the broken row that had the instance of the newline. The first value following the broken row, should be concatenated with the last value in the broken row. Each following value should then be assigned to any of the keys that are missing in the broken row.

The algorithm as of (5/8/2020):
(WIP)



# Use of meza
Another tool that has been essential to this script's functionality. The library "meza" was used to streamline the process of using mdbtools. As of (5/8/2020), however, the full library isn't being installed. Instead, one of meza's functions (read_mdb) has been appropriated as "generate_rows". generate_rows will iterate through the rows in a table one at a time wherein each row is represented by a Python Dictionary.

meza:
https://github.com/reubano/meza/blob/master/meza/io.py