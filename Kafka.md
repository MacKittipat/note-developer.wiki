## Kafka 
* Distributed event streaming platform.
* Distributed commit log.
* Publish/Subscribe messaging system.

## Message
* A unit of data with in Kafka.
* Consist of key/value pair.
* Key used to select partition to be written to. Message with same key will be written to the same partition.

## Topic 
* A stream of messages in Kafka.
* Broken down into a number of partitions.
* Immutable logs or Commit logs.
* Similar to table in RDBMS.


## Architecture
Producer ---write---> Kafka Cluster ---read---> Consumer
![](https://i.stack.imgur.com/B6H90.png)



# Reference 
* https://www.youtube.com/watch?v=XFqm_ILuhs0&list=PLt1SIbA8guusxiHz9bveV-UHs_biWFegU