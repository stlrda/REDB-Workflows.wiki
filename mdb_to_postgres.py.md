# Use of mdbtools
The script "mdb_to_postgres.py" aims to collect all of the Access databases stored in the S3 bucket and copy their data into the Regional Entity Database's "staging_1" schema. The script will create the staging_1 schema if it doesn't exists.

Because the script will be executed on an Ubuntu operating system and is not inherently capable of interacting with Microsoft's Access files, a third party library "mdbtools" had to be used in order to interact with the Access files.
mdbtools does not properly process data featuring linebreaks. This bug has been mentioned in mdbtool's GitHub repository and will likely go unresolved. To counteract this, the function "merge_split_rows" was created. A breakdown of the algorithm used in this function can be found below.

mdbtools GitHub repository (the aforementioned bug is listed at the bottom of mdbtools/mdb-export.txt):
https://github.com/brianb/mdbtools/blob/master/doc/mdb-export.txt


# Use of meza
The library "meza" was used to streamline the process of using mdbtools. As of (5/8/2020), however, the full library isn't being installed. Instead, one of meza's functions (read_mdb) has been appropriated as "generate_rows". generate_rows will iterate through the rows in a table one at a time wherein each row is represented by a Python Dictionary.

meza:
https://github.com/reubano/meza/blob/master/meza/io.py<br/>
generate_rows: https://github.com/stlrda/REDB-Workflows/blob/master/scripts/mdb_to_postgres.py

# "merge_split_rows"
This function is designed to reform a table row that was split in half when being read using mdbtools's mdb-export.
mdb-export assumes (so to speak) that each row is being separated by a linebreak / newline. In reality, linebreaks / newlines are sometimes present in the data itself (i.e. a row's field).

With functions such as meza.io's "read_mdb" or our appropriation "generate_rows", each row is returned as a Python Dictionary wherein the key / value pair mirrors the table columns and values, respectively (e.g. { "column1" : "value1", ...} ). In such a case, rows split in half by a newline will process with fewer columns than normal, this kind of row / dictionary is being referred to as a "broken row".

When the program encounters a broken row, the rest of that row's data is separated into the following Dictionary. The next Dictionary can either have the entirety of the broken row's remaining data OR it can be another broken row (if more than one linebreak is present within the same row). In such an event, the initial broken row now has data split across multiple Dictionaries.

In addition to linebreaks separating row data into multiple Dictionaries, it also introduces a couple oddities in the following Dictionaries. Firstly, because the columns / keys are always assigned the same order, Dictionaries following a broken row will not use the correct keys for their respective values. The first key in every Dictionary (including broken rows) will always be the first column in the table. With that being said, the first value found in a Dictionary following a broken row is actually data that belongs to the value in the broken row that had the instance of the newline. The first value in a Dictionary that follows a broken row should be concatenated with the last value in the broken row. Each following value should then be assigned to any of the keys that are missing in the broken row.

### Case 0 (A row that is not broken):
    { "Name" : "Zer0",
    "Description" : "His origins and real name are unknown, leaving the character shrouded in mystery.",
    "Quote" : "Probability. / A fickle mistress at best. / Please let her be kind.",
    "Game" : "Borderlands 2",
    "Playable" : True
    }
The script's logic will not call the "merge_split_rows" function because the number of keys present match the number of columns in the table:<br/>
`if len(current_row.keys()) < column_count: # evaluates to False`<br/>
`....current_row = merge_split_rows(column_names, current_row) # will not execute`

### Case 1 (Broken row, split into two Dictionaries by newline):
In this example, the newline is found in the field "Description". Notice how the data for "Description" was split in half and the remaining data exists in the following Dictionary. Because each of the Dictionaries are always assigned their respective keys in the same order, the values no longer reflect their appropriate columns. "merge_split_rows" disregards the keys in any Dictionary following a broken row and instead reassigns values relative to the order in which they are processed (after concatenating the first value in the following Dictionary with the broken row's last value). Also notice that the remaining half of the string for "Description" has an additional trailing double quote. "merge_split_rows" removes said trailing double quote.

    { "Name" : "Zer0",
    "Description" : "His origins and real name are unknown,"
    }

    { "Name" : "leaving the character shrouded in mystery."",
    "Description" : "Probability. / A fickle mistress at best. / Please let her be kind.",
    "Quote" : "Borderlands 2",
    "Game" : True
    }



### Case 2 (Broken row, split into multiple Dictionaries by two, back-to-back newlines):
In this example, two newlines occur one immediately after the other (e.g. "\n\n"). In this case, the Dictionary following the newline will be empty. "merge_split_rows" assigns a replacement key/value pair for the empty Dictionary (the first column as the key and a replacement newline string ("\n") as the value). Replacing the missing key/value allows the data to persist in its original form throughout the program.

    { "Name" : "Zer0",
    "Description" : "His origins and real name are unknown,"
    }

    { }

    { "Name" : "leaving the character shrouded in mystery."",
    "Description" : "Probability. / A fickle mistress at best. / Please let her be kind.",
    "Quote" : "Borderlands 2",
    "Game" : True
    }

Snippet of replacing key/value:<br/>
`if len(next_row.keys()) == 0:`<br/>
`....next_row = {column_names[0] : "\n"}`

### Case 3 (Broken row, split into multiple Dictionaries by multiple newlines in the same field):

    { "Name" : "Zer0",
    "Description" : "His origins and real name are unknown,"
    }

    { }

    { "Name" : "leaving the character" }

    { "Name" : "shrouded in mystery."",
    "Description" : "Probability. / A fickle mistress at best. / Please let her be kind.",
    "Quote" : "Borderlands 2",
    "Game" : True
    }

### Case 4 (Broken row, split into multiple Dictionaries by multiple newlines in different fields):

    { "Name" : "Zer0",
    "Description" : "His origins and real name are unknown,"
    }

    { }

    { "Name" : "leaving the character" }

    { "Name" : "shrouded in mystery."",
    "Description" : "Probability."
    }

    { "Name" : "/ A fickle mistress at best."

    { "Name" : "/ Please let her be kind.",
    "Description" : "Borderlands 2",
    "Quote" : True
    }
