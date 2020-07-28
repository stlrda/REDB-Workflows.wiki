# Use of mdbtools
The script "mdb_to_postgres.py" aims to collect all of the Access databases stored in the S3 bucket and copy their data into the Regional Entity Database's "staging_1" schema. The script will create the staging_1 schema if it doesn't exists.

Because the script will be executed on an Ubuntu operating system and is not inherently capable of interacting with Microsoft's Access files, a third party library "mdbtools" had to be used in order to interact with the Access files.
mdbtools does not properly process data featuring linebreaks. This bug has been mentioned in mdbtool's GitHub repository and will likely go unresolved. Fortunately, a native Python parsing tool (csv) circumvents the issue.

mdbtools GitHub repository (the aforementioned bug is listed at the bottom of mdbtools/mdb-export.txt):
https://github.com/brianb/mdbtools/blob/master/doc/mdb-export.txt