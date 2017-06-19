# Sprint 1
## Goal
Swagger Integration
### Story 1
* Add a new tab in the UI details for an application
* Call it "swagger"
### Story 2
It should be enabled by the presence of "swagger" keyword in the spring.boot.admin.routes.endpoints property in your yml config file
### Story 3
Integrate into the admin UI a complete swagger page endpoint that is exposed by an API

***
# Sprint 2
## Goal
Support CRUD operations for adding documentation related to non-eureka based services. 
* The information can be persisted in a single table as a JSON {serviceName, serviceDescription, serviceType, serviceContactTeam, serviceDetailedDocs}
* The DB where this table will be created will be an embedded file based KahaDB instance
* The persisted files for this DB can be stored on a shared drive and the location can be read from the yml file
