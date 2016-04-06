### Designed to Cope with Change
_Implement business functionality gradually without the need of reimplementing the full system_

### Built-in Provenance
_All operations are fully audited, which means rich data is available for business analytics_

### Universal Data Catalogue
_Manage and evolve structures on the fly and query them_

### Lightweight Process Description and Execution
_Manage and evolve business process declaratively_

### Build-in Authentication and Authorisation
_Manage and evolve access rights and permissions declaratively_

### Code and Data can Evolve together
_Unified versioning mechanism reduces DevOps effort to support Continuous Delivery_

CRISTAL-iSE is the only software development framework which was fully designed to handle complete evolution of data (shema) and code (services) together from design to production and maintenance. In this view only Microsevices architecture has similar scope. But Microsevices does not cover data evolution, it only covers service (code) evolution.

Normally development frameworks handle the evolution of the code, have powerful tools to manage database schema and OR mapping, BUT it is 'only' available for the development phase. The propagation of changes from development to production is done by the SDLC through the various stages of testing and deployment. The current trends in DevOps and Continuous Delivery efforts are to close the gap between development and operation. Their primary focus is to improve and automate the development, test and deployment process.

On the other hand CRISTAL-iSE has a completely 'opposite' approach. Rather then tuning the delivery process it promotes specific design approach very similar to Domain-Driven Design (CQRS with Event Sourcing) and it implements an architecture style which has a lot in common with Microservices. This approach we call Description-Driven and it is the key to create a system which can cater for data and process changes.

### Immutable Business objects 
_Nothing is overwritten or thrown away_