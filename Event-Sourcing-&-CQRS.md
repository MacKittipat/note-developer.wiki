# Event Sourcing

* Storing the event that trigger the state change in an immutable log.
* Provides a complete log of every state change ever made to an object.
* 100% accurate audit logging.
* Data is stored as log. It is difficult to get the current state of data. Replay all event to get current state.

# CQRS

* Command Query Responsibility Segregation
* Splitting an application into two parts
  * Command (Write)
  * Query (Read)
* Decouples the load from writes and reads allowing each to be scaled independently.
* Often combine with Event Sourcing. Application will write command to Event Store and then Projection data will be created for query operation.

# Reference 

* https://www.confluent.io/blog/event-sourcing-cqrs-stream-processing-apache-kafka-whats-connection/
* https://eventuate.io/whyeventsourcing.html
* https://courses.cognitiveclass.ai/courses/course-v1:Lightbend+LB0111EN+2018