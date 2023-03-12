### Concepts

* Compute service that lets you run code without provisioning or managing servers.

### Scaling and Throughput
* **Concurrency** of a system is the ability to process more than one task simultaneously
  * Number of in-flight requests your AWS Lambda function is handling at the same time
  * For each concurrent request, Lambda provisions a separate instance of your execution environment
  * By default, Lambda provides your account with a total concurrency limit of 1,000 across all functions in a region
  * The burst concurrency quota provides an initial burst of traffic, between 500 and 3000 per minute, depending on the Region
* **Throughput** is transactions/requests

### References
* https://docs.aws.amazon.com/lambda/latest/dg/welcome.html
* https://aws.amazon.com/blogs/compute/understanding-aws-lambda-scaling-and-throughput/