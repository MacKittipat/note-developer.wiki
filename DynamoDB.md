There is no concept of Database in DynamoDB. There is no way to group tables together.

## Core Component
* Table 
  * Consist of items. 
  * It is schemaless.
  * Split in to many partition.
* Item 
  * A group of attributes that is **uniquely identifiable** among all of the other items.
  * Maximum item size is 400KB.
* Attribute 
  * Each item is composed of one or more attributes.

## Primary Key
There are 2 type of Primary key.
* Simple Primary Key 
  * Consist of partition key only.
* Composite Primary Key
  * Consist of partition key and sort key.

## Key Type
* Partition Key 
  * Determines the partition in which the item will be stored.
  * Can use `=` operation for query.
* Sort Key 
  * Sort item in partition
  * All items with the same partition key are stored together in sorted order by sort key.
  * Can use `=, >, <, >=, <=, Between and BeginWith` operation for filter.

## Capacity Units
* Each table has RCU/WCU assigned.
* 1 RCU can read up to 4KB / sec.
* 1 WCU can write up to 1KB / sec.



## Reference 
* https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html#HowItWorks.CoreComponents.TablesItemsAttributes
* https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.Partitions.html