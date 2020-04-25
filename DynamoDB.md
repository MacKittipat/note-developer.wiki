## Structure
* Data store in Table
* Table consist of items which is row in RDBMS
* Items consist of attributes which is cell in RDBMS
* Table has no schema.
* No Database. There is no way to group tables.

## Primary Key
There are 2 type of Primary key 
* Simple Primary Key : Consist of Partition Key only
* Composite Primary Key : Consist of Partition Key and Sort Key

## Key Type
* Partition Key 
  * Identify where partition is in cluster.
* Sort Key 
  * Sort item in partition

## Capacity Units
* Each table has RCU/WCU assigned.
* 1 RCU can read up to 4KB / sec
* 1 WCU can write up to 1KB / sec