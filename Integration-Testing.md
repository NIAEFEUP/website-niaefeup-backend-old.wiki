Integration tests are a type of software testing where individual components or modules of a system are combined and tested as a group to ensure they work together seamlessly. In our case, these tests ensure the correct behavior of the server.

Apart from testing all the parts of our server together, They serve as a valuable substitute for unit tests in parts of the program that would otherwise be too difficult to isolate with techniques such as mocks - like controllers and services - due to complex dependencies. This is especially true when certain components, such as repositories, are used by these elements.

Much like various other testing methodologies, creating new integration tests becomes crucial upon the introduction of new features, changes, or bug fixes that are implemented and made accessible through the API, thereby becoming visible to users.

Additionally, it's essential to highlight that the [[API Documentation]] is formulated while creating integration tests. Further details regarding this can be found on the specialized wiki page.

## Contents

- <a href="#integration-vs-unit-tests">Integration vs Unit Tests</a>
- <a href="#how-to-test-requests">How to Test Requests</a>
- <a href="#implementation---controller-tests">Implementation - Controller Tests</a>
- <a href="#custom-test-utilities">Custom Test Utilities</a>
- <a href="#testing-validations">Testing Validations</a>
- <a href="#cleaning-the-database">Cleaning the Database</a>

## Integration vs Unit Tests

Just like it's explained at the start of this page, integration testing has a different purpose compared to unit testing. However, before getting into integration tests (ITs), it's important to know how to create unit tests since they use the same testing framework and structure. This section brings together the main similarities and differences between these two testing methods and how we apply them in our project.

### Similarities

- Their combined effort ensures the accurate behavior of the system.
- They rely on [JUnit](https://junit.org/junit5/) as the testing framework.
- All JUnit's features can be used, such as `@DisplayName` and `@BeforeEach`.
- They reside in the `test/` package.

### Differences

- Instead of invoking a simple method, integration tests (ITs) employ an **actual instance** of the application with a test database.
- ITs work like Spring components and can make use of dependency injection (read [[Understanding Spring]]).
- Instead of simple operations, ITs test the state of the system before and after making a request, as well as its response.
- Other than JUnit's features, ITs use Spring's repositories and `MockMvc` to interact with the application.
- In our case, all ITs are located within the `test/controller` package and refer to their respective controllers.

## How to Test Requests

falar do transactional e do mockito

## Implementation - Controller Tests

## Custom Test Utilities

annotations, testutils, extensions, multipart

## Testing Validations

## Cleaning the Database

Sources: [Youtube playlist that introduces integration testing](https://www.youtube.com/watch?v=TJcshrJOnsE&list=PL6gx4Cwl9DGDPsneZWaOFg0H2wsundyGr), [Spring Docs](https://docs.spring.io/spring-boot/docs/1.5.2.RELEASE/reference/html/boot-features-testing.html) and [Baeldung](https://www.baeldung.com/spring-boot-testing).