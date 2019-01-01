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

# Good Code
- **Maintainability**: Readability | Testability | Configurability
- **Reusability**: DRY, the same business purpose should not be repeated
- **Reliability**: Exception handling and cleanup (dispose) resources
- **Extensibility**: Easy to add enhancements with minimal changes
- **Security**
- **Performance**
- **Scalability**
- **Usability**

## Items to Lookout for
- Encrypting sensitive data
- Improper usage of `async/await`
- Unneeded connections/queries to the database
- Improper use of boxing, exceptions
- Is `Disposed` called correctly
- String concatenation used properly; possible StringBuilder swap?
- Perform expensive operations within loops?
- Consider using arrays for collections where possible






































https://twitter.com/i/moments/994601867987619840