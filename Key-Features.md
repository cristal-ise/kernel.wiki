### Designed to Cope with Change
   - Implement business functionality gradually without the need of reimplementing the full system

### Built-in Provenance
   - all operations are fully audited, which means rich data is available for business analytics

### Universal Data Catalogue
   - manage/evolve structures on the fly and query them

### Lightweight Process Description and Execution
   - manage/evolve business process declaratively (orchestration)

### Build-in Authentication and Authorisation
   - manage/evolve access rights and permissions declaratively

### Code and Data can Evolve together
_Unified versioning mechanism reduces DevOps effort to support Cont Delivery_

   Cristal-ise is the only software development framework which was fully designed to handle complete evolution of data (shema) and code (services) together from design to production and maintenance. In this view only Microsevices architecture has similar scope, but it does not cover data evolution, only talks about service (code) evolution.

   Normally development frameworks handle the evolution of the code, have powerful tools to manage database schema and OR mapping, BUT it is 'only' available for the development phase. The propagation of changes from development to production is done by the SDLC through the various stages of testing and deployment. The current trends in DevOps and Continuous Delivery efforts are to close the gap between development and operation. Their primary focus is to improve and automate the development, test and deployment process.

   On the other hand cristal-ise has a completely 'opposite' approach. Rather then tuning the delivery process it promotes specific design approach very similar to Domain-Driven Design (CQRS with Event Sourcing) and it implements an architecture style which has a lot in common with Microservices. This approach we call Description-Driven and it is the key to create a system which can cater for data and process changes.

### Immutable Business objects 
   - nothing is overwritten or thrown away