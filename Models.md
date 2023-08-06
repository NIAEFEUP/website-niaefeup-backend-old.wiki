Models play a fundamental role in managing and organizing data. They represent the application's core data entities, acting as a bridge between the application's database and the user interface (e.g. projects, accounts, etc.). They encapsulate data attributes and methods to interact with the data, ensuring a structured and consistent approach to data handling.

In Spring Boot, these models are automatically modeled to a pre-configured database. In our project, we use Spring Data JPA with a relational database (SQL), which is all we need to know when designing our model. We can then configure any well-known SQL database and Spring will handle the rest!

For development, an H2 database is used and persisted in a file specified in `application.properties`.

## Contents

- <a href="#entities">Entities</a>
- <a href="#validation">Validation</a>
- <a href="#relationships">Relationships</a>
- <a href="#json-management">JSON Management</a>
- <a href="#embeddables-and-converters">Embeddables and Converters</a>

## Entities

Entities represent the application's core objects that represent real-world entities or concepts in the website's domain. In Spring, they are simple classes (POJOS) annotated with `@Entity`. They typically contain only the entity's properties, annotations related to validation, database or JSON modeling, and sometimes simple methods helping to interact with that entity.

## Validation

## Relationships

## JSON Management

## Embeddables and Converters