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

As previously highlighted, Integration Tests (ITs) test application behavior by sending requests, verifying the expected response, and evaluating the system's post-request state. In the Spring framework, the majority of ITs can be composed utilizing the methods demonstrated in the example below.

The test creation process involves three key stages: setup (performed directly in the test method or facilitated by JUnit's `@BeforeEach`/`@BeforeAll`), executing the request, and validating assertions. If needed, a cleanup phase can be included (performed directly in the test method or facilitated by JUnit's `@AfterEach`/`@AfterAll`).

```kotlin
@SpringBootTest
@AutoConfigureMockMvc
@AutoConfigureTestDatabase
class AccountControllerTest @Autowired constructor(
    val mockMvc: MockMvc,
    val repository: AccountRepository
) {

    val testAccount = Account(
        "Test Account",
        "test_account@test.com",
        "test_password",
        "This is a test account",
        TestUtils.createDate(2001, Calendar.JULY, 28),
        null,
        "https://linkedin.com",
        "https://github.com"
    )

    @Nested
    inner class DeleteAccount {
        @BeforeEach
        fun addAccount() {
            repository.save(testAccount)
        }

        @Test
        fun `should delete the account`() {
            mockMvc.perform(delete("/accounts/{id}", testAccount.id)).andExpectAll(
                status().isOk,
                content().contentType(MediaType.APPLICATION_JSON),
                jsonPath("$").isEmpty
            )

            assert(repository.findById(testAccount.id!!).isEmpty)
        }
    }
}
```

Here's a closer look at the example:
- The main test class is established with annotations configuring and booting the Spring application and components, `MockMvc` for request handling, and the test database. `@Autowired` is used to inject Spring components, as the test class itself **is not a component**.
- `@Nested` identifies inner classes within the main test class, aiding in organizational clarity.
- The method annotated with `@BeforeEach` generates a test account before each test case within the class, effectively setting up the tests.
- Requests are executed through `mockMvc.perform`, using the appropriate HTTP method and URL. This returns a [ResultActions](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/test/web/servlet/ResultActions.html) instance, offering extensive options for assessing the response. 
- `jsonPath` can be utilized to validate aspects of the response's body, such as format, content, and values.
- Lastly, `assert` statements, combined with the repository, are employed to verify the application's final state.

We'll now delve into slightly more advanced techniques that are commonly used in ITs.

### Handling Transactions

### Mocking

## Implementation - Controller Tests

## Custom Test Utilities

annotations, testutils, extensions, multipart

## Testing Validations

## Cleaning the Database

Sources: [Youtube playlist that introduces integration testing](https://www.youtube.com/watch?v=TJcshrJOnsE&list=PL6gx4Cwl9DGDPsneZWaOFg0H2wsundyGr), [Spring Docs](https://docs.spring.io/spring-boot/docs/1.5.2.RELEASE/reference/html/boot-features-testing.html) and [Baeldung](https://www.baeldung.com/spring-boot-testing).