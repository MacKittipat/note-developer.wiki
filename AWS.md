# AWS

## Region
* Separate geographic areas that house AWS infrastructure.
* Each Region have multiple, isolated locations that are known as Availability Zones
* Region consideration
  * Cost
  * Latency (Distance to customer)
  * Compliance
  * Service (New features)

## Availability Zones (AZs)
* Logical building block that makes up an AWS Region
* For example, Region `Singapore` (`ap-southeast-1`) have 2 AZs
  * `ap-southeast-1a`
  * `ap-southeast-1b`

## Network

### VPC (Virtual Private Cloud)
* Used to isolate your application from the millions of other applications all running on AWS
* Provide a box that all of your application lives inside, and the idea is nothing comes in the box, nothing gets out of the box, without your specific permission
* When you create a VPC, you also then divide the space inside the VPC into Subnets
* Spans all the Availability Zones in the Region

### Subnet 
* Can be public and private 
* Must be assigned AZ
* After creating a VPC, you can add one or more Subnets in each Availability Zone
* When you create a Subnet, you specify the CIDR block for the Subnet, which is a subset of the VPC CIDR block. 
* Each Subnet must reside entirely within one Availability Zone, and it can't span Availability Zones.

### CIDR block 
* `10.10.0.0/16` => Fix first 16 digit, `10.10.*.*`
* `10.10.1.0/24` => Fix first 24 digit, `10.10.1.*`


## EC2
* Compute service
* Allow us to provision virtual server on demand, called EC2 instance 

## Services
* EC2
* ECS : Elastic Container Service
* ELB : Elastic Load Balancing
* Lambda
* RDS
* SQS