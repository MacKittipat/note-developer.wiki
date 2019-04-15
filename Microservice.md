# Microservice

* Collection of loosely coupled services and communicate via network call.
* Loose-coupling : Each service independent from each other.
* High-cohesion : Each service do only one thing.

## Benefit 

* Each service can be build with different technology.
* If one of service die, it does not have impact to other service.
* Scale only high traffic service.
* Deploy each service is independent from other service.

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
* It is database that store location of service. 
* Once service is start. It will register with Service discovery. If service is down, it will be remove from Service discovery.

Why need it : 
* In cloud environment, service have dynamic IP address. Service consumer need to find location of service by Service discovery.
* It help service scale easier.

### Circuit Breaker

* Hystrix, https://github.com/MacKittipat/mac-circuit-breaker

### API Gateway 

* Zuul
* Kong

