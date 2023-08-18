Any API should effectively manage input or internal errors in a manner that is comprehensible and consistent for its users. Spring offers several methods for error management, which effectively address the separation of concerns. In this page, we will explore the primary techniques for error handling and provide a more elaborate explanation of the approach employed in the project, specifically utilizing `@ControllerAdvice`.

## Contents

- <a href="#main-approaches-for-error-handling">Main Approaches for Error Handling</a>
- <a href="#custom-errors">Custom Errors</a>
- <a href="#error-controller">Error Controller</a>

## Main Approaches for Error Handling

1. #### Controller Level

Just as new endpoints can be developed, it is also feasible to establish exception handlers directly within the controllers (refer to [[Services and Controllers]]).

It is important to recognize that these handlers will exclusively manage exceptions raised within the respective controller. In previous iterations of Spring, this limitation could be mitigated by having all controllers inherit from a shared base class. Thankfully, Spring has evolved to offer more effective approaches for global exception handling, as elaborated in the upcoming sections.

```kotlin
class FooController {
    //...
    @ExceptionHandler(ConstraintViolationException::class, IllegalArgumentException::class)
    fun handleException(): ResponseEntity<String> {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body("Invalid request")
    }
}
```

2. #### Exception Level

Spring's built-in default exception resolver enables us to directly specify the response's status code for custom exceptions we may define. To illustrate:

```kotlin
@ResponseStatus(value = HttpStatus.NOT_FOUND)
class MyResourceNotFoundException(message: String?, cause: Throwable?) : RuntimeException(message, cause)
```

However, a drawback is that while the response status is accurately assigned, its body will remain empty. While this can be addressed using a custom exception handler, as detailed in [this example](https://www.baeldung.com/exception-handling-for-rest-with-spring#4--custom-handlerexceptionresolver), there exist more elegant solutions for this issue. Additionally, this approach restricts us to utilizing exceptions annotated with `@ResponseStatus` solely for error handling purposes.

3. #### Method Level

We can handle exceptions locally on the controller's endpoints by raising the `ResponseStatusException` class. This allows us to cut the flow of the method while returning a status code of choice and, optionally, a reason and cause for the error.

This brings considerable advantages:
- Excellent for prototyping: We can implement a basic solution quite fast.
- One exception type can lead to multiple different responses, which does not happen with the other methods.
- Avoids creating too many custom exceptions or handlers.

However, this is not capable of providing a unified way of exception handling and makes it difficult to enforce conventions. It also makes it very likely to duplicate code across different endpoints. For those reasons, this technique is good when **combined with other approaches**, such as global exception handlers. If you decide to make this combination, be aware that unexpected behavior may arise if the same exception is handled in more than one way!

```kotlin
@PostMapping("/refresh")
fun refreshAccessToken(@RequestBody tokenDto: TokenDto): Map<String, String> {
    val jwt =
        try {
            jwtDecoder.decode(tokenDto.token)
        } catch (e: Exception) {
            throw ResponseStatusException(HttpStatus.UNAUTHORIZED, "Invalid token", e)
        }
    // ...
}
```

4. #### Global Exception Handlers



Source: [Baeldung](https://www.baeldung.com/exception-handling-for-rest-with-spring)

## Custom Errors

## Error Controller
