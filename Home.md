# Being a Pragmatic Programmer
- **Know when to stop**: the programmer can become lost in the project if layers are added and added
> "Don't spoil a perfectly good program by over embellishment and over-refinement. Move on, and let your code stand in its own right for a while."
- **Orthogonality decoupling** - reduce risk, gain productivity, promotes reuse; combining orthogonal components improves performance
- **Tracer Bullets**: used to find the target - gets us from a requirement to some aspect of the final system quickly, visibly, and repeatably.
  - Early concept of the Agile manifesto
- **Temporal Decoupling**: design for concurrency; make sure a class is always in a valid state
- **Pub/Sub Blackboard Style**: removes the need for so many interfaces
- No broken windows!
- Organize Functional Teams, just like modularized code

# Software Development Principles
* https://enterprisecraftsmanship.com/2015/10/12/most-valuable-software-development-principles/
* [Yagni](http://enterprisecraftsmanship.com/2015/06/11/yagni-revisited/)

* Make sure you don’t expose the internals of your code base and [properly encapsulate your entities](http://enterprisecraftsmanship.com/2015/06/22/encapsulation-revisited/).
* Try to achieve [low coupling and high cohesion](http://enterprisecraftsmanship.com/2015/09/02/cohesion-coupling-difference/) in your code base on each level. Don’t fall into the trap of destructive decoupling, though. In most cases, it is as harmful as Big Ball of Mud.
* [Don’t repeat yourself](http://enterprisecraftsmanship.com/2015/09/11/dry-revisited/), but at the same time, don’t confuse the DRY principle with code duplication. Remember, this principle is about domain knowledge, not the text on the screen.
* Let your application [fail fast](http://enterprisecraftsmanship.com/2015/09/15/fail-fast-principle/). Always strive to shorten the feedback loop even if it means your software will feel less stable. With this technique in hand, such a situation won’t last long anyway.
* Try to always [make your assumptions explicit in code](http://enterprisecraftsmanship.com/2015/10/05/making-implicit-assumptions-explicit/). Agree upon conventions clearly, don’t allow misunderstanding affect your performance.

## [High cohesion and low coupling](https://enterprisecraftsmanship.com/2015/09/02/cohesion-coupling-difference/)

The difference here is that while high cohesion does imply code have similar responsibilities, it doesn’t necessarily mean the code should have only one. I would say SRP is more restrictive in that sense.

## [Interface overload](https://enterprisecraftsmanship.com/2015/06/02/interfaces-vs-interfaces/)
While .NET interfaces do represent API, i.e. something you can code against, it is incorrect to attribute the term “Interface” exclusively to them. Every class has its own interface that is defined as a set of public methods.

> Always depend upon abstractions, not implementations.

Relationship between .NET interfaces, classes, API and implementation details:
![](https://lh3.googleusercontent.com/2WMOCLCb705pz5YqeRRLp-i3seT38dxSG3ajqLkKrHs=w738-h476-no)

Related: [Interfaces are not Abstractions](http://blog.ploeh.dk/2010/12/02/Interfacesarenotabstractions/)






































https://twitter.com/i/moments/994601867987619840