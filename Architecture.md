The project is being developed using the [Spring Boot](https://spring.io/projects/spring-boot) framework and the [Kotlin](https://kotlinlang.org) programming language. That said, the architecture is mainly inspired by the community standards regarding those two technologies.

## Contents

- <a href="#layered-architecture">Layered Architecture</a>
- <a href="#project-structure">Project Structure</a>

## Layered Architecture

The project architecture follows a **layered** approach, which is essential for understanding its structure and implementation. This section aims to provide an explanation of this approach and how it is implemented. For a more in-depth understanding of the design decisions made, please refer to [this article](https://www.petrikainulainen.net/software-development/design/understanding-spring-web-application-architecture-the-classic-way/).

The diagram below illustrates the various layers employed in the architecture, highlighting the ones that are exposed to the public through the API. Subsequently, we will delve into a comprehensive explanation of each layer.

![architecture-diagram](https://github.com/NIAEFEUP/website-niaefeup-backend/assets/55768934/21961cf0-a3eb-492d-ab6d-5e2f91395e97)

#### Web Layer
#### Services
#### Repositories
#### Models
#### Data Transfer Objects (DTOs)

## Project Structure

- `src/main`
  - `backend/` - Contains all the source code (excluding tests and resources)
    - `config/` - Configuration classes used at boot (more in [[Configuration]])
    - `controller/` - Methods that register endpoints for the app (more in [[Controllers]])
    - `model/` - Database entity models (Spring Data JPA entities, more in [[Models]])
    - `dto/` - Data Transfer Objects for creating and modifying entities
    - `repository/` - Data access layer methods (Spring Data repositories)
    - `service/` - Business logic for the controllers
    - `utils/` - Auxiliary packages used in the project
      - `extensions/` - [Extension functions](https://kotlinlang.org/docs/extensions.html) used throughout the project
      - `validation/` - Custom validations used across the different models
  - `resources/` - All assets and static files needed, including static configurations
- `src/test/` - Self-explanatory: unit tests, functional (end-to-end) tests, etc.  (more in [[Unit Testing]] and [[Integration Testing]])

It's also important to note that the API documentation is written and generated when implementing/running integration tests.