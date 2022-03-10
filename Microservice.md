# Microservice

* Collection of loosely coupled, autonomous services and communicate via network call.
* Independently releasable services that are modeled around a business domain.
* Loose-coupling : (Degree to which the different modules/classes depend on each other)
  * Each services can be developed and deployed independently of one another. 
* High-cohesion : (Degree to which the elements of a module/class belong together)
  * Each service do only one thing.
  

### Key concepts

* Independent Deployable
* Modeled around a business domain
* Avoid the used of shared database

### Benefits

* Each service can be build with different technology.
* If one of service die, it does not have impact to other service.
* Scale only high traffic service.
* Deploy each service is independent from other service.

### Pain points

* Developer experience. If there are 20 microservices, can developer run all services on their machine ?
* Technology overloaded. If each microservice use difference technology
* Making report is difficult because data is not in the same location
* Latency
* Data consistency
* Monitoring and debugging
* Cost

## Synchronous vs Asynchronous

### Synchronous 
* Request/Response or Orchestration.
* Request/Response can be Asynchronous. Client send asynchronous request and wait for callback.
* Request to server is blocked until the operation complete.
* Example, RPC, REST

### Asynchronous
* Event-base or Choreography
* Client emit event and other services can subscribe to event.
* Example, Message broker 

## Design Patterns 

### Service discovery

#### Service Registry
* A database of services, their instances and their locations
* Service instances are registered with the service registry on startup and deregistered on shutdown
* Client of the service query the service registry to find the available instances of a service
* Example : Eureka , Zookeeper, Consul, Etcd

#### Client-side discovery
* When making a request to a service, the client service obtains the location of a service instance by querying a Service Registry
* Client service is responsible for determining the network locations of available service instances and load balancing requests across them
#### Server-side discovery
* When making a request to a service, the client service makes a request via a router or load balancer
* The router or load balancer queries a service registry, which might be built into the router, and forwards the request to an available service instance
* More latency between service because more network hop but no service discovery logic required on client service.

### External API


#### API gateway
#### Backend for front-end

## Tools 

### Configuration Server 

* Spring Cloud Config

### Service Discovery 

Example : 
* Eureka, https://github.com/MacKittipat/mac-service-discovery
* Consul
* etcd
* ZooKeeper

It is :
* It is database of available service instances.
* Once service instance is start, It will register with Service discovery.
* Once service instance is down, it will be remove from Service discovery.

Why need it : 
* In cloud environment, Service instance have dynamic IP address. Service consumer need to find location of service by Service discovery.
* Offer ability to quickly scale number of service instance. Service consumer are abstracted away from physical location of service.
* It help increase application resiliency. When a service instance becomes unhealthy or unavailable, most service discovery will remove that instance from its internal list of available services.

### Circuit Breaker

* Hystrix, https://github.com/MacKittipat/mac-circuit-breaker

### API Gateway 

* Zuul
* Kong

It is : 
* Filter, Router for all services.
* Acts as an intermediary between the service client and a service being invoked.

Why need it : 
* Implement security, logging, metric in API Gateway only instead of in all services.


## Ref

* https://blogs.oracle.com/developers/getting-started-with-microservices-part-one
* https://docs.microsoft.com/en-us/azure/architecture/patterns/
* https://www.nginx.com/blog/introduction-to-microservices/