# Dependency Injection in unit test note
The current unit suite implementation assume that each unit test create and destroy the Guice context using the JUnit annotation ```@BeforeClass``` and ```@AfterClass```.
In order to guarantee that the assumption above is still valid, any method that are invoked inside the unit test should avoid to create a new Guice context and reuse what was provided by the single unit test. 
This means that i.e. ```DefaultDataBusBroker``` cannot be declared static because this condition will force the application to create a new Guice context before the unit test will be executed.

# A pratical example
The unit test suite ```UseCaseSuite``` contains a set of unit test, for sake of simplicity we defined just two unit test that both use the dependency injection with Guice to grab a reference to our databus for our copybook analysis process.

```java
@RunWith(Suite.class)
@SuiteClasses({
  AnalyzeCopybookCaching.class,
  TestVariableStructureIsBuiltWithCopybooks.class
  //other unit tests

})
public class UseCaseSuite {}
```