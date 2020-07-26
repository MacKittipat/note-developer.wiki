# Event Sourcing

* Storing the event that trigger the state change in an immutable log.
* Provides a complete log of every state change ever made to an object.
* 100% accurate audit logging.
* Data is stored as log, we will not know the current state of data.

# CQRS

* Command Query Responsibility Segregation
* Splitting an application into two parts
  * Command (Write)
  * Query (Read)
* Decouples the load from writes and reads allowing each to be scaled independently.

# Reference 

* https://www.confluent.io/blog/event-sourcing-cqrs-stream-processing-apache-kafka-whats-connection/
* https://eventuate.io/whyeventsourcing.html