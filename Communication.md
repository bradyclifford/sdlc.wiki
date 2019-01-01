> Pending... Decompose https://docs.microsoft.com/en-us/dotnet/standard/microservices-architecture/architect-microservice-container-applications/communication-in-microservice-architecture

![](/bradyclifford/sdlc/blob/master/images/orchestration-vs-choreography.png)

# Messages
- Full payload, where the event contains all data needed for dealing with the event, for instance all data about a customer. This makes it easier for the consumer, but it also means a tighter coupling.
- REST URL, with just an URL to a resource that represents the event.
- Empty, with only data about the event itself. A consumer then must have other means of finding the data it needs.
- Mix, with for instance a small amount of data plus an URL for finding additional data. This is the preferred way, but make sure not to include RESTFul endpoints, but rather idempotent resourced events records.

## Resources
* https://www.infoq.com/news/2018/08/microservices-communication?utm_source=infoqEmail&utm_medium=SpecialNL_EditorialContent&utm_campaign=12122018_SpecialNL&forceSponsorshipId=1667#mainLogin