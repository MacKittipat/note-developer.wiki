### Concepts
* Producers : components that send messages to the queue
* Consumers : components that receive messages from the queue
* Queue : which holds messages and redundantly stores the messages across multiple Amazon SQS servers
  * Amazon SQS automatically deletes messages that have been in a queue for more than the maximum message retention period. The default message retention period is 4 days. However, you can set the message retention period to a value from 60 seconds to 1,209,600 seconds (14 days) 

### References
* https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-basic-architecture.html