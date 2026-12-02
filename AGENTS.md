# Agent Guide — ddm-starter-notifications

## Overview

This is a Spring Boot auto-configuration starter library (not a runnable application). It provides a `UserNotificationFacade` bean that downstream services inject to send notification messages to Kafka.

## Requirements

- Java 21
- Spring Boot 4.1.x
- Maven

## Build commands

```bash
mvn clean test                 # compile + run all tests (1 unit test)
mvn clean package              # build and run tests
mvn clean package -DskipTests  # package without tests
mvn clean compile              # compile only
```

Tests use JUnit 5 + Mockito only — no Spring context, no Kafka broker needed.

## Project structure

```
src/main/java/.../starter/notifications/
  NotificationsAutoConfiguration.java      # auto-config entry, active when KafkaAutoConfiguration is present
  NotificationsComponentScanConfiguration.java
  facade/
    UserNotificationFacade.java            # interface
    UserKafkaNotificationFacade.java       # Kafka-backed implementation
  producer/
    NotificationProducer.java              # sends to Kafka topic via KafkaTemplate
src/main/resources/
  META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
  application.yml                          # Kafka producer/topic defaults for consuming services
```

## Key dependencies

- `ddm-starter-kafka` — internal Kafka abstraction (`KafkaProperties`, `KafkaAutoConfiguration`); `1.0.0-SNAPSHOT` from internal Nexus at `nexus-ce-ci.amdd-azd.projects.epam.com`
- `ddm-notification-service-api` — `UserNotificationMessageDto` and related DTOs; `1.0.0-SNAPSHOT` from internal Nexus (TODO: this starter should not depend on a service)

## What to know before making changes

- **No Spring context in tests** — `NotificationProducerTest` uses `@ExtendWith(MockitoExtension.class)` only. Keep tests pure unit tests.
- **Lombok annotation processors** — Lombok 1.18.46 (from Spring Boot BOM). Must be declared in `maven-compiler-plugin` `annotationProcessorPaths` (required by maven-compiler-plugin 3.15.0). Do not remove this configuration.
- **Auto-configuration registration** — `NotificationsAutoConfiguration` is registered in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. Any new auto-configuration class must be added there.
- **Conditional activation** — the starter activates only when `com.epam.digital.data.platform.starter.kafka.KafkaAutoConfiguration` is on the context (`@ConditionalOnBean`).
- **No logback** — `spring-boot-starter-logging` is excluded from `spring-boot-starter`. Do not add logback back; consuming services provide their own logging backend.

## Spring Boot version

Spring Boot 4.1.x (Spring Framework 7, Java 21). The `spring-boot.version` property is **not** defined locally — it is inherited from `spring-boot-starter-parent`.

## Kafka topic

The producer resolves the topic name from `kafkaProperties.getTopics().get("user-notifications")`. Default topic name is `user-notifications` (configurable via `data-platform.kafka.topics.user-notifications`).

## Common tasks

**Add a new notification channel** — implement `UserNotificationFacade`, annotate with `@Component`, add any required producer logic.

**Change topic resolution** — `NotificationProducer` resolves `kafkaProperties.getTopics().get("user-notifications")`. The key can be made configurable, but coordinate with `ddm-starter-kafka` properties.

**Add a dependency** — prefer versions managed by the Spring Boot BOM. If adding a version override in `dependencyManagement`, use a local property (not `${spring-boot.version}` which is provided by the parent and cannot be overridden locally without breaking the parent version).
