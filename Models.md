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

Our capabilities would be significantly restricted if we were solely reliant on Spring's provided validators. The ability to design and implement our own custom validators tailored to the specific business logic and data within our application is of utmost importance. This process is straightforward, and illustrative instances can be found within the `utils/validation` package.

To craft a validator, we need two fundamental components: a class that extends `ConstraintValidator`, and an annotation class that references the validator. It can be depicted as follows:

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

This blueprint is consistent for every custom validator, so let's dissect it. Concerning the annotation class, several aspects warrant comprehension:
- `@Target`specifies the elements of code to which the annotation can be applied. In this instance, it's exclusively usable for class fields.
- `@Retention` dictates whether the annotation is stored in binary output and remains accessible for reflection. By default (runtime), both conditions are true, and you likely won't need to configure it.
- `@Constraint` denotes that this annotation undergoes validation by Spring/JPA/Jakarta and adheres to their defined structure. It also associates the corresponding validator or validators (when used for multiple types).
- `@MustBeDocumented` indicates that this annotation should appear in the target's documentation.
- The class structure requires 3 fields:
  - `message` serves as the error message returned by the validator when the target isn't valid. If enclosed within `{}`, the error is retrieved from the configuration properties (further elaborated in [[Configuration]]).
  - `groups` allows you to define under which circumstances this validation should be triggered (read more [here](https://reflectoring.io/bean-validation-with-spring-boot/#using-validation-groups-to-validate-objects-differently-for-different-use-cases)).
  - `payload` enables you to define a payload to be passed with the validation (rarely used).

Turning our attention to the validator, it's important to note the following:
- There are two generics you need to define: the annotation class and the target type.
- The pivotal `isValid()` method delineates the validation logic for the intended value. The `initialize()` method can also be overridden if deemed necessary.

### Validating an entity

Defining validations in the model is not enough to start returning understandable errors to the users. We need to create a validator and manually validate an entity whenever we dim necessary, like so:

```kotlin
fun ensureValid(entity: T): T {
    val validator = LocalValidatorFactoryBean()
    val violations = validator.validate(entity)
    if (violations.isNotEmpty()) {
        throw ConstraintViolationException(violations)
    }
    return entity
}
```

This logic is already contained in `EntityDto` and automatically executed when creating or updating entities, so you most likely won't need to write any of this code. However, you should still be aware of this mechanic so it won't surprise you if a different situation arises. In our case, the validator is defined in ´ValidationConfig` instead of being initialized every time we run the `ensureValid()` function (read more about it in [[Configuration]] and [[Understanding Spring]]).

## Relationships

## JSON Management

## Embeddables and Converters