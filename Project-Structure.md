## Modules
The application is divided into several Maven modules for separation and ease of understanding. Even though the application currently is deployed as a single server executable it should be a small task to separate for example the query part from the command part and deploy them as separate services.

### Application
The application module is the entry point for the service. This is where the [Dropwizard](http://dropwizard.io) service is built and where the pieces from the other modules are put together to form an application.

### Command
This is where the most interesting (and also complicated) part of the application resides.

### CQRS-lib
The application and command module share some interfaces and base classes for the plumbing and infrastructure used in the event store implementation. We also keep some helper classes and interfaces for building blocks from Domain-Driven Design such as Repository, Domain Event etc.

### Query
This module contains all the denormalizers and aggregators. It exposes data through the QueryService.

### Eventbus-contract
Currently the command- and query modules share some Java classes that are representations of Domain Events and related Value Objects. This is mainly a simplification and code-reduction technique used in this example and in a bigger system with many teams sharing this kind of code may or may not be suitable.
