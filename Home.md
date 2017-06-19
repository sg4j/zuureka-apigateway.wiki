## Purpose
To create a unified, lightweight API gateway that combines the best of following Spring Cloud components
* [SpringCloud Eureka](http://cloud.spring.io/spring-cloud-static/spring-cloud.html#spring-cloud-eureka-server)
* [SpringCloud Zuul](http://cloud.spring.io/spring-cloud-static/spring-cloud.html#_router_and_filter_zuul)
* [SpringBoot Admin](https://github.com/codecentric/spring-boot-admin)

***
## Need
More often than not, Zuul and Eureka are each deployed as separate components. Given the inherently complex deployment architecture of Microservices and the synergies in between these 2 projects, it made sense to us to combine and launch them together as a single springboot application packaged as a JAR.
Also, the Eureka UI is very bare bones. We decided to create a complete UI using Angular.js built on top of Zuul and Eureka. Once again, we felt that the true power of these core infrastructure services in a SpringBoot ecosystem can only be truly leveraged if they work together as single unified product. We also plan on making changes to the UI by introducing
* Integration with Swagger
* Metrics and other time series data to be represented as Graphs
* Support for adding basic documentation link to non-eureka services so that the registry can become 1 stop solution for anyone planning on figuring out which services are currently available before they implement their own