The final two layers of our architecture, after [[Models]] and [[Repositories]], are services and controllers (web layer). Respectively, they're the ones who hold the business logic of the application and the endpoints exposed by our API. In terms of dependencies, controllers mostly use services and services can depend on repositories or other services.

## Contents

- <a href="#services">Services</a>
- <a href="#controllers">Controllers</a>
- <a href="#data-transfer-objects-dtos">Data Transfer Objects (DTOs)</a>

## Services

Services encapsulate the entire business logic of the application, including interactions with external resources such as databases, files, and emails. They are implemented with Spring's services and resemble standard classes. They usually use repositories and other utility classes, such as `FileUploader` or `PasswordEncoder`.

Theoretically, it is possible to omit the services layer by directly implementing all its methods within the controllers. However, such an approach would strongly violate the principle of [Separation of Concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) and would make it exceedingly challenging to avoid code duplication.

To create services, simply create a class with the `@Service` annotation. This annotation is just a specialization for `@Component` used for marking services. For instance:

```kotlin
@Service
class AccountService(
    private val repository: AccountRepository,
    private val encoder: PasswordEncoder,
    private val fileUploader: FileUploader
) {
    fun getAllAccounts(): List<Account> = repository.findAll().toList()

    fun getAccountById(id: Long): Account = repository.findByIdOrNull(id)
        ?: throw NoSuchElementException(ErrorMessages.accountNotFound(id))

    fun createAccount(dto: CreateAccountDto): Account {
        repository.findByEmail(dto.email)?.let {
            throw IllegalArgumentException(ErrorMessages.emailAlreadyExists)
        }

        val account = dto.create()
        account.password = encoder.encode(dto.password)

        dto.photoFile?.let {
            val fileName = fileUploader.buildFileName(it, dto.email)
            account.photo = fileUploader.uploadImage("profile", fileName, it.bytes)
        }

        return repository.save(account)
    }
}
```

To grasp the `createAccount()` method better, please read the section about <a href="#data-transfer-objects-dtos">DTO</a> below. However, this is essentially what happens:
- Verify if the email already exists and trigger an error if it does (for more details, see [[Error Handling]]).
- Create the entity by calling `dto.create()`
- Encode the password, upload the photo, and save the entity again in the repository.

## Controllers

The web layers define all routes/endpoints exposed in the API by using controllers. The function associated with each route usually only calls a few of the services' methods.

The web layer also assumes responsibility for handling exceptions that may occur in any layer of the program. It transforms these exceptions into informative error messages that are returned to the users. This is implemented in the `ErrorController` class. As the entry point of the application, this layer is crucial for authentication and serves as the initial line of defense against unauthorized users. For more information about this, refer to [[Error Handling]].

In order to use a controller, you need to create a class with the `@RestController` annotation. This will add the `@Controller`, which marks the class as a Spring component, and `@ResponseBody`, which indicates the methods' return values of the class should be bound to the web response body.

Optionally, you may want to use `@RequestMapping` to specify a route prefix for the whole class (for example, an account controller would hold all endpoints starting with `ni.fe.up.pt/accounts`). If you need to use validation annotations in the controller, you **MUST** annotate the class with `@Validated`, otherwise the validations **will not function**.

### Request Mapping

To create HTTP endpoints, you need to create a function inside your controller with one of the following annotations:
- `@GetMapping`
- `@GetMapping`


### Parameters???

### URI Patterns

## Data Transfer Objects (DTOs)

Source: [Spring Docs](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller.html) and [Youtube playlist that introduces Spring Boot w/ Kotlin in a very practical way](https://www.youtube.com/watch?v=TJcshrJOnsE&list=PL6gx4Cwl9DGDPsneZWaOFg0H2wsundyGr)