## SQS
  * Queue
  * Poll Mechanism, Consumers poll messages from SQS
  * Queue type
    * Standard queues
      * Unlimited Throughput, support a nearly unlimited number of API calls per second, per API action
      * At-Least-Once Delivery, A message is delivered at least once, but occasionally more than one copy of a message is delivered
      * Best-Effort Ordering, Occasionally, messages are delivered in an order different from which they were sent
    * FIFO queues 
      * High Throughput, support up to 3,000 calls per second, per API method
      * Exactly-Once Processing
      * First-In-First-Out Delivery

## SNS 
  * Topic 
  * Push Mechanism, SNS pushes messages to consumers
  * Publish/Subscribe (Fanout)

## EventBridge
  * Message Bus (Similar to Topic)