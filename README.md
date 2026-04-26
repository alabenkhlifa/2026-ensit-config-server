# config-server

Centralized configuration for the **ENSIT — Microservices Architecture** course.

Backed by a Git repository containing one `.properties` file per service.

## Source monolith

The reference monolith you are splitting from:

- Repository: <https://github.com/alabenkhlifa/SOA>
- Branch: [`split_by_domain`](https://github.com/alabenkhlifa/SOA/tree/split_by_domain)

## Tech stack

- Java 17
- Spring Boot 3.4
- Spring Cloud Config Server 2024.0
- Gradle (Kotlin DSL)

## Prerequisites

- JDK 17

## Run

```bash
./gradlew bootRun
```

Default port: `8888`

Backing config repo: <https://github.com/alabenkhlifa/2026-ensit-config-repo>

## Build & test

```bash
./gradlew build
```

---

> Work the problem yourself. The point of the course is the design — not the code.
