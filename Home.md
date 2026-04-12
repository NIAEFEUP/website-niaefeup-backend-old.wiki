# Website NIAEFEUP - Backend Documentation

Welcome to the NIAEFEUP Backend Documentation!

This documentation is meant to be a guide for the development of the NIAEFEUP Backend, and is meant to be used by the developers of the project.

The project is being developed using the [Spring Boot](https://spring.io/projects/spring-boot) framework and the [Kotlin](https://kotlinlang.org) programming language.

## Contents

- <a href="#development-setup">Development Setup</a>

## Development Setup

### Prerequisites

- [Java JDK 17+](https://www.java.com/)
- [Gradle 7.5+](https://gradle.org/)
- [Docker](https://www.docker.com/) (required for the local PostgreSQL database and mail server)

### Environment Configuration

Copy the example env file and fill in the required values:

```bash
cp .env.example .env.local
```

`.env.local` is loaded automatically by Spring Boot at startup (via `spring.config.import` in `application.properties`). It holds secrets that are not profile-specific — JWT keys, mail credentials, upload config, etc. The database credentials for `dev` are already set in `application-dev.properties` and do not need to be added here.

> **Note:** Never commit `.env.local` — it is already listed in `.gitignore`.

### Database Setup

The project uses **PostgreSQL** for both development and production. A `docker-compose.yml` is provided to spin up a local PostgreSQL instance (and a [Mailpit](https://github.com/axllent/mailpit) mail-catcher for email testing).

Start the services with:

```bash
docker compose up -d
```

This starts:
- A PostgreSQL 16 container on port `5432` (database: `niaefeup`, user: `niaefeup_user`, password: `dev_password`)
- A Mailpit SMTP server on port `1025` with a web UI at `http://localhost:8025`

To stop them:

```bash
docker compose down
```

> **Note:** Database data is persisted in a Docker volume (`db_data`). To wipe it, run `docker compose down -v`.

### Spring Profiles

The project uses Spring profiles to separate environment configurations:

| Profile | File | When to use |
|---------|------|-------------|
| `dev` (default) | `application-dev.properties` | Local development — connects to the Docker PostgreSQL instance |
| `prod` | `application-prod.properties` | Production — all database credentials are injected via environment variables |

The active profile defaults to `dev` (set in `application.properties`). You do not need to change this for local development.

### Running

#### With IntelliJ

Simply load the Gradle project and run the application. Make sure Docker is running and `docker compose up -d` has been executed first.

For automatic restart to fire up every time a source file changes, make sure that `Build project automatically` under `File | Settings | Build, Execution, Deployment | Compiler` is checked. If needed, also check `Allow auto-make to start event if developed application is currently running` under `File | Settings | Advanced Settings`.

#### With the command line

Make sure Docker is running and the services are up, then:

```bash
./gradlew bootRun
```

### Linting

We use [`ktlint`](https://ktlint.github.io/) to ensure a consistent coding style according to the community standards, through a [Gradle plugin](https://github.com/jlleitschuh/ktlint-gradle).

To make your life easier, we recommend turning on `Reformat code` and `Optimize imports` under `Settings -> Tools -> Actions on Save`. Additionally, you should go to `Settings -> Editor -> Code Style -> Kotlin -> Imports` and disable wildcard imports (use single name import for all options and remove all `Packages to Use Import with '*'`.

#### With IntelliJ
Although IntelliJ does not provide linting suggestions for Kotlin out of the box, you can use a [third-party plugin](https://plugins.jetbrains.com/plugin/15057-ktlint-unofficial-/) to run the linter at real time.

#### With the command line
You can fire up the analysis yourself by running in your shell:

```bash
./gradlew ktlintCheck
```

You can fix the lint automatically by running in your shell:

```bash
./gradlew ktlintFormat
```

#### With a git hook

You can setup a local precommit [git hook](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) for lint analysis running a Gradle task provided by the used linting plugin:

```bash
./gradlew addKtlintCheckGitPreCommitHook
```

Or even an auto-format hook, if that is your thing:

```bash
./gradlew addKtlintFormatGitPreCommitHook
```

### Testing

Tests run against a real PostgreSQL instance managed by [Testcontainers](https://testcontainers.com/). Testcontainers automatically starts a disposable PostgreSQL container for the duration of the test suite — no manual setup required.

> **Note:** Docker must be running and accessible to run the integration tests. If Docker is unavailable or the Docker API version is incompatible with the Java Docker client (minimum API version 1.40), integration tests that require a container will be **skipped** rather than failing the entire suite.

#### With IntelliJ

Run the test suite as usual, selecting the respective task for running.

#### With the command line

Run the following command in your shell:

```bash
./gradlew test
```
