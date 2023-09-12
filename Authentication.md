In this section, we'll delve into how authentication works on our website and how it is implemented in Spring.

## Contents

- <a href="#auth-with-jwt">Auth with JWT</a>
- <a href="#auth-service">Auth Service</a>
- <a href="#configuration">Configuration</a>

## Auth with JWT

Our authentication relies on [JWTs](https://en.wikipedia.org/wiki/JSON_Web_Token) as its core mechanism. JWTs are concise encoded strings used for user identification without maintaining any server-side state (completely stateless). These JWTs are signed using public/private keys (although symmetric encryption is also possible) and can optionally be encrypted to prevent user data leakage (refer to [#189](https://github.com/NIAEFEUP/website-niaefeup-backend/issues/189)).

There are two types of tokens in use:

- **Access Token**: This token contains the user's roles and serves as a [bearer token](https://apidog.com/articles/what-is-bearer-token/) in the Authorization header (for our implementation, check the frontend). It has a short and adjustable expiration time, currently set to 60 minutes, ensuring that invalid roles are not valid for an extended period after revocation.

- **Refresh Token**: This token is utilized to generate a new access token with updated information. It has a long and customizable expiration time, currently set at 7 days.

To find the endpoints that implement these features, please consult our [API Specification](https://develop--niaefeup-backend-docs.netlify.app).

## Auth Service

Our implementation of authentication uses [Spring Security](https://docs.spring.io/spring-security/reference/index.html), a customizable authentication and access-control framework that saves us a lot of work and potential security problems when implementing JWT authentication.

The most important methods related to authentication reside in the `AuthService`. We'll explain some of them in detail and show how they use Spring Security to achieve their goals:

- #### `authenticate(email, password)`

As the name implies, this method is used when authenticating a user with their email and password. In reality, what it does is check the credentials and, if everything is alright, register the authentication in Spring's context and return the respective account. The `getAuthorities()` method is explained below.

This is the current implementation:

```kotlin
fun authenticate(email: String, password: String): Account {
    val account = accountService.getAccountByEmail(email)
    if (!passwordEncoder.matches(password, account.password)) {
        throw InvalidBearerTokenException(ErrorMessages.invalidCredentials)
    }
    val authentication = UsernamePasswordAuthenticationToken(email, password, getAuthorities())
    SecurityContextHolder.getContext().authentication = authentication
    return account
}
```

- #### `generateToken(account, expiration, isRefresh)`

This method generates a JWT according to the given account and expiration time. If it's a refresh token, information about the account's roles is not included.

This is the current implementation:

```kotlin
private fun generateToken(account: Account, expiration: Duration, isRefresh: Boolean = false): String {
    val roles = if (isRefresh) emptyList() else getAuthorities(account)
    val scope = roles
        .stream()
        .map(GrantedAuthority::getAuthority)
        .collect(Collectors.joining(" "))
    val currentInstant = Instant.now()
    val claims = JwtClaimsSet
        .builder()
        .issuer("self")
        .issuedAt(currentInstant)
        .expiresAt(currentInstant.plus(expiration))
        .subject(account.email)
        .claim("scope", scope)
        .build()
    return jwtEncoder.encode(JwtEncoderParameters.from(claims)).tokenValue
}
```

The roles were previously saved in Spring's context using `GrantedAuthority`s granted by Spring Security. They are serialized and then included in the `scope` claim.

- #### `refreshAccessToken(refreshToken)`

This method takes a refresh token and, after validating it, generates a new access token according to the account provided in the refresh token.

This is the current implementation:

```kotlin
fun refreshAccessToken(refreshToken: String): String {
    val jwt =
        try {
            jwtDecoder.decode(refreshToken)
        } catch (e: Exception) {
            throw InvalidBearerTokenException(ErrorMessages.invalidRefreshToken)
        }
    if (jwt.expiresAt?.isBefore(Instant.now()) != false) {
        throw InvalidBearerTokenException(ErrorMessages.expiredRefreshToken)
    }
    val account = accountService.getAccountByEmail(jwt.subject)
    return generateAccessToken(account)
}
```

- #### `getAuthorities(account)`

This method is used to convert the list of the account's roles into a format that is well understood by Spring Security.

## Configuration
