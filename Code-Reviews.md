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
- [Code Smells](https://deviq.com/code-smells/)
- Encrypting sensitive data
- Improper usage of `async/await`
- Unneeded connections/queries to the database
- Improper use of boxing, exceptions
- Is `Disposed` called correctly
- String concatenation used properly; possible StringBuilder swap?
- Perform expensive operations within loops?
- Consider using arrays for collections where possible
- [Making implicit assumptions explicit](https://enterprisecraftsmanship.com/2015/10/05/making-implicit-assumptions-explicit/)
- Avoid [Utility Inheritance](https://enterprisecraftsmanship.com/2015/02/02/when-inheritance-is-not-an-inheritance/)