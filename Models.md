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

We would be very limited if we could only use the validators provided by Spring. It's crucial to be able to implement our own custom validators according to the business logic and data used in our application. Doing so is very simple and you can find examples of this under `utils/validation`.

To create a validator, we need 2 things: A class extending `ConstraintValidator` and an annotation class referencing the validator. Like so:

```kotlin
@Target(AnnotationTarget.FIELD)
@Retention(AnnotationRetention.RUNTIME)
@Constraint(validatedBy = [NullOrNotBlankValidator::class])
@MustBeDocumented
annotation class NullOrNotBlank(
    val message: String = "{null_or_not_blank.error}",
    val groups: Array<KClass<*>> = [],
    val payload: Array<KClass<Payload>> = []
)

class NullOrNotBlankValidator : ConstraintValidator<NullOrNotBlank, String?> {
    override fun isValid(value: String?, context: ConstraintValidatorContext?): Boolean {
        return value == null || value.isNotBlank()
    }
}
```

Every custom validator has this structure, so let's break it down. As for the annotation class, there are a few things to understand:
- `@Target`defines which code elements can be targets of the annotation. In this case, it can only be used in class fields.
- `@Retention`
- `@Constraint` informs that this annotation is validated by Spring/JPA/Jakarta and follows its required structure. It also links the respective validator or validators if it should be used for different types.
- `@MustBeDocumented` informs that this annotation should appear in the target's documentation.
- The class structure required 3 fields:
  - `message` is the error returned by the validator if the target is not valid. If wrapped with `{}` the error is retrieved from the configuration's properties (read more in [[Configuration]]).
  - 

As for the validator, you should note the following:
- 

### Validating an entity

## Relationships

## JSON Management

## Embeddables and Converters