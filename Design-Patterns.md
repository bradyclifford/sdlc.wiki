# Backends for Frontends
https://docs.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends

# Singleton Pattern
This pattern ensures that a class has only one instance.  With C# you can do this by making the class a static class.  However, you need to be careful with multiple threads access the same instance.

Another way to use a singleton is via an IoC container.  Allowing the framework to handle the singleton for you.

#### When to use the pattern? When not to?
This pattern works well with database stores.  You only want on instance during the Http request.  That way, you can adhere to the _Unit of Work_ pattern.  It will only persist all the changes made during that transaction after the request and its response are complete.

In the majority of other cases you will want to utilize a transient instance.

# Factory
We can speak to 2 types of patterns here.  _Factory Method_ and _Abstract Factory_. I have seen this pattern implemented in various was.  To be a factory method, it requires subclassing.  An abstract factory, are usually implemented with factory methods.

The theory is that the `new` operator should only be used within a factory and not scattered throughout your code.  This pattern forces encapsulation and allows an object to be requested without coupling to the act of creation.

With a _Factory Method_, you define a virtual constructor within a superclass but let subclasses decide how to instantiate.

> Factory method is creation through inheritance while prototype is creation through delegation.  You usually see the factory method evolve into an Abstract Factory, Prototype or Builder pattern.

#### When to use the pattern? When not to?
Use as a standard way to create objects when different instantiations could be returned.  If you see a switch or if statement that returns a new object type, you should encapsulate that in a factory.  But if the object instantiation will most likely never change, don't.

#### What are the tradeoffs of using the pattern (strengths and weaknesses)?
- Makes a design more customizable and only a little more complicated
- Can return the same instance multiple times
- Allows you to swap out what is returned without changing the consumption of that instantiation

# Facade
I see a facade as a single class that can represents a larger subsystem.  The tip of the iceberg, doesn't add any functionality.  It provides an interface, or should I say a higher level interface.

> Facade deals with interfaces, not implementation

The _facade_ pattern is different from the _adapter_ pattern because it defines a new interface instead of using an old interface.

#### When to use the pattern? When not to?
The facade pattern is appropriate to use when you have a complex system that you need to expose to consumers in a simplified way.

As all patterns, doesn't over use.  There are causes where you should just use the initial interface to lesson complexity or confusion.

#### Where have you seen this pattern used/abused in our systems?
I have seen this abused many times in the OneExchange code base where you have interfaces wrapped by interfaces.  It makes it difficult to follow and understand the underlining implementation.

#### What are the maintenance concerns with utilizing this pattern, both during development and when reading the code?
It hides the underlying implementation.  Be careful that it doesn't become a "god" object.

# Circuit Breaker
The ability to handle failure, transient failure, to me is extremely important.  It is something I don't feel we do well at our company.  It is going to become more and more of a problem as we split our bounded contexts into smaller and smaller units of responsibilities.

Because of this, I am requiring the implementation, at least with my team's ownerships, the need to constantly think of such failure.  I have created some guidelines for my developers to follow:
https://kb.extendhealth.com/x/MISwCw

In previous situations I have found myself in, I have seen great success with _Polly_, implementing retries, bulkheads, health checks and circut breakers.  

My goal for my team is to allow the Ffm Micro Front-End to expect and handle failure in a way that allows it to still functional at a degraded level.

# Circuit Breaker Pattern
The _Circuit Breaker pattern_ prevents an application from performing an operation that is likely to fail.

Acts just like a circuit breaker within your homes electrical wiring.  Within software, if a dependencies fails or reaches a certain threshold of failure, the circuit breaker is tripped for a certain amount of time.  

This event should place the software in a degraded state, informing its consumers.

Once that time frame is hit, small attempts will be made to try and reestablish connection.  Once connection is reestablished, the circuit breaker is reset and the normal flow of traffic commences.

> You will usually see this pattern combined with a retry pattern

This pattern is not just for Http requests.  It can be used for database queries, file system searches, etc.  Really for any outside dependencies.