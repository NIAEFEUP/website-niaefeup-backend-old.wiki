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

## How to Test Requests

falar do transactional

## Implementation - Controller Tests

## Custom Test Utilities

annotations, testutils, extensions, multipart

## Testing Validations

## Cleaning the Database

Sources: [Youtube playlist that introduces integration testing](https://www.youtube.com/watch?v=TJcshrJOnsE&list=PL6gx4Cwl9DGDPsneZWaOFg0H2wsundyGr), [Spring Docs](https://docs.spring.io/spring-boot/docs/1.5.2.RELEASE/reference/html/boot-features-testing.html) and [Baeldung](https://www.baeldung.com/spring-boot-testing).