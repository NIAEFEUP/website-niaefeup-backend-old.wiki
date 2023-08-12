Repositories are the next layer above the [[Models]]. They are an abstraction whose goal is to significantly reduce the amount of boilerplate code required to implement data access to our entities. This is one of the features that Spring automates the best, as you'll see in the following chapters.

[Spring Docs] about repositories is very good, so this section of the Wiki will be shorter and mostly limited to the features used in the project.

## Contents

- <a href="#creating-a-repository">Creating a Repository</a>
- <a href="#defining-queries">Defining Queries</a>

## Creating a Repository

To create a **ready-to-be-used** repository, you need to simply define an interface extending the `Repository` interface and annotate it with `@Repository`. In order to properly define this interface, you need to set the two generics as the entity and the type of its ID (almost always `Long`). Spring will then handle all the needed initialization for the query system (yes, this feature is a bit *magical*).

However, there are different types of repositories and you should know their differences before using them:
- **Repository:** Acts primarily as a marker interface to help discover interfaces that extend this one. Unless you're doing some customization, this is rarely used, since it provides no useful methods.
- **CrudRepository:** Provides CRUD operations for the given entity, such as reading, creating, updating, and deleting. This is the most commonly used interface.
- **ListCrudRepository:** Extends CrudRepository and provides extra methods to handle pagination and sorting mechanisms. In practice, it just returns a `List` instead of an `Iterable` whenever applicable.
- **JpaRepository:** Extends ListCrudRepository and it's simply a `JPA` specific implementation of repositories. This essentially provides the same features as ListCrudRepository with some extra features, such as methods to flush pending changes to the database. Unless needed, I would suggest using the non-specific interfaces.

If you ever need to create your own abstraction for repositories, you can create an interface with the `@NoRepositoryBean` to prevent Spring from initializing it.

Then, creating the repository is just 2 lines of code:
```kotlin
@Repository
interface RoleRepository : CrudRepository<Role, Long>
```

Sources: [Spring Docs](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.core-concepts) and [StackOverflow](https://stackoverflow.com/questions/14014086/what-is-difference-between-crudrepository-and-jparepository-interfaces-in-spring)

## Defining Queries

Source: [Spring Docs](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories)
