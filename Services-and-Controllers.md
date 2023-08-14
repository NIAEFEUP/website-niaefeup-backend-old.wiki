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

To set up a controller, you'll need to create a class and apply the `@RestController` tag. This automatically includes the `@Controller` annotation, signaling that the class is a Spring component, and `@ResponseBody`, which tells the methods that their return values should be bound to the web response body.

Optionally, you can also use `@RequestMapping` to set a common route prefix for the whole class. For instance, an account controller might cover all endpoints that begin with `<URL>/accounts`. If you intend to employ validation tags within the controller, it's essential to mark the class with `@Validated`, or else the validations won't work.

### Request Mapping

To create request access points, define a function within your controller and employ one of these annotations, each associated with standard HTTP methods:
- `@GetMapping`
- `@PostMapping`
- `@PutMapping`
- `@DeleteMapping`
- `@PatchMapping`

All these annotations require at least one parameter to define the request path. This is added to the API's URL and to the path specified in the controller's `@RequestMapping`. Additional optional parameters include:
- `consumes`: Changes the expected media type from JSON (default) to a different format, especially handy for multipart form data.
- `produces`: Alters the media type returned from JSON (default) to another format.
- `params`: Specifies request parameters, although other annotations are usually more intuitive for this purpose.
- `headers`: Similar to params, but pertains to request headers.

### Request Parameters

There are many useful annotations that can be applied to method arguments for defining the request parameters and similar variables:
- `@PathVariable`: Retrieves a value defined directly in the URI (e.g. `/accounts/{id}`).
- `@RequestParam`: Retrieves a value from the request's query parameters or form data, replacing the `params` parameter of mapping annotations.
- `@RequestHeader`: Retrieves a value from the request's headers, replacing the `headers` parameter of mapping annotations.
- `@RequestPart`: Retrieves a value from a segment of a multipart form data request.
- `@RequestBody`: Retrieves the whole request body to a variable (triggers an error if the format is incorrect).
- `@CookieValue`: Retrieves a value from the request's cookies.
- `@Valid`: Validates the parameter by using the validation annotations found in its class definition (the controller must be annotated with `@Validated`).

Source: [Spring Docs](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods.html)

### URI Patterns

All of the mapping annotations (in classes or methods) can be enhanced using URI patterns. These are very useful to specify in detail which patterns we want to handle in each controller or method. Here are some examples, refer to the documentation for more:

- `/projects/{id}`: Match a path segment and capture it as a variable.
- `/projects/{postSlug}**`: Captures a variable with lower specificity, which is useful if another method is handling a more specific path (check [docs](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html#mvc-ann-requestmapping-pattern-comparison) for details).
- `/projects/**`: Matches multiple path segments.
- `/resources/ima?e.png`: Match one character in the path segment.
- `/resources/*.png`: Matches zero or more characters in the path segment.
- `/projects/{postId:\d+}`: Match a segment with regex and capture it as a variable (the syntax is `{varName:regex}`).

Finally, here's an example controller:
```kotlin
@RestController
@RequestMapping("/projects")
@Validated
class ProjectController(private val service: ProjectService) {

    @GetMapping
    fun getAllProjects() = service.getAllProjects()

    @GetMapping("/{id:\\d+}")
    fun getProjectById(@PathVariable id: Long) = service.getProjectById(id)

    @GetMapping("/{projectSlug}**")
    fun getProjectBySlug(@PathVariable projectSlug: String) = service.getProjectBySlug(projectSlug)

    @PostMapping("/new", consumes = ["multipart/form-data"])
    fun createProject(
        @RequestPart project: ProjectDto,
        @RequestParam
        @ValidImage
        image: MultipartFile
    ): Project {
        project.imageFile = image
        return service.createProject(project)
    }
}
```

Source: [Spring Docs](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html#mvc-ann-requestmapping-uri-templates)

## Data Transfer Objects (DTOs)

Source: [Spring Docs](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller.html) and [Youtube playlist that introduces Spring Boot w/ Kotlin in a very practical way](https://www.youtube.com/watch?v=TJcshrJOnsE&list=PL6gx4Cwl9DGDPsneZWaOFg0H2wsundyGr)