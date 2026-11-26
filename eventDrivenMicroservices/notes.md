- Different Pattern in event driven microservices:
  - **Database per service** : one database per microservice to ensure loose coupling and independent scalability.
  - **API Composition pattern**: an API Gateway or BFF (Backend for Frontend) that aggregates data from multiple microservices to provide a unified API to clients.
  - **Command Query Responsibility** Segregation (CQRS): separating read and write operations to optimize performance and scalability.
  - **Event Sourcing**: storing the state of a system as a sequence of events, allowing for better auditability and the ability to reconstruct past states.
  - **Materialized View pattern**: creating precomputed views of data to optimize read performance.
  - **Transactional Outbox pattern**: using an outbox table to reliably publish events as part of a database transaction, ensuring consistency between the database and the event stream.
  - **Saga pattern**: managing long-running transactions across multiple microservices by breaking them into smaller, compensatable steps.



- Database per service:
  - Each microservice has its own database to ensure loose coupling and independent scalability.
  - so because of multiple database , one per service 
  - to get data from multiple database it will be complicated

- cross service querying: getting data from multiple databases from different microservices
  - solved by API composition pattern and CQRS pattern
    - **API Composition**: an API Gateway or BFF that aggregates data from multiple microservices to provide a unified API to clients.
      - use for read/query operations not for write/command operations
    - **CQRS**: separating read and write operations to optimize performance and scalability.


