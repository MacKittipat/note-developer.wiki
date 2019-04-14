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

* Eureka, https://github.com/MacKittipat/mac-service-discovery
* Consul
* etcd
* ZooKeeper

### Circuit Breaker

* Hystrix, https://github.com/MacKittipat/mac-circuit-breaker

### API Gateway 

* Zuul
* Kong

