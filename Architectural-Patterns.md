## CQRS - The concept, not just how we’ve implemented it
### Command Query Responsibility Segregation Pattern
The concept of getting away from CRUD architecture applications.  Separating out the reads from the write operations.  Not only helps with performance and scalability, but also decoupling.  By separating out the business logic into commands (writes) and de-normalizing data for reads, you only have to define your business logic in one place, the commands.  See http://kb.extendhealth.com/x/70tCBg for a small blog I wrote on it for our Marten project.

> Goes really well with DDD, an event bus and event sourcing patterns

This [article](http://www.confluent.io/blog/turning-the-database-inside-out-with-apache-samza/) changed my perspective when I was first introduced to CQRS many years ago.