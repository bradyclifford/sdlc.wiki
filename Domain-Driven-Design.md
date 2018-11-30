# Need to Read
https://hackernoon.com/how-i-first-used-domain-driven-design-652814794567
https://www.thereformedprogrammer.net/three-approaches-to-domain-driven-design-with-entity-framework-core/
https://hackernoon.com/example-of-service-boundaries-identification-e9077c513560

# Domain Model
It is an object containing data which are directly tied to it and encapsulates operations (domain behavior logic) to make sure once created, it will never find itself in an invalid state.

These objects are typically not used for transferring data between application boundaries (i.e. client and server, bounded countext).

1. Immutable. No setters, utilize constructor for setting state.
1. Identify consistency boundaries; which domain objects go together.
1. Name them using a ubiqoutous language; their name should reflect that of the business and the bounded context
1. Identify commands, use them as your public operations/methods.
2. No persistance logic
1. Keep in mind the _tell_, don't _ask_ principle providing encapsulation. It turns this:

It turns the example below:
```
if (personObject.GetSex() == "Male") { ... }
// into this:
if (personObject.IsMale()) { ... }
```

> Persist these classes under a new project and namespace called something like Ffm.Entities, organizing them using folders name as boundaries.  This will help in encouraging good behavior as well with developers; not to mix DTOs with the Domain Model.

## Domain Objects (Entities)
1. Has an identity
1. Compared by Id, not by value in most cases
1. Inherits a `Entity<Guid>` interface/abstract class that defines a public `T Id` property and assist with equality comparisions

## Value Objects
_Value Object_ is a full member of your domain mode. The only difference between _Value Object_ and _Entity_ is that _Value Object_ doesn’t have its own identity.  Two _Value Objects_ with the same property set should be considered the same whereas two _Entities_ differ even if their properties match.

1. Do not contain identity; i.e. no Id property
3. Can't exist without a parent entity owning them; a composition relationship
4. Compared by value not by identity
1. Inherits `ValueObject` abstract class that assists with equality comparisions

> An example of a _ValueObject_ would be an **address**. It shouldn't matter how many times you create it.  It is the same when compared to another with the same values; always!  It doesn't have an identity. To modify it, your throw away  old and generate a new one.


# Data Transfer Objects
DTO (a wire protocal type) is a class representing some data with no logic in it. These objects are intended to carry data between layers.  This could be between the client and the server or between the UI and the domain layer, etc.

> Some examples you may see can include ViewModels, ApiModels, Response, and Request classes.
  
1. Exposes fields or properties (getters and setters) publicly
1. Contain no logic
1. They are only used as transfer objects between layers

## Transform between Domain / Value Object and DTO
Since DTOs can not contain behavior, one would assume the transform logic would need to live within the domain/value object.  Do not do this.  We do not want to couple such logic with the object.  Instead, create a separate transform class or even better, use an extension class.

Adapter or assemly class

1. DTO assembly should not be the responsiblity of the DTO itself, a domain object, nor a repository

Automapper

# Wire Protocols for Api & MVC Bindings
1. Use them as request and response objects between the services resources (i.e. EDE Api) and consumers of the service

> There will be cases where a domain model (an entity and value object) can be both a model itself and a DTO.  But be careful not to allow them to [seep](https://ardalis.com/your-api-and-view-models-should-not-reference-domain-models) to deeply into your wire protocal types.

2. These types of objects, in a mature model, do not bind directly to a request or response; UI or API contract.