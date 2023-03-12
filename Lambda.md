### Concepts

* Compute service that lets you run code without provisioning or managing servers.

### Scaling and Throughput
* Concurrency of a system is the ability to process more than one task simultaneously
  * You can measure concurrency at a point in time to view how many tasks the system is doing in parallel
  * The default Regional concurrency quota starts at 1,000, which you can increase with a service ticket
  * The burst concurrency quota provides an initial burst of traffic, between 500 and 3000 per minute, depending on the Region
* Throughput is transactions/requests

### References
* https://docs.aws.amazon.com/lambda/latest/dg/welcome.html
* https://aws.amazon.com/blogs/compute/understanding-aws-lambda-scaling-and-throughput/