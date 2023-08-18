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

Exception handling can be localized within a controller's endpoints by utilizing the `ResponseStatusException` class. This action enables us to interrupt the method's flow while specifying a preferred status code, along with an optional reason and cause for the error.

This approach offers notable benefits:
- Excellent for prototyping: We can implement a basic solution quite fast.
- One exception type can lead to multiple different responses, which does not happen with the other methods.
- Avoids creating too many custom exceptions or handlers.

However, this approach lacks the capability to establish a uniform method of exception handling, and it becomes challenging to enforce conventions. Moreover, there's a higher likelihood of code duplication across different endpoints. For these reasons, this technique proves effective when used in conjunction with other strategies, particularly global exception handlers. Should you opt for this combination, be mindful that handling the same exception through multiple avenues may lead to unexpected (or inconsistent) behaviors.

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

We can create global exception handlers by using the `@ControllerAdvice` class annotation. You can then create handlers by using the `@ExceptionHandler` annotation with the right exception class. You can combine this with the `@ResponseStatus` annotation or `ResponseEntity` to set the status code and the response body.

This is the method we use in the project since it gives us the following advantages:
- It gives us full control over the body of the response as well as the status code.
- It provides mapping of several exceptions to the same method, to be handled together.
- It makes the errors more consistent and simplifies controllers.

```kotlin
@RestControllerAdvice
class ErrorController {
    @ExceptionHandler(IllegalArgumentException::class)
    @ResponseStatus(HttpStatus.UNPROCESSABLE_ENTITY)
    fun illegalArgument(e: IllegalArgumentException): Map<String, String> {
        return mapOf("error" to (e.message ?: "invalid argument"))
    }
}
```

Source: [Baeldung](https://www.baeldung.com/exception-handling-for-rest-with-spring)

## Custom Errors

## Error Controller
