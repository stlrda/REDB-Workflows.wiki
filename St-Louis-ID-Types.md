# St Louis Parcel ID Types
There are few different ways parcels are identified in St. Louis City's records.

1) At the highest level, the city is divided up into city blocks and each is given a 'CityBlock' ID number.
2) Next, integer parcel numbers are provisioned for each city block (numbered between 1 and 9999).
3) Lastly, each parcel receives an 'OwnerCode' (0 by default), which indicates its taxing status.
Respectively, these three numbers are the Primary Key for the parcel table (prcl) in the city's parcel database (prcl.mdb) and they form the spine of the city's parcel identification system.

***

## Descriptions to come:
### Parcel-11
### Parcel-9
### Handle
### REDB IDs (county, parcel, building, unit)


***


## Images for now, descriptions and links asap
![ID Types Explained](https://github.com/stlrda/redb_python/blob/master/reference/images/ID_Types_10-23-19.png?raw=true)

![Owner Codes Explained](https://github.com/stlrda/redb_python/blob/master/reference/images/OwnerCodes_10-23-19.png?raw=true)