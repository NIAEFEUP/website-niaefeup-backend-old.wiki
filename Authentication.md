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

## Configuration
