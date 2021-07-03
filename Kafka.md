## Kafka 
* Distributed event streaming platform.
* Distributed commit log.
* Publish/Subscribe messaging system.

## Architecture
Producer ---write---> Kafka Cluster ---read---> Consumer

## Components 

### Cluster
* Consist of multiple brokers (Servers)

### Message
* A unit of data with in Kafka.
* Consist of key/value pair.
* Key used to select partition to be written to. Message with same key will be written to the same partition.

### Topic 
* A stream of messages in Kafka.
* Broken down into a number of partitions.
* Immutable logs or Commit logs.
* Similar to table in RDBMS.

### Producer 
* Create message.
* Producer does not care what partition a message is written to and will balance messages over all partitions of a topic evenly.

### Consumer
* Read message.
* Consumer subscribes to one or more topics and reads the messages in the order in which they were produced.
* Consumer group
  * A group of consumer that work together to consume a topic.
  * Consumer group assures that each partition is only consumed by one member.

## Reference 
* https://www.youtube.com/watch?v=XFqm_ILuhs0&list=PLt1SIbA8guusxiHz9bveV-UHs_biWFegU
* https://www.youtube.com/watch?v=B5j3uNBH8X4