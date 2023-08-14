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

## Data Transfer Objects (DTOs)

Source: [Youtube playlist that introduces Spring Boot w/ Kotlin in a very practical way](https://www.youtube.com/watch?v=TJcshrJOnsE&list=PL6gx4Cwl9DGDPsneZWaOFg0H2wsundyGr)