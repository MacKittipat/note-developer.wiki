### Intro
* NoSQL distributed database
* Wide column
* Peer to peer architecture 
  * No single point of failure 
* Support Partition(Sharding) & Replication

### Model 
* Keyspace = Container of Table. Similar to Database in RDMBS
* Table = Table

### Primary Key
* The Primary Key is equivalent to the Partition Key in a single-field-key table.
* The Partition Key is responsible for data distribution across nodes.
* The Clustering Key is responsible for data sorting within the partition.
* The Composite/Compound Key is a multiple-columns key

**Example** 
```
PRIMARY KEY (a): The partition key is a.
PRIMARY KEY (a, b): The partition key is a, the clustering key is b.
PRIMARY KEY ((a, b)): The composite partition key is (a, b).
PRIMARY KEY (a, b, c): The partition key is a, the composite clustering key is (b, c).
PRIMARY KEY ((a, b), c): The composite partition key is (a, b), the clustering key is c.
PRIMARY KEY ((a, b), c, d): The composite partition key is (a, b), the composite clustering key is (c, d).
```


## Reference 

* http://stackoverflow.com/questions/24949676/difference-between-partition-key-composite-key-and-clustering-key-in-cassandra