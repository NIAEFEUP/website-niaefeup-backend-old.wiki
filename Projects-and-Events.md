Just as expected, projects and events share many similarities, such as title, description, photo, team, and more. Consequently, we often employ the concept of an `Activity` to abstract these similarities. It's important to note that this generalization is implemented somewhat differently in each layer (except for the controller), so we'll delve into the specifics in the following section.

## Contents

- <a href="#models">Models</a>
- <a href="#repositories">Repositories</a>
- <a href="#dtos">DTOs</a>
- <a href="#services">Services</a>

## Models

Implementing the models closely resembles Kotlin's inheritance, but there are some noteworthy details:

- Inheritance is configured as `JOINED` to associate each subclass with its dedicated table. However, there may be cases where a different mapping strategy is preferred.
- The `@Entity` annotation is retained in the `Activity` class since it can also be used as an independent entity in certain scenarios.
- Fields within the `Activity` class must be declared as `open`. Failure to do so may result in the error: `Getter methods of lazy classes cannot be final`.
- While fields from the `Activity` class should still be included in the constructors of subclasses, validation logic should be concentrated within the `Activity` class. This ensures the consistency of errors in the subclasses.

```kotlin
// Activity.kt (incomplete)
@Entity
@Inheritance(strategy = InheritanceType.JOINED)
abstract class Activity(
    @JsonProperty(required = true)
    @field:Size(min = Constants.Title.minSize, max = Constants.Title.maxSize)
    open var title: String,

    @Id
    @GeneratedValue
    open val id: Long? = null
)

// Project.kt (incomplete)
@Entity
class Project(
    title: String,

    var isArchived: Boolean = false,

    id: Long? = null
) : Activity(title, id)
```

## Repositories

## DTOs

## Services
