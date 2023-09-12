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

Our authentication implementation relies on [Spring Security](https://docs.spring.io/spring-security/reference/index.html), a highly customizable authentication and access-control framework that provides significant help in implementing JWT authentication, saving both effort and potential security concerns.

The key authentication-related methods reside in the `AuthService`. Below, we will provide a detailed explanation of some of these methods and demonstrate how they leverage Spring Security to accomplish their objectives:

- #### `authenticate(email, password)`

This method, as its name suggests, is employed during the user authentication process using their email and password. In practice, its purpose is to verify the provided credentials, and if they are valid, it records the authentication in Spring's context and returns the corresponding user account. The `getAuthorities()` method will be explained below.

The current implementation is as follows:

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

This method generates a JWT based on the provided account and expiration time. If it's a refresh token, it excludes information about the account's roles.

The current implementation is as follows:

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

The roles were previously stored in Spring's context through `GrantedAuthority`s granted by Spring Security. These roles are serialized and subsequently included in the `scope` claim.

- #### `refreshAccessToken(refreshToken)`

This method accepts a refresh token, validates it, and then generates a new access token based on the account information provided within the refresh token.

The current implementation is as follows:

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

This method serves to transform the list of roles associated with the provided account into a format that Spring Security can interpret. It accomplishes this by serializing all the roles into a space-separated format and converting them into [SimpleGrantedAuthority](https://docs.spring.io/spring-security/site/docs/4.0.x/apidocs/org/springframework/security/core/authority/SimpleGrantedAuthority.html) instances.

The current implementation is as follows:

```kotlin
private fun generateAuthorities(account: Account): List<GrantedAuthority> {
    return account.roles.map {
        it.toString().split(" ")
    }
    .flatten()
    .distinct()
    .map {
        SimpleGrantedAuthority(it)
    }
}
```

## Configuration
