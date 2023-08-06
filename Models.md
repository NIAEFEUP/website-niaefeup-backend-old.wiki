Models play a fundamental role in managing and organizing data. They represent the application's core data entities, acting as a bridge between the application's database and the user interface (e.g. projects, accounts, etc.). They encapsulate data attributes and methods to interact with the data, ensuring a structured and consistent approach to data handling.

In Spring Boot, these models are automatically modeled to a pre-configured database. In our project, we use Spring Data JPA with a relational database (SQL), which is all we need to know when designing our model. We can then configure any well-known SQL database and Spring will handle the rest!

For development, an H2 database is used and persisted in a file specified in `application.properties`.

## Contents

- <a href="#entities">Entities</a>
- <a href="#validation">Validation</a>
- <a href="#relationships">Relationships</a>
- <a href="#json-management">JSON Management</a>
- <a href="#embeddables-and-converters">Embeddables and Converters</a>

## Entities

Entities play a vital role in web applications, representing the core objects that mirror real-world entities or concepts within the website's domain. In Spring, entities are implemented as simple classes (POJOs) annotated with `@Entity`. These classes typically define the entity's properties and incorporate annotations related to validation, database mapping, JSON serialization, and occasionally simple methods without business logic.

Take a look at this example of a typical entity:

```kotlin
@Entity
class Account(
    @field:Size(min = Constants.Name.minSize, max = Constants.Name.maxSize)
    var name: String,

    @Column(unique = true)
    @field:NotEmpty
    @field:Email
    var email: String,

    @JsonProperty(access = JsonProperty.Access.WRITE_ONLY, required = true)
    @field:Size(min = Constants.Password.minSize, max = Constants.Password.maxSize)
    var password: String,

    @Id @GeneratedValue
    val id: Long? = null
) {
    fun getFirstName(): String {
        return name.split(" ")[0]
    }
}
```

There are a few things to note here:
- The `@Id` and `@GeneratedValue` annotations instruct Spring to use the id field as the database table's identifier and to generate its value automatically. The field is initialized to null by default to facilitate entity initialization, especially during testing.
- For better maintainability, it is advisable to use constants, like the ones shown above, when adding validations to your model. This practice allows for easier adjustments of values when required in production.
- Use `var` for fields that can be changed and `val` otherwise (be aware that they **can still be changed** if you create a new object with the same ID and persist it).

The significance of other present annotations will be explained in the following sections.

Source: [Spring Data JPA Docs](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)

## Validation

Validating user-submitted data, such as forms, is crucial for any website. Different frameworks have their unique approaches to achieving this, and in the case of Spring, it employs validation annotations directly on the model's definition, providing a concise and clear way to define entities.

Spring Boot offers a variety of validators that can be referred to in [this list](https://www.sourcecodeexamples.net/2021/03/java-bean-validation-annotation-list.html) (please verify if the list is up-to-date).

Let's consider one of the fields mentioned earlier:

```kotlin
@field:Size(min = Constants.Name.minSize, max = Constants.Name.maxSize)
var name: String
```

In this example, we use `@field` since the fields are declared directly in the constructor (using `var`). If we omit this specification, the validations will only be applied to the constructor parameters. This can lead to issues since serialization typically does not use the constructor!

### Creating a Custom Validator

### Validating an entity

## Relationships

## JSON Management

## Embeddables and Converters