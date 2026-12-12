# Example CRUD Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build `example-crud`, a clean, production-style Spring Boot 4.2.0 basic CRUD template (`Category` & `Product`) aligned with `sesisatu`–`sesisepuluh` conventions.

**Architecture:** Flat package-by-feature layout (`common`, `category`, `product`) with Lombok JPA entities (`@Getter`, `@NoArgsConstructor(access = PROTECTED)`, no public `@Setter`), `JpaRepository` + `JpaSpecificationExecutor` + `@EntityGraph` anti-N+1 queries, `@Transactional(readOnly = true)` services, nested Java `record` DTOs with Jakarta Validation, `PageResponse<T>` pagination, `ProblemDetail` RFC 7807/9457 error handling with `CorrelationIdFilter`, and PostgreSQL + Flyway (`ddl-auto: validate`).

**Tech Stack:** Java 25, Spring Boot 4.2.0 (`webmvc`, `data-jpa`, `validation`, `flyway`, `docker-compose`), PostgreSQL 17, Lombok, Springdoc OpenAPI `3.2.1`, JUnit 5, Mockito, `@WebMvcTest`, Testcontainers PostgreSQL, `maven-failsafe-plugin`.

**Spec:** [2026-12-11-example-crud-design.md](../../specs/2026-12-11-example-crud-design.md)

## Global Constraints

- Target directory: `example-crud/` (`c:\belajar-spring\hacktiv8\example-crud`)
- Java version: `25`; Spring Boot parent: `4.2.0`; Springdoc OpenAPI: `3.2.1`
- Base package: `id.autochem.examplecrud`
- Lombok enabled (`@Getter`, `@NoArgsConstructor(access = AccessLevel.PROTECTED)`, `@RequiredArgsConstructor`, `@Slf4j`); **no public `@Setter` on entities**
- PostgreSQL + Flyway (`spring.jpa.hibernate.ddl-auto=validate`, `spring.jpa.open-in-view=false`)
- Flyway script naming: `V<seq>_<DDMMYYYY>_<HHMM>__<description>.sql`
- DTOs must be Java `record` types; pagination responses must use `PageResponse<T>`
- Errors must return `ProblemDetail` (`application/problem+json`) with `correlationId` and `timestamp`
- **NO AUTO-COMMIT:** Do not execute `git commit` or `git push` unless explicitly requested by the user

---

## File Structure

| File | Responsibility |
|---|---|
| `example-crud/pom.xml` | Maven build, Spring Boot 4.2.0, Java 25, Lombok, PostgreSQL, Flyway, Springdoc, Failsafe |
| `example-crud/mvnw`, `mvnw.cmd`, `.mvn/wrapper/maven-wrapper.properties` | Maven wrapper copied from `sesitujuh` |
| `example-crud/compose.yaml` | Local PostgreSQL 17 container for Spring Boot Docker Compose |
| `example-crud/src/main/resources/application.yaml` | Datasource, JPA `validate`, `open-in-view: false`, Flyway, Springdoc, MDC logging |
| `example-crud/src/main/resources/db/migration/V1_11122026_1650__init_schema.sql` | `category` and `product` DDL, constraints, and indexes |
| `example-crud/src/main/resources/db/migration/V2_11122026_1651__seed_master_data.sql` | Seed categories and products |
| `example-crud/src/main/java/id/autochem/examplecrud/ExampleCrudApplication.java` | Spring Boot entry point |
| `example-crud/src/main/java/id/autochem/examplecrud/common/PageResponse.java` | Stable pagination wrapper record |
| `example-crud/src/main/java/id/autochem/examplecrud/common/NotFoundException.java` | 404 domain exception |
| `example-crud/src/main/java/id/autochem/examplecrud/common/DuplicateResourceException.java` | 409 conflict exception |
| `example-crud/src/main/java/id/autochem/examplecrud/common/BusinessRuleException.java` | 422 business invariant exception |
| `example-crud/src/main/java/id/autochem/examplecrud/common/CorrelationIdFilter.java` | `X-Correlation-Id` filter + MDC binder |
| `example-crud/src/main/java/id/autochem/examplecrud/common/GlobalExceptionHandler.java` | RFC 7807/9457 `ProblemDetail` handler |
| `example-crud/src/main/java/id/autochem/examplecrud/category/Category.java` | `Category` JPA entity |
| `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryRepository.java` | `Category` Spring Data JPA + Specification repository |
| `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryDtos.java` | Nested request/response records + `Response.from` |
| `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryService.java` | Transactional CRUD + delete guard |
| `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryController.java` | REST controller `/api/v1/categories` + OpenAPI docs |
| `example-crud/src/main/java/id/autochem/examplecrud/product/Product.java` | `Product` JPA entity with lazy `ManyToOne` to `Category` |
| `example-crud/src/main/java/id/autochem/examplecrud/product/ProductRepository.java` | `Product` repository with `@EntityGraph` anti-N+1 queries |
| `example-crud/src/main/java/id/autochem/examplecrud/product/ProductDtos.java` | Nested request/response records + `Response.from` |
| `example-crud/src/main/java/id/autochem/examplecrud/product/ProductService.java` | Transactional CRUD + active-category invariant |
| `example-crud/src/main/java/id/autochem/examplecrud/product/ProductController.java` | REST controller `/api/v1/products` + OpenAPI docs |
| `example-crud/README.md` | Quickstart, endpoints, and verification commands |
| `example-crud/src/test/java/id/autochem/examplecrud/TestcontainersConfiguration.java` | Shared `@ServiceConnection` PostgreSQL 17 container |
| `example-crud/src/test/java/id/autochem/examplecrud/MigrationIT.java` | Flyway & JPA schema validation integration test |
| `example-crud/src/test/java/id/autochem/examplecrud/common/GlobalExceptionHandlerTest.java` | `@WebMvcTest` for `ProblemDetail` responses & correlation header |
| `example-crud/src/test/java/id/autochem/examplecrud/category/CategoryServiceTest.java` | Unit tests for `CategoryService` |
| `example-crud/src/test/java/id/autochem/examplecrud/category/CategoryControllerTest.java` | `@WebMvcTest` for `/api/v1/categories` |
| `example-crud/src/test/java/id/autochem/examplecrud/product/ProductServiceTest.java` | Unit tests for `ProductService` |
| `example-crud/src/test/java/id/autochem/examplecrud/product/ProductControllerTest.java` | `@WebMvcTest` for `/api/v1/products` |
| `example-crud/src/test/java/id/autochem/examplecrud/api/CategoryApiIT.java` | End-to-end HTTP + DB test for categories |
| `example-crud/src/test/java/id/autochem/examplecrud/api/ProductApiIT.java` | End-to-end HTTP + DB test for products + anti-N+1 |

---

### Task 1: Project Scaffold, Flyway Schema & Application Boot

**Files:**
- Create: `example-crud/pom.xml`
- Copy from `sesitujuh`: `example-crud/mvnw`, `example-crud/mvnw.cmd`, `example-crud/.mvn/wrapper/maven-wrapper.properties`
- Create: `example-crud/compose.yaml`
- Create: `example-crud/src/main/resources/application.yaml`
- Create: `example-crud/src/main/resources/db/migration/V1_11122026_1650__init_schema.sql`
- Create: `example-crud/src/main/resources/db/migration/V2_11122026_1651__seed_master_data.sql`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/ExampleCrudApplication.java`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/common/PageResponse.java`
- Test: `example-crud/src/test/java/id/autochem/examplecrud/TestcontainersConfiguration.java`
- Test: `example-crud/src/test/java/id/autochem/examplecrud/MigrationIT.java`

**Interfaces:**
- Produces:
  - `id.autochem.examplecrud.common.PageResponse<T>` (`PageResponse.of(Page<T>)`)
  - `id.autochem.examplecrud.TestcontainersConfiguration`
  - Flyway tables `category` and `product`

- [ ] **Step 1: Scaffold Maven build, wrapper, compose, and test files**

Copy Maven wrapper from `sesitujuh` in PowerShell (from `c:\belajar-spring\hacktiv8`):
```powershell
New-Item -ItemType Directory -Force -Path example-crud\.mvn\wrapper | Out-Null
Copy-Item sesitujuh\mvnw, sesitujuh\mvnw.cmd -Destination example-crud\
Copy-Item sesitujuh\.mvn\wrapper\maven-wrapper.properties -Destination example-crud\.mvn\wrapper\
```

Create `example-crud/pom.xml`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.2.0</version>
        <relativePath/>
    </parent>
    <groupId>id.autochem</groupId>
    <artifactId>example-crud</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>example-crud</name>
    <description>Efficient Spring Boot CRUD reference aligned with sesisatu-sesisepuluh</description>

    <properties>
        <java.version>25</java.version>
        <springdoc.version>3.2.1</springdoc.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-flyway</artifactId>
        </dependency>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-database-postgresql</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>${springdoc.version}</version>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-docker-compose</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-testcontainers</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>testcontainers-postgresql</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>testcontainers-junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-failsafe-plugin</artifactId>
                <executions>
                    <execution>
                        <goals>
                            <goal>integration-test</goal>
                            <goal>verify</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <executions>
                    <execution>
                        <id>default-compile</id>
                        <phase>compile</phase>
                        <goals>
                            <goal>compile</goal>
                        </goals>
                        <configuration>
                            <annotationProcessorPaths>
                                <path>
                                    <groupId>org.projectlombok</groupId>
                                    <artifactId>lombok</artifactId>
                                </path>
                            </annotationProcessorPaths>
                        </configuration>
                    </execution>
                    <execution>
                        <id>default-testCompile</id>
                        <phase>test-compile</phase>
                        <goals>
                            <goal>testCompile</goal>
                        </goals>
                        <configuration>
                            <annotationProcessorPaths>
                                <path>
                                    <groupId>org.projectlombok</groupId>
                                    <artifactId>lombok</artifactId>
                                </path>
                            </annotationProcessorPaths>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

Create `example-crud/src/test/java/id/autochem/examplecrud/TestcontainersConfiguration.java`:
```java
package id.autochem.examplecrud;

import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.springframework.context.annotation.Bean;
import org.testcontainers.postgresql.PostgreSQLContainer;

@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfiguration {

    @Bean
    @ServiceConnection
    PostgreSQLContainer postgres() {
        return new PostgreSQLContainer("postgres:17-alpine");
    }
}
```

Create `example-crud/src/test/java/id/autochem/examplecrud/MigrationIT.java`:
```java
package id.autochem.examplecrud;

import org.flywaydb.core.Flyway;
import org.flywaydb.core.api.MigrationInfo;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.annotation.Import;
import org.springframework.jdbc.core.JdbcTemplate;

import java.util.Arrays;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@Import(TestcontainersConfiguration.class)
class MigrationIT {

    @Autowired Flyway flyway;
    @Autowired JdbcTemplate jdbc;

    @Test
    void all_migrations_applied_and_seed_data_loaded() {
        assertThat(flyway.info().pending()).isEmpty();
        assertThat(Arrays.stream(flyway.info().applied()).map(MigrationInfo::getScript))
                .isNotEmpty()
                .allMatch(script -> script.matches("V\\d+_\\d{8}_\\d{4}__[a-z0-9_]+\\.sql"));

        Integer categoryCount = jdbc.queryForObject("SELECT count(*) FROM category", Integer.class);
        Integer productCount = jdbc.queryForObject("SELECT count(*) FROM product", Integer.class);
        assertThat(categoryCount).isGreaterThanOrEqualTo(3);
        assertThat(productCount).isGreaterThanOrEqualTo(4);
    }
}
```

- [ ] **Step 2: Run integration test to verify it fails before application/migrations exist**

Run from `example-crud`: `.\mvnw.cmd verify -Dit.test=MigrationIT`
Expected: FAIL because `ExampleCrudApplication`, `application.yaml`, and Flyway SQL files do not exist yet.

- [ ] **Step 3: Write `compose.yaml`, `application.yaml`, Flyway migrations, `ExampleCrudApplication`, and `PageResponse`**

Create `example-crud/compose.yaml`:
```yaml
services:
  postgres:
    image: 'postgres:17-alpine'
    environment:
      - 'POSTGRES_DB=example_crud'
      - 'POSTGRES_USER=postgres'
      - 'POSTGRES_PASSWORD=password'
    ports:
      - '5432'
```

Create `example-crud/src/main/resources/application.yaml`:
```yaml
spring:
  application:
    name: example-crud
  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/example_crud}
    username: ${DB_USERNAME:postgres}
    password: ${DB_PASSWORD:password}
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        format_sql: true
  data:
    web:
      pageable:
        max-page-size: 100
  flyway:
    enabled: true
    locations: classpath:db/migration

springdoc:
  api-docs:
    path: /v3/api-docs
  swagger-ui:
    path: /swagger-ui
    operations-sorter: method
    tags-sorter: alpha
    try-it-out-enabled: true
    display-request-duration: true
  default-produces-media-type: application/json

logging:
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%X{correlationId:-}] %logger{25} : %msg%n"
```

Create `example-crud/src/main/resources/db/migration/V1_11122026_1650__init_schema.sql`:
```sql
CREATE TABLE category (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    code        VARCHAR(20)  NOT NULL UNIQUE,
    name        VARCHAR(120) NOT NULL,
    description VARCHAR(255),
    active      BOOLEAN      NOT NULL DEFAULT TRUE,
    version     BIGINT       NOT NULL DEFAULT 0,
    created_at  TIMESTAMPTZ  NOT NULL,
    updated_at  TIMESTAMPTZ  NOT NULL
);

CREATE INDEX idx_category_active_code ON category (active, code);

CREATE TABLE product (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku         VARCHAR(30)    NOT NULL UNIQUE,
    name        VARCHAR(150)   NOT NULL,
    description VARCHAR(500),
    price       NUMERIC(19, 2) NOT NULL CHECK (price >= 0),
    stock       INTEGER        NOT NULL DEFAULT 0 CHECK (stock >= 0),
    category_id BIGINT         NOT NULL REFERENCES category (id),
    active      BOOLEAN        NOT NULL DEFAULT TRUE,
    version     BIGINT         NOT NULL DEFAULT 0,
    created_at  TIMESTAMPTZ    NOT NULL,
    updated_at  TIMESTAMPTZ    NOT NULL
);

CREATE INDEX idx_product_category_id ON product (category_id);
CREATE INDEX idx_product_active_name ON product (active, name);
```

Create `example-crud/src/main/resources/db/migration/V2_11122026_1651__seed_master_data.sql`:
```sql
INSERT INTO category (code, name, description, active, version, created_at, updated_at)
VALUES
    ('CHEM-SOLV', 'Solvents', 'Industrial solvents and diluents', TRUE, 0, NOW(), NOW()),
    ('CHEM-ACID', 'Acids & Bases', 'Laboratory and process acids/alkalis', TRUE, 0, NOW(), NOW()),
    ('PKG-DRUM',  'Packaging Drums', 'HDPE and steel storage containers', TRUE, 0, NOW(), NOW());

INSERT INTO product (sku, name, description, price, stock, category_id, active, version, created_at, updated_at)
VALUES
    ('SOLV-IPA-20L', 'Isopropyl Alcohol 99% (20L)', 'Technical grade IPA in HDPE jerrycan', 425000.00, 40,
        (SELECT id FROM category WHERE code = 'CHEM-SOLV'), TRUE, 0, NOW(), NOW()),
    ('SOLV-ACE-200L', 'Acetone Industrial (200L)', 'Bulk acetone drum', 3150000.00, 12,
        (SELECT id FROM category WHERE code = 'CHEM-SOLV'), TRUE, 0, NOW(), NOW()),
    ('ACID-CIT-25KG', 'Citric Acid Anhydrous (25kg)', 'Food-grade citric acid powder', 610000.00, 25,
        (SELECT id FROM category WHERE code = 'CHEM-ACID'), TRUE, 0, NOW(), NOW()),
    ('PKG-HDPE-200', 'HDPE Blue Drum 200L', 'UN-certified chemical drum', 380000.00, 60,
        (SELECT id FROM category WHERE code = 'PKG-DRUM'), TRUE, 0, NOW(), NOW());
```

Create `example-crud/src/main/java/id/autochem/examplecrud/ExampleCrudApplication.java`:
```java
package id.autochem.examplecrud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ExampleCrudApplication {

    public static void main(String[] args) {
        SpringApplication.run(ExampleCrudApplication.class, args);
    }
}
```

Create `example-crud/src/main/java/id/autochem/examplecrud/common/PageResponse.java`:
```java
package id.autochem.examplecrud.common;

import org.springframework.data.domain.Page;

import java.util.List;

public record PageResponse<T>(
        List<T> content,
        int page,
        int size,
        long totalElements,
        int totalPages) {

    public static <T> PageResponse<T> of(Page<T> page) {
        return new PageResponse<>(
                page.getContent(),
                page.getNumber(),
                page.getSize(),
                page.getTotalElements(),
                page.getTotalPages());
    }
}
```

- [ ] **Step 4: Run `MigrationIT` to verify schema & boot pass**

Run from `example-crud`: `.\mvnw.cmd verify -Dit.test=MigrationIT`
Expected: PASS (Flyway applies `V1` and `V2`, Spring Boot context boots cleanly).

- [ ] **Step 5: Verify implementation**

Check that `category` and `product` seed rows are verified and `PageResponse` compiles cleanly.

---

### Task 2: Common Web Infrastructure (`CorrelationIdFilter`, Exceptions, `GlobalExceptionHandler`)

**Files:**
- Create: `example-crud/src/main/java/id/autochem/examplecrud/common/NotFoundException.java`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/common/DuplicateResourceException.java`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/common/BusinessRuleException.java`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/common/CorrelationIdFilter.java`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/common/GlobalExceptionHandler.java`
- Test: `example-crud/src/test/java/id/autochem/examplecrud/common/GlobalExceptionHandlerTest.java`

**Interfaces:**
- Produces:
  - `NotFoundException(String message)` -> HTTP `404`
  - `DuplicateResourceException(String message)` -> HTTP `409`
  - `BusinessRuleException(String message)` -> HTTP `422` (`HttpStatus.UNPROCESSABLE_CONTENT`)
  - `CorrelationIdFilter` (`HEADER = "X-Correlation-Id"`, `MDC_KEY = "correlationId"`)
  - `GlobalExceptionHandler` (`ProblemDetail` with `correlationId`, `timestamp`, `errors` on 400)

- [ ] **Step 1: Write the failing `@WebMvcTest` for `GlobalExceptionHandler` and `CorrelationIdFilter`**

Create `example-crud/src/test/java/id/autochem/examplecrud/common/GlobalExceptionHandlerTest.java`:
```java
package id.autochem.examplecrud.common;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import org.junit.jupiter.api.Test;
import org.mockito.Mockito;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.data.core.PropertyReferenceException;
import org.springframework.http.MediaType;
import org.springframework.orm.ObjectOptimisticLockingFailureException;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

import static org.hamcrest.Matchers.containsString;
import static org.hamcrest.Matchers.notNullValue;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.header;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(GlobalExceptionHandlerTest.StubController.class)
@Import({GlobalExceptionHandler.class, CorrelationIdFilter.class})
class GlobalExceptionHandlerTest {

    @Autowired MockMvc mvc;

    @RestController
    static class StubController {
        record SampleReq(@NotBlank String name) {}

        @PostMapping("/stub/validate")
        void validate(@Valid @RequestBody SampleReq req) {}

        @GetMapping("/stub/not-found")
        void notFound() {
            throw new NotFoundException("Item 99 not found");
        }

        @GetMapping("/stub/duplicate")
        void duplicate() {
            throw new DuplicateResourceException("Code ABC already exists");
        }

        @GetMapping("/stub/rule")
        void rule() {
            throw new BusinessRuleException("Category is inactive");
        }

        @GetMapping("/stub/optimistic")
        void optimistic() {
            throw new ObjectOptimisticLockingFailureException("Product", 1L);
        }

        @GetMapping("/stub/bad-sort")
        void badSort() {
            PropertyReferenceException ex = Mockito.mock(PropertyReferenceException.class);
            when(ex.getPropertyName()).thenReturn("unknownField");
            throw ex;
        }
    }

    @Test
    void validation_error_returns_400_with_errors_and_correlation_id() throws Exception {
        mvc.perform(post("/stub/validate")
                        .header(CorrelationIdFilter.HEADER, "req-123")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                { "name": "" }"""))
                .andExpect(status().isBadRequest())
                .andExpect(header().string(CorrelationIdFilter.HEADER, "req-123"))
                .andExpect(jsonPath("$.title").value("Validation failed"))
                .andExpect(jsonPath("$.errors[0]").value(containsString("name")))
                .andExpect(jsonPath("$.correlationId").value("req-123"))
                .andExpect(jsonPath("$.timestamp").value(notNullValue()));
    }

    @Test
    void not_found_returns_404_problem_detail() throws Exception {
        mvc.perform(get("/stub/not-found"))
                .andExpect(status().isNotFound())
                .andExpect(header().exists(CorrelationIdFilter.HEADER))
                .andExpect(jsonPath("$.detail").value("Item 99 not found"))
                .andExpect(jsonPath("$.correlationId").value(notNullValue()));
    }

    @Test
    void duplicate_and_optimistic_lock_return_409() throws Exception {
        mvc.perform(get("/stub/duplicate"))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.detail").value("Code ABC already exists"));

        mvc.perform(get("/stub/optimistic"))
                .andExpect(status().isConflict());
    }

    @Test
    void business_rule_returns_422_and_invalid_sort_returns_400() throws Exception {
        mvc.perform(get("/stub/rule"))
                .andExpect(status().isUnprocessableContent())
                .andExpect(jsonPath("$.detail").value("Category is inactive"));

        mvc.perform(get("/stub/bad-sort"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.detail").value(containsString("unknownField")));
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run from `example-crud`: `.\mvnw.cmd test -Dtest=GlobalExceptionHandlerTest`
Expected: FAIL with compilation error (exceptions, filter, and handler do not exist).

- [ ] **Step 3: Implement exceptions, `CorrelationIdFilter`, and `GlobalExceptionHandler`**

Create `example-crud/src/main/java/id/autochem/examplecrud/common/NotFoundException.java`:
```java
package id.autochem.examplecrud.common;

public class NotFoundException extends RuntimeException {
    public NotFoundException(String message) {
        super(message);
    }
}
```

Create `example-crud/src/main/java/id/autochem/examplecrud/common/DuplicateResourceException.java`:
```java
package id.autochem.examplecrud.common;

public class DuplicateResourceException extends RuntimeException {
    public DuplicateResourceException(String message) {
        super(message);
    }
}
```

Create `example-crud/src/main/java/id/autochem/examplecrud/common/BusinessRuleException.java`:
```java
package id.autochem.examplecrud.common;

public class BusinessRuleException extends RuntimeException {
    public BusinessRuleException(String message) {
        super(message);
    }
}
```

Create `example-crud/src/main/java/id/autochem/examplecrud/common/CorrelationIdFilter.java`:
```java
package id.autochem.examplecrud.common;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.MDC;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.Optional;
import java.util.UUID;
import java.util.regex.Pattern;

@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class CorrelationIdFilter extends OncePerRequestFilter {

    public static final String HEADER = "X-Correlation-Id";
    public static final String MDC_KEY = "correlationId";
    private static final Pattern SAFE_ID = Pattern.compile("[A-Za-z0-9._-]{1,64}");

    @Override
    protected void doFilterInternal(
            HttpServletRequest req,
            HttpServletResponse res,
            FilterChain chain) throws ServletException, IOException {
        String id = Optional.ofNullable(req.getHeader(HEADER))
                .filter(v -> SAFE_ID.matcher(v).matches())
                .orElseGet(() -> UUID.randomUUID().toString());
        MDC.put(MDC_KEY, id);
        res.setHeader(HEADER, id);
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.remove(MDC_KEY);
        }
    }
}
```

Create `example-crud/src/main/java/id/autochem/examplecrud/common/GlobalExceptionHandler.java`:
```java
package id.autochem.examplecrud.common;

import lombok.extern.slf4j.Slf4j;
import org.slf4j.MDC;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.data.core.PropertyReferenceException;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.orm.ObjectOptimisticLockingFailureException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

import java.time.Instant;
import java.util.List;
import java.util.stream.Stream;

@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(NotFoundException.class)
    ProblemDetail handleNotFound(NotFoundException ex) {
        return problem(HttpStatus.NOT_FOUND, "Resource not found", ex.getMessage());
    }

    @ExceptionHandler(DuplicateResourceException.class)
    ProblemDetail handleDuplicate(DuplicateResourceException ex) {
        return problem(HttpStatus.CONFLICT, "Duplicate resource", ex.getMessage());
    }

    @ExceptionHandler(BusinessRuleException.class)
    ProblemDetail handleBusinessRule(BusinessRuleException ex) {
        return problem(HttpStatus.UNPROCESSABLE_CONTENT, "Business rule violation", ex.getMessage());
    }

    @ExceptionHandler(ObjectOptimisticLockingFailureException.class)
    ProblemDetail handleOptimisticLock(ObjectOptimisticLockingFailureException ex) {
        return problem(HttpStatus.CONFLICT, "Concurrent update conflict",
                "Resource was modified by another request. Please refresh and retry.");
    }

    @ExceptionHandler(DataIntegrityViolationException.class)
    ProblemDetail handleDataIntegrity(DataIntegrityViolationException ex) {
        log.warn("Database constraint violation: {}", ex.getMostSpecificCause().getMessage());
        return problem(HttpStatus.CONFLICT, "Data conflict", "Request conflicts with existing data constraints");
    }

    @ExceptionHandler(PropertyReferenceException.class)
    ProblemDetail handleInvalidSort(PropertyReferenceException ex) {
        return problem(HttpStatus.BAD_REQUEST, "Invalid sort property",
                "Unknown sort property: " + ex.getPropertyName());
    }

    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    ProblemDetail handleTypeMismatch(MethodArgumentTypeMismatchException ex) {
        return problem(HttpStatus.BAD_REQUEST, "Invalid parameter",
                "Invalid value for parameter '" + ex.getName() + "'");
    }

    @ExceptionHandler(Exception.class)
    ProblemDetail handleUnexpected(Exception ex) {
        log.error("Unhandled exception", ex);
        return problem(HttpStatus.INTERNAL_SERVER_ERROR, "Internal server error",
                "An unexpected error occurred. Reference correlationId when reporting.");
    }

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex,
            HttpHeaders headers,
            HttpStatusCode status,
            WebRequest request) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        pd.setTitle("Validation failed");
        List<String> errors = Stream.concat(
                        ex.getBindingResult().getFieldErrors().stream()
                                .map(e -> e.getField() + ": " + e.getDefaultMessage()),
                        ex.getBindingResult().getGlobalErrors().stream()
                                .map(e -> e.getObjectName() + ": " + e.getDefaultMessage()))
                .sorted()
                .toList();
        pd.setProperty("errors", errors);
        return handleExceptionInternal(ex, pd, headers, status, request);
    }

    @Override
    protected ResponseEntity<Object> handleHttpMessageNotReadable(
            HttpMessageNotReadableException ex,
            HttpHeaders headers,
            HttpStatusCode status,
            WebRequest request) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST,
                "Malformed JSON request body or invalid field value");
        pd.setTitle("Malformed request");
        return handleExceptionInternal(ex, pd, headers, status, request);
    }

    @Override
    protected ResponseEntity<Object> handleExceptionInternal(
            Exception ex,
            Object body,
            HttpHeaders headers,
            HttpStatusCode statusCode,
            WebRequest request) {
        ResponseEntity<Object> response = super.handleExceptionInternal(ex, body, headers, statusCode, request);
        if (response != null && response.getBody() instanceof ProblemDetail pd) {
            enrich(pd);
        }
        return response;
    }

    private static ProblemDetail problem(HttpStatus status, String title, String detail) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(status, detail);
        pd.setTitle(title);
        return enrich(pd);
    }

    private static ProblemDetail enrich(ProblemDetail pd) {
        String correlationId = MDC.get(CorrelationIdFilter.MDC_KEY);
        if (correlationId != null) {
            pd.setProperty("correlationId", correlationId);
        }
        pd.setProperty("timestamp", Instant.now());
        return pd;
    }
}
```

- [ ] **Step 4: Run `GlobalExceptionHandlerTest` to verify it passes**

Run from `example-crud`: `.\mvnw.cmd test -Dtest=GlobalExceptionHandlerTest`
Expected: PASS (all 4 tests green).

- [ ] **Step 5: Verify implementation**

Verify `ProblemDetail` payloads include `correlationId` and `timestamp`, and `422` uses `HttpStatus.UNPROCESSABLE_CONTENT`.

---

### Task 3: Domain Entities & Repositories (`Category`, `Product`, Anti-N+1 Queries)

**Files:**
- Create: `example-crud/src/main/java/id/autochem/examplecrud/category/Category.java`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryRepository.java`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/product/Product.java`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/product/ProductRepository.java`
- Test: `example-crud/src/test/java/id/autochem/examplecrud/RepositoryPersistenceIT.java`

**Interfaces:**
- Produces:
  - `Category`: `Category.of(String code, String name, String description)`, `update(String name, String description)`, `deactivate()`, `activate()`, getters for `id`, `code`, `name`, `description`, `active`, `version`, `createdAt`, `updatedAt`
  - `CategoryRepository`: `boolean existsByCodeIgnoreCase(String code)` + `JpaRepository<Category, Long>` + `JpaSpecificationExecutor<Category>`
  - `Product`: `Product.of(String sku, String name, String description, BigDecimal price, int stock, Category category)`, `update(String name, String description, BigDecimal price, int stock, Category category)`, `deactivate()`, `activate()`, getters for `id`, `sku`, `name`, `description`, `price`, `stock`, `category`, `active`, `version`, `createdAt`, `updatedAt`
  - `ProductRepository`: `boolean existsBySkuIgnoreCase(String sku)`, `boolean existsByCategoryId(Long categoryId)`, `@EntityGraph(attributePaths = "category") Page<Product> findAll(Specification<Product> spec, Pageable pageable)`, `@EntityGraph(attributePaths = "category") Optional<Product> findWithCategoryById(Long id)`

- [ ] **Step 1: Write the failing persistence integration test**

Create `example-crud/src/test/java/id/autochem/examplecrud/RepositoryPersistenceIT.java`:
```java
package id.autochem.examplecrud;

import id.autochem.examplecrud.category.Category;
import id.autochem.examplecrud.category.CategoryRepository;
import id.autochem.examplecrud.product.Product;
import id.autochem.examplecrud.product.ProductRepository;
import org.hibernate.Hibernate;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.annotation.Import;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.jpa.domain.Specification;

import java.math.BigDecimal;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@Import(TestcontainersConfiguration.class)
class RepositoryPersistenceIT {

    @Autowired CategoryRepository categoryRepository;
    @Autowired ProductRepository productRepository;

    @Test
    void entity_graph_loads_category_without_lazy_initialization_outside_session() {
        Page<Product> page = productRepository.findAll(
                (Specification<Product>) (root, query, cb) -> cb.isTrue(root.get("active")),
                PageRequest.of(0, 10));

        assertThat(page.getContent()).isNotEmpty();
        assertThat(page.getContent())
                .allSatisfy(p -> {
                    assertThat(Hibernate.isInitialized(p.getCategory())).isTrue();
                    assertThat(p.getCategory().getCode()).isNotBlank();
                });
    }

    @Test
    void repositories_enforce_case_insensitive_uniqueness_and_category_usage_check() {
        assertThat(categoryRepository.existsByCodeIgnoreCase("chem-solv")).isTrue();
        assertThat(productRepository.existsBySkuIgnoreCase("solv-ipa-20l")).isTrue();

        Category category = categoryRepository.findAll().getFirst();
        assertThat(productRepository.existsByCategoryId(category.getId())).isTrue();

        Category unused = categoryRepository.save(Category.of("tmp-cat", "Temp", "Unused"));
        assertThat(unused.getCode()).isEqualTo("TMP-CAT");
        assertThat(productRepository.existsByCategoryId(unused.getId())).isFalse();
        categoryRepository.delete(unused);
    }

    @Test
    void product_normalizes_sku_and_updates_fields() {
        Category category = categoryRepository.findAll().getFirst();
        Product saved = productRepository.save(
                Product.of("tmp-sku-1", "Sample", "Desc", new BigDecimal("15000.00"), 5, category));

        assertThat(saved.getSku()).isEqualTo("TMP-SKU-1");
        assertThat(saved.isActive()).isTrue();
        assertThat(saved.getCreatedAt()).isNotNull();

        saved.update("Sample Renamed", "Updated", new BigDecimal("20000.00"), 10, category);
        saved.deactivate();
        Product updated = productRepository.save(saved);

        assertThat(updated.getName()).isEqualTo("Sample Renamed");
        assertThat(updated.isActive()).isFalse();
        productRepository.delete(updated);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run from `example-crud`: `.\mvnw.cmd verify -Dit.test=RepositoryPersistenceIT`
Expected: FAIL with compilation error (`Category`, `Product`, and repositories do not exist).

- [ ] **Step 3: Implement `Category`, `CategoryRepository`, `Product`, and `ProductRepository`**

Create `example-crud/src/main/java/id/autochem/examplecrud/category/Category.java`:
```java
package id.autochem.examplecrud.category;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.PrePersist;
import jakarta.persistence.PreUpdate;
import jakarta.persistence.Table;
import jakarta.persistence.Version;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;

import java.time.Instant;
import java.util.Locale;

@Entity
@Table(name = "category")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Category {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 20)
    private String code;

    @Column(nullable = false, length = 120)
    private String name;

    @Column(length = 255)
    private String description;

    @Column(nullable = false)
    private boolean active = true;

    @Version
    @Column(nullable = false)
    private Long version;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @Column(name = "updated_at", nullable = false)
    private Instant updatedAt;

    public static Category of(String code, String name, String description) {
        Category category = new Category();
        category.code = code.trim().toUpperCase(Locale.ROOT);
        category.name = name.trim();
        category.description = normalizeOptional(description);
        return category;
    }

    public void update(String name, String description) {
        this.name = name.trim();
        this.description = normalizeOptional(description);
    }

    public void deactivate() {
        this.active = false;
    }

    public void activate() {
        this.active = true;
    }

    @PrePersist
    void onCreate() {
        Instant now = Instant.now();
        this.createdAt = now;
        this.updatedAt = now;
    }

    @PreUpdate
    void onUpdate() {
        this.updatedAt = Instant.now();
    }

    private static String normalizeOptional(String value) {
        if (value == null) {
            return null;
        }
        String trimmed = value.trim();
        return trimmed.isEmpty() ? null : trimmed;
    }
}
```

Create `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryRepository.java`:
```java
package id.autochem.examplecrud.category;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;

public interface CategoryRepository extends JpaRepository<Category, Long>, JpaSpecificationExecutor<Category> {

    boolean existsByCodeIgnoreCase(String code);
}
```

Create `example-crud/src/main/java/id/autochem/examplecrud/product/Product.java`:
```java
package id.autochem.examplecrud.product;

import id.autochem.examplecrud.category.Category;
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.PrePersist;
import jakarta.persistence.PreUpdate;
import jakarta.persistence.Table;
import jakarta.persistence.Version;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.Locale;

@Entity
@Table(name = "product")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 30)
    private String sku;

    @Column(nullable = false, length = 150)
    private String name;

    @Column(length = 500)
    private String description;

    @Column(nullable = false, precision = 19, scale = 2)
    private BigDecimal price;

    @Column(nullable = false)
    private int stock;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "category_id", nullable = false)
    private Category category;

    @Column(nullable = false)
    private boolean active = true;

    @Version
    @Column(nullable = false)
    private Long version;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @Column(name = "updated_at", nullable = false)
    private Instant updatedAt;

    public static Product of(
            String sku,
            String name,
            String description,
            BigDecimal price,
            int stock,
            Category category) {
        Product product = new Product();
        product.sku = sku.trim().toUpperCase(Locale.ROOT);
        product.name = name.trim();
        product.description = normalizeOptional(description);
        product.price = price;
        product.stock = stock;
        product.category = category;
        return product;
    }

    public void update(
            String name,
            String description,
            BigDecimal price,
            int stock,
            Category category) {
        this.name = name.trim();
        this.description = normalizeOptional(description);
        this.price = price;
        this.stock = stock;
        this.category = category;
    }

    public void deactivate() {
        this.active = false;
    }

    public void activate() {
        this.active = true;
    }

    @PrePersist
    void onCreate() {
        Instant now = Instant.now();
        this.createdAt = now;
        this.updatedAt = now;
    }

    @PreUpdate
    void onUpdate() {
        this.updatedAt = Instant.now();
    }

    private static String normalizeOptional(String value) {
        if (value == null) {
            return null;
        }
        String trimmed = value.trim();
        return trimmed.isEmpty() ? null : trimmed;
    }
}
```

Create `example-crud/src/main/java/id/autochem/examplecrud/product/ProductRepository.java`:
```java
package id.autochem.examplecrud.product;

import org.jspecify.annotations.Nullable;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.domain.Specification;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;

import java.util.Optional;

public interface ProductRepository extends JpaRepository<Product, Long>, JpaSpecificationExecutor<Product> {

    boolean existsBySkuIgnoreCase(String sku);

    boolean existsByCategoryId(Long categoryId);

    @Override
    @EntityGraph(attributePaths = "category")
    Page<Product> findAll(@Nullable Specification<Product> spec, Pageable pageable);

    @EntityGraph(attributePaths = "category")
    Optional<Product> findWithCategoryById(Long id);
}
```

- [ ] **Step 4: Run `RepositoryPersistenceIT` to verify it passes**

Run from `example-crud`: `.\mvnw.cmd verify -Dit.test=RepositoryPersistenceIT`
Expected: PASS (entities match Flyway schema `ddl-auto: validate`, `@EntityGraph` eagerly loads `category`).

- [ ] **Step 5: Verify implementation**

Check that `Category` and `Product` have no public `@Setter` and `ProductRepository` prevents N+1 via `@EntityGraph`.

---

### Task 4: `CategoryDtos` and `CategoryService`

**Files:**
- Create: `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryDtos.java`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryService.java`
- Test: `example-crud/src/test/java/id/autochem/examplecrud/category/CategoryServiceTest.java`

**Interfaces:**
- Consumes: `Category`, `CategoryRepository`, `ProductRepository.existsByCategoryId`, `PageResponse`, `NotFoundException`, `DuplicateResourceException`, `BusinessRuleException`
- Produces:
  - `CategoryDtos.CreateRequest(String code, String name, String description)`
  - `CategoryDtos.UpdateRequest(String name, String description)`
  - `CategoryDtos.Response(Long id, String code, String name, String description, boolean active, Long version, Instant createdAt, Instant updatedAt)`
  - `CategoryService`: `create`, `list(String q, Boolean active, Pageable pageable)`, `getById`, `update`, `deactivate`, `activate`, `delete`

- [ ] **Step 1: Write the failing unit test `CategoryServiceTest`**

Create `example-crud/src/test/java/id/autochem/examplecrud/category/CategoryServiceTest.java`:
```java
package id.autochem.examplecrud.category;

import id.autochem.examplecrud.common.BusinessRuleException;
import id.autochem.examplecrud.common.DuplicateResourceException;
import id.autochem.examplecrud.common.NotFoundException;
import id.autochem.examplecrud.common.PageResponse;
import id.autochem.examplecrud.product.ProductRepository;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentMatchers;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.domain.Specification;

import java.util.List;
import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class CategoryServiceTest {

    @Mock CategoryRepository categoryRepository;
    @Mock ProductRepository productRepository;
    @InjectMocks CategoryService service;

    @Test
    void create_rejects_duplicate_code() {
        when(categoryRepository.existsByCodeIgnoreCase("CHEM-SOLV")).thenReturn(true);

        assertThatThrownBy(() -> service.create(new CategoryDtos.CreateRequest("chem-solv", "Solvents", null)))
                .isInstanceOf(DuplicateResourceException.class)
                .hasMessageContaining("CHEM-SOLV");

        verify(categoryRepository, never()).save(any());
    }

    @Test
    void create_saves_normalized_category() {
        when(categoryRepository.existsByCodeIgnoreCase("NEW-CAT")).thenReturn(false);
        when(categoryRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        CategoryDtos.Response res = service.create(new CategoryDtos.CreateRequest(" new-cat ", " New Category ", " Desc "));

        assertThat(res.code()).isEqualTo("NEW-CAT");
        assertThat(res.name()).isEqualTo("New Category");
        assertThat(res.description()).isEqualTo("Desc");
        assertThat(res.active()).isTrue();
    }

    @Test
    void list_returns_page_response() {
        Category cat = Category.of("CHEM-SOLV", "Solvents", null);
        when(categoryRepository.findAll(ArgumentMatchers.<Specification<Category>>any(), any(Pageable.class)))
                .thenReturn(new PageImpl<>(List.of(cat), PageRequest.of(0, 10), 1));

        PageResponse<CategoryDtos.Response> page = service.list("solv", true, PageRequest.of(0, 10));

        assertThat(page.totalElements()).isEqualTo(1);
        assertThat(page.content().getFirst().code()).isEqualTo("CHEM-SOLV");
    }

    @Test
    void getById_throws_404_when_missing() {
        when(categoryRepository.findById(99L)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.getById(99L))
                .isInstanceOf(NotFoundException.class);
    }

    @Test
    void update_and_toggle_active_mutate_existing_category() {
        Category cat = Category.of("CHEM-SOLV", "Solvents", "Old");
        when(categoryRepository.findById(1L)).thenReturn(Optional.of(cat));

        CategoryDtos.Response updated = service.update(1L, new CategoryDtos.UpdateRequest("Solvents Updated", "New"));
        assertThat(updated.name()).isEqualTo("Solvents Updated");
        assertThat(updated.description()).isEqualTo("New");

        service.deactivate(1L);
        assertThat(cat.isActive()).isFalse();

        service.activate(1L);
        assertThat(cat.isActive()).isTrue();
    }

    @Test
    void delete_blocks_when_products_exist_and_deletes_when_unused() {
        Category cat = Category.of("CHEM-SOLV", "Solvents", null);
        when(categoryRepository.findById(1L)).thenReturn(Optional.of(cat));
        when(productRepository.existsByCategoryId(1L)).thenReturn(true);

        assertThatThrownBy(() -> service.delete(1L))
                .isInstanceOf(BusinessRuleException.class);
        verify(categoryRepository, never()).delete(any());

        when(productRepository.existsByCategoryId(1L)).thenReturn(false);
        service.delete(1L);
        verify(categoryRepository).delete(cat);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run from `example-crud`: `.\mvnw.cmd test -Dtest=CategoryServiceTest`
Expected: FAIL with compilation error (`CategoryDtos` and `CategoryService` do not exist).

- [ ] **Step 3: Implement `CategoryDtos` and `CategoryService`**

Create `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryDtos.java`:
```java
package id.autochem.examplecrud.category;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Size;

import java.time.Instant;

public final class CategoryDtos {

    private CategoryDtos() {}

    public record CreateRequest(
            @NotBlank @Size(min = 2, max = 20)
            @Pattern(regexp = "^[A-Za-z0-9_-]+$", message = "must contain only letters, digits, '-' or '_'")
            String code,
            @NotBlank @Size(max = 120)
            String name,
            @Size(max = 255)
            String description) {}

    public record UpdateRequest(
            @NotBlank @Size(max = 120)
            String name,
            @Size(max = 255)
            String description) {}

    public record Response(
            Long id,
            String code,
            String name,
            String description,
            boolean active,
            Long version,
            Instant createdAt,
            Instant updatedAt) {

        public static Response from(Category category) {
            return new Response(
                    category.getId(),
                    category.getCode(),
                    category.getName(),
                    category.getDescription(),
                    category.isActive(),
                    category.getVersion(),
                    category.getCreatedAt(),
                    category.getUpdatedAt());
        }
    }
}
```

Create `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryService.java`:
```java
package id.autochem.examplecrud.category;

import id.autochem.examplecrud.common.BusinessRuleException;
import id.autochem.examplecrud.common.DuplicateResourceException;
import id.autochem.examplecrud.common.NotFoundException;
import id.autochem.examplecrud.common.PageResponse;
import id.autochem.examplecrud.product.ProductRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.domain.Specification;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Locale;

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class CategoryService {

    private final CategoryRepository categoryRepository;
    private final ProductRepository productRepository;

    @Transactional
    public CategoryDtos.Response create(CategoryDtos.CreateRequest req) {
        String normalizedCode = req.code().trim().toUpperCase(Locale.ROOT);
        if (categoryRepository.existsByCodeIgnoreCase(normalizedCode)) {
            throw new DuplicateResourceException("Category code '" + normalizedCode + "' already exists");
        }
        Category saved = categoryRepository.save(Category.of(normalizedCode, req.name(), req.description()));
        return CategoryDtos.Response.from(saved);
    }

    public PageResponse<CategoryDtos.Response> list(String q, Boolean active, Pageable pageable) {
        Specification<Category> spec = Specification.allOf(
                matchesQuery(q),
                matchesActive(active));
        return PageResponse.of(categoryRepository.findAll(spec, pageable).map(CategoryDtos.Response::from));
    }

    public CategoryDtos.Response getById(Long id) {
        return CategoryDtos.Response.from(requireCategory(id));
    }

    @Transactional
    public CategoryDtos.Response update(Long id, CategoryDtos.UpdateRequest req) {
        Category category = requireCategory(id);
        category.update(req.name(), req.description());
        return CategoryDtos.Response.from(category);
    }

    @Transactional
    public void deactivate(Long id) {
        requireCategory(id).deactivate();
    }

    @Transactional
    public void activate(Long id) {
        requireCategory(id).activate();
    }

    @Transactional
    public void delete(Long id) {
        Category category = requireCategory(id);
        if (productRepository.existsByCategoryId(id)) {
            throw new BusinessRuleException(
                    "Category '" + category.getCode() + "' cannot be deleted while products reference it");
        }
        categoryRepository.delete(category);
    }

    private Category requireCategory(Long id) {
        return categoryRepository.findById(id)
                .orElseThrow(() -> new NotFoundException("Category " + id + " not found"));
    }

    private static Specification<Category> matchesQuery(String q) {
        if (q == null || q.isBlank()) {
            return null;
        }
        String pattern = "%" + q.trim().toLowerCase(Locale.ROOT) + "%";
        return (root, query, cb) -> cb.or(
                cb.like(cb.lower(root.get("code")), pattern),
                cb.like(cb.lower(root.get("name")), pattern));
    }

    private static Specification<Category> matchesActive(Boolean active) {
        if (active == null) {
            return null;
        }
        return (root, query, cb) -> cb.equal(root.get("active"), active);
    }
}
```

- [ ] **Step 4: Run `CategoryServiceTest` to verify it passes**

Run from `example-crud`: `.\mvnw.cmd test -Dtest=CategoryServiceTest`
Expected: PASS (all 6 unit tests green).

- [ ] **Step 5: Verify implementation**

Check that `CategoryService` has `@Transactional(readOnly = true)` at class level and `@Transactional` on every mutating method.

---

### Task 5: `CategoryController` (`/api/v1/categories`)

**Files:**
- Create: `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryController.java`
- Test: `example-crud/src/test/java/id/autochem/examplecrud/category/CategoryControllerTest.java`

**Interfaces:**
- Consumes: `CategoryService`, `CategoryDtos`, `PageResponse`
- Produces: HTTP endpoints `/api/v1/categories`: `POST`, `GET`, `GET /{id}`, `PUT /{id}`, `PATCH /{id}/deactivate`, `PATCH /{id}/activate`, `DELETE /{id}`

- [ ] **Step 1: Write the failing `@WebMvcTest` for `CategoryController`**

Create `example-crud/src/test/java/id/autochem/examplecrud/category/CategoryControllerTest.java`:
```java
package id.autochem.examplecrud.category;

import id.autochem.examplecrud.common.CorrelationIdFilter;
import id.autochem.examplecrud.common.DuplicateResourceException;
import id.autochem.examplecrud.common.GlobalExceptionHandler;
import id.autochem.examplecrud.common.PageResponse;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.time.Instant;
import java.util.List;

import static org.hamcrest.Matchers.containsString;
import static org.hamcrest.Matchers.endsWith;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.delete;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.patch;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.put;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.header;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(CategoryController.class)
@Import({GlobalExceptionHandler.class, CorrelationIdFilter.class})
class CategoryControllerTest {

    @Autowired MockMvc mvc;
    @MockitoBean CategoryService service;

    @Test
    void create_valid_returns_201_and_location() throws Exception {
        CategoryDtos.Response res = new CategoryDtos.Response(
                10L, "CAT-01", "Catalysts", null, true, 0L, Instant.now(), Instant.now());
        when(service.create(any())).thenReturn(res);

        mvc.perform(post("/api/v1/categories")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                { "code": "CAT-01", "name": "Catalysts" }"""))
                .andExpect(status().isCreated())
                .andExpect(header().string("Location", endsWith("/api/v1/categories/10")))
                .andExpect(jsonPath("$.code").value("CAT-01"));
    }

    @Test
    void create_invalid_returns_400_without_calling_service() throws Exception {
        mvc.perform(post("/api/v1/categories")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                { "code": "bad code!", "name": "" }"""))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errors[0]").value(containsString("code")));
        verify(service, never()).create(any());
    }

    @Test
    void duplicate_code_returns_409_problem_detail() throws Exception {
        when(service.create(any())).thenThrow(new DuplicateResourceException("Category code 'CAT-01' already exists"));

        mvc.perform(post("/api/v1/categories")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                { "code": "CAT-01", "name": "Catalysts" }"""))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.detail").value(containsString("CAT-01")));
    }

    @Test
    void list_get_update_toggle_and_delete_delegate_to_service() throws Exception {
        CategoryDtos.Response res = new CategoryDtos.Response(
                10L, "CAT-01", "Catalysts", null, true, 0L, Instant.now(), Instant.now());
        when(service.list(eq("cat"), eq(true), any()))
                .thenReturn(PageResponse.of(new PageImpl<>(List.of(res), PageRequest.of(0, 20), 1)));
        when(service.getById(10L)).thenReturn(res);
        when(service.update(eq(10L), any())).thenReturn(res);

        mvc.perform(get("/api/v1/categories").param("q", "cat").param("active", "true"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.content[0].code").value("CAT-01"))
                .andExpect(jsonPath("$.totalElements").value(1));

        mvc.perform(get("/api/v1/categories/10"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.id").value(10));

        mvc.perform(put("/api/v1/categories/10")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                { "name": "Catalysts", "description": "Industrial" }"""))
                .andExpect(status().isOk());

        mvc.perform(patch("/api/v1/categories/10/deactivate")).andExpect(status().isNoContent());
        mvc.perform(patch("/api/v1/categories/10/activate")).andExpect(status().isNoContent());
        mvc.perform(delete("/api/v1/categories/10")).andExpect(status().isNoContent());
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run from `example-crud`: `.\mvnw.cmd test -Dtest=CategoryControllerTest`
Expected: FAIL with compilation error (`CategoryController` does not exist).

- [ ] **Step 3: Implement `CategoryController`**

Create `example-crud/src/main/java/id/autochem/examplecrud/category/CategoryController.java`:
```java
package id.autochem.examplecrud.category;

import id.autochem.examplecrud.common.PageResponse;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springdoc.core.annotations.ParameterObject;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;

@Tag(name = "Categories", description = "Master category CRUD operations")
@RestController
@RequestMapping("/api/v1/categories")
@RequiredArgsConstructor
public class CategoryController {

    private final CategoryService service;

    @Operation(summary = "Create category")
    @ApiResponse(responseCode = "201", description = "Category created")
    @ApiResponse(responseCode = "400", description = "Validation error")
    @ApiResponse(responseCode = "409", description = "Duplicate category code")
    @PostMapping
    public ResponseEntity<CategoryDtos.Response> create(@Valid @RequestBody CategoryDtos.CreateRequest req) {
        CategoryDtos.Response created = service.create(req);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(created.id())
                .toUri();
        return ResponseEntity.created(location).body(created);
    }

    @Operation(summary = "List categories (paginated & filterable)")
    @GetMapping
    public PageResponse<CategoryDtos.Response> list(
            @Parameter(description = "Search by code or name") @RequestParam(required = false) String q,
            @Parameter(description = "Filter by active flag") @RequestParam(required = false) Boolean active,
            @ParameterObject @PageableDefault(size = 20, sort = "code") Pageable pageable) {
        return service.list(q, active, pageable);
    }

    @Operation(summary = "Get category detail")
    @ApiResponse(responseCode = "200", description = "Category found")
    @ApiResponse(responseCode = "404", description = "Category not found")
    @GetMapping("/{id}")
    public CategoryDtos.Response get(@PathVariable Long id) {
        return service.getById(id);
    }

    @Operation(summary = "Update category name and description (code is immutable)")
    @PutMapping("/{id}")
    public CategoryDtos.Response update(
            @PathVariable Long id,
            @Valid @RequestBody CategoryDtos.UpdateRequest req) {
        return service.update(id, req);
    }

    @Operation(summary = "Deactivate category (idempotent)")
    @PatchMapping("/{id}/deactivate")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deactivate(@PathVariable Long id) {
        service.deactivate(id);
    }

    @Operation(summary = "Activate category (idempotent)")
    @PatchMapping("/{id}/activate")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void activate(@PathVariable Long id) {
        service.activate(id);
    }

    @Operation(summary = "Delete unused category")
    @ApiResponse(responseCode = "204", description = "Category deleted")
    @ApiResponse(responseCode = "422", description = "Category still has products")
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        service.delete(id);
    }
}
```

- [ ] **Step 4: Run `CategoryControllerTest` to verify it passes**

Run from `example-crud`: `.\mvnw.cmd test -Dtest=CategoryControllerTest`
Expected: PASS (all 4 tests green).

- [ ] **Step 5: Verify implementation**

Verify `Location` header format and `PageResponse<CategoryDtos.Response>` JSON structure.

---

### Task 6: `ProductDtos` and `ProductService`

**Files:**
- Create: `example-crud/src/main/java/id/autochem/examplecrud/product/ProductDtos.java`
- Create: `example-crud/src/main/java/id/autochem/examplecrud/product/ProductService.java`
- Test: `example-crud/src/test/java/id/autochem/examplecrud/product/ProductServiceTest.java`

**Interfaces:**
- Consumes: `Product`, `ProductRepository`, `Category`, `CategoryRepository`, `PageResponse`, `NotFoundException`, `DuplicateResourceException`, `BusinessRuleException`
- Produces:
  - `ProductDtos.CreateRequest(String sku, String name, String description, BigDecimal price, Integer stock, Long categoryId)`
  - `ProductDtos.UpdateRequest(String name, String description, BigDecimal price, Integer stock, Long categoryId)`
  - `ProductDtos.Response(Long id, String sku, String name, String description, BigDecimal price, int stock, Long categoryId, String categoryCode, String categoryName, boolean active, Long version, Instant createdAt, Instant updatedAt)`
  - `ProductService`: `create`, `list(String q, Long categoryId, Boolean active, Pageable pageable)`, `getById`, `update`, `deactivate`, `activate`, `delete`

- [ ] **Step 1: Write the failing unit test `ProductServiceTest`**

Create `example-crud/src/test/java/id/autochem/examplecrud/product/ProductServiceTest.java`:
```java
package id.autochem.examplecrud.product;

import id.autochem.examplecrud.category.Category;
import id.autochem.examplecrud.category.CategoryRepository;
import id.autochem.examplecrud.common.BusinessRuleException;
import id.autochem.examplecrud.common.DuplicateResourceException;
import id.autochem.examplecrud.common.NotFoundException;
import id.autochem.examplecrud.common.PageResponse;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentMatchers;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.domain.Specification;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class ProductServiceTest {

    @Mock ProductRepository productRepository;
    @Mock CategoryRepository categoryRepository;
    @InjectMocks ProductService service;

    @Test
    void create_rejects_duplicate_sku() {
        when(productRepository.existsBySkuIgnoreCase("SKU-1")).thenReturn(true);

        assertThatThrownBy(() -> service.create(new ProductDtos.CreateRequest(
                "sku-1", "Item", null, new BigDecimal("100.00"), 5, 1L)))
                .isInstanceOf(DuplicateResourceException.class);
        verify(productRepository, never()).save(any());
    }

    @Test
    void create_rejects_missing_or_inactive_category() {
        when(productRepository.existsBySkuIgnoreCase("SKU-1")).thenReturn(false);
        when(categoryRepository.findById(99L)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.create(new ProductDtos.CreateRequest(
                "SKU-1", "Item", null, new BigDecimal("100.00"), 5, 99L)))
                .isInstanceOf(NotFoundException.class);

        Category inactive = Category.of("OLD", "Old", null);
        inactive.deactivate();
        when(categoryRepository.findById(2L)).thenReturn(Optional.of(inactive));

        assertThatThrownBy(() -> service.create(new ProductDtos.CreateRequest(
                "SKU-1", "Item", null, new BigDecimal("100.00"), 5, 2L)))
                .isInstanceOf(BusinessRuleException.class)
                .hasMessageContaining("inactive");
    }

    @Test
    void create_and_list_return_mapped_category_fields() {
        Category active = Category.of("CHEM-SOLV", "Solvents", null);
        when(productRepository.existsBySkuIgnoreCase("SKU-1")).thenReturn(false);
        when(categoryRepository.findById(1L)).thenReturn(Optional.of(active));
        when(productRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        ProductDtos.Response created = service.create(new ProductDtos.CreateRequest(
                " sku-1 ", " Acetone ", " Pure ", new BigDecimal("50000.00"), 10, 1L));

        assertThat(created.sku()).isEqualTo("SKU-1");
        assertThat(created.categoryCode()).isEqualTo("CHEM-SOLV");
        assertThat(created.categoryName()).isEqualTo("Solvents");

        Product product = Product.of("SKU-1", "Acetone", "Pure", new BigDecimal("50000.00"), 10, active);
        when(productRepository.findAll(ArgumentMatchers.<Specification<Product>>any(), any(Pageable.class)))
                .thenReturn(new PageImpl<>(List.of(product), PageRequest.of(0, 10), 1));

        PageResponse<ProductDtos.Response> page = service.list("ace", 1L, true, PageRequest.of(0, 10));
        assertThat(page.totalElements()).isEqualTo(1);
        assertThat(page.content().getFirst().sku()).isEqualTo("SKU-1");
    }

    @Test
    void update_rejects_inactive_target_category_and_updates_when_valid() {
        Category oldCat = Category.of("OLD", "Old", null);
        Category inactiveCat = Category.of("OFF", "Off", null);
        inactiveCat.deactivate();
        Category newCat = Category.of("NEW", "New", null);

        Product product = Product.of("SKU-1", "Item", null, new BigDecimal("10.00"), 1, oldCat);
        when(productRepository.findWithCategoryById(5L)).thenReturn(Optional.of(product));
        when(categoryRepository.findById(2L)).thenReturn(Optional.of(inactiveCat));

        assertThatThrownBy(() -> service.update(5L, new ProductDtos.UpdateRequest(
                "Item 2", null, new BigDecimal("20.00"), 2, 2L)))
                .isInstanceOf(BusinessRuleException.class);

        when(categoryRepository.findById(3L)).thenReturn(Optional.of(newCat));
        ProductDtos.Response updated = service.update(5L, new ProductDtos.UpdateRequest(
                "Item 2", "Updated", new BigDecimal("20.00"), 2, 3L));

        assertThat(updated.name()).isEqualTo("Item 2");
        assertThat(updated.categoryCode()).isEqualTo("NEW");
    }

    @Test
    void toggle_and_delete_mutate_or_remove_existing_product() {
        Category cat = Category.of("CHEM", "Chem", null);
        Product product = Product.of("SKU-1", "Item", null, new BigDecimal("10.00"), 1, cat);
        when(productRepository.findById(5L)).thenReturn(Optional.of(product));

        service.deactivate(5L);
        assertThat(product.isActive()).isFalse();
        service.activate(5L);
        assertThat(product.isActive()).isTrue();

        service.delete(5L);
        verify(productRepository).delete(product);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run from `example-crud`: `.\mvnw.cmd test -Dtest=ProductServiceTest`
Expected: FAIL with compilation error (`ProductDtos` and `ProductService` do not exist).

- [ ] **Step 3: Implement `ProductDtos` and `ProductService`**

Create `example-crud/src/main/java/id/autochem/examplecrud/product/ProductDtos.java`:
```java
package id.autochem.examplecrud.product;

import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.Digits;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Size;

import java.math.BigDecimal;
import java.time.Instant;

public final class ProductDtos {

    private ProductDtos() {}

    public record CreateRequest(
            @NotBlank @Size(min = 2, max = 30)
            @Pattern(regexp = "^[A-Za-z0-9_-]+$", message = "must contain only letters, digits, '-' or '_'")
            String sku,
            @NotBlank @Size(max = 150)
            String name,
            @Size(max = 500)
            String description,
            @NotNull @DecimalMin("0.00") @Digits(integer = 17, fraction = 2)
            BigDecimal price,
            @NotNull @Min(0)
            Integer stock,
            @NotNull
            Long categoryId) {}

    public record UpdateRequest(
            @NotBlank @Size(max = 150)
            String name,
            @Size(max = 500)
            String description,
            @NotNull @DecimalMin("0.00") @Digits(integer = 17, fraction = 2)
            BigDecimal price,
            @NotNull @Min(0)
            Integer stock,
            @NotNull
            Long categoryId) {}

    public record Response(
            Long id,
            String sku,
            String name,
            String description,
            BigDecimal price,
            int stock,
            Long categoryId,
            String categoryCode,
            String categoryName,
            boolean active,
            Long version,
            Instant createdAt,
            Instant updatedAt) {

        public static Response from(Product product) {
            return new Response(
                    product.getId(),
                    product.getSku(),
                    product.getName(),
                    product.getDescription(),
                    product.getPrice(),
                    product.getStock(),
                    product.getCategory().getId(),
                    product.getCategory().getCode(),
                    product.getCategory().getName(),
                    product.isActive(),
                    product.getVersion(),
                    product.getCreatedAt(),
                    product.getUpdatedAt());
        }
    }
}
```

Create `example-crud/src/main/java/id/autochem/examplecrud/product/ProductService.java`:
```java
package id.autochem.examplecrud.product;

import id.autochem.examplecrud.category.Category;
import id.autochem.examplecrud.category.CategoryRepository;
import id.autochem.examplecrud.common.BusinessRuleException;
import id.autochem.examplecrud.common.DuplicateResourceException;
import id.autochem.examplecrud.common.NotFoundException;
import id.autochem.examplecrud.common.PageResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.domain.Specification;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Locale;

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ProductService {

    private final ProductRepository productRepository;
    private final CategoryRepository categoryRepository;

    @Transactional
    public ProductDtos.Response create(ProductDtos.CreateRequest req) {
        String normalizedSku = req.sku().trim().toUpperCase(Locale.ROOT);
        if (productRepository.existsBySkuIgnoreCase(normalizedSku)) {
            throw new DuplicateResourceException("Product SKU '" + normalizedSku + "' already exists");
        }
        Category category = requireActiveCategory(req.categoryId());
        Product saved = productRepository.save(Product.of(
                normalizedSku, req.name(), req.description(), req.price(), req.stock(), category));
        return ProductDtos.Response.from(saved);
    }

    public PageResponse<ProductDtos.Response> list(
            String q,
            Long categoryId,
            Boolean active,
            Pageable pageable) {
        Specification<Product> spec = Specification.allOf(
                matchesQuery(q),
                matchesCategoryId(categoryId),
                matchesActive(active));
        return PageResponse.of(productRepository.findAll(spec, pageable).map(ProductDtos.Response::from));
    }

    public ProductDtos.Response getById(Long id) {
        Product product = productRepository.findWithCategoryById(id)
                .orElseThrow(() -> new NotFoundException("Product " + id + " not found"));
        return ProductDtos.Response.from(product);
    }

    @Transactional
    public ProductDtos.Response update(Long id, ProductDtos.UpdateRequest req) {
        Product product = productRepository.findWithCategoryById(id)
                .orElseThrow(() -> new NotFoundException("Product " + id + " not found"));
        Category category = requireActiveCategory(req.categoryId());
        product.update(req.name(), req.description(), req.price(), req.stock(), category);
        return ProductDtos.Response.from(product);
    }

    @Transactional
    public void deactivate(Long id) {
        requireProduct(id).deactivate();
    }

    @Transactional
    public void activate(Long id) {
        requireProduct(id).activate();
    }

    @Transactional
    public void delete(Long id) {
        productRepository.delete(requireProduct(id));
    }

    private Product requireProduct(Long id) {
        return productRepository.findById(id)
                .orElseThrow(() -> new NotFoundException("Product " + id + " not found"));
    }

    private Category requireActiveCategory(Long categoryId) {
        Category category = categoryRepository.findById(categoryId)
                .orElseThrow(() -> new NotFoundException("Category " + categoryId + " not found"));
        if (!category.isActive()) {
            throw new BusinessRuleException("Category '" + category.getCode() + "' is inactive");
        }
        return category;
    }

    private static Specification<Product> matchesQuery(String q) {
        if (q == null || q.isBlank()) {
            return null;
        }
        String pattern = "%" + q.trim().toLowerCase(Locale.ROOT) + "%";
        return (root, query, cb) -> cb.or(
                cb.like(cb.lower(root.get("sku")), pattern),
                cb.like(cb.lower(root.get("name")), pattern));
    }

    private static Specification<Product> matchesCategoryId(Long categoryId) {
        if (categoryId == null) {
            return null;
        }
        return (root, query, cb) -> cb.equal(root.get("category").get("id"), categoryId);
    }

    private static Specification<Product> matchesActive(Boolean active) {
        if (active == null) {
            return null;
        }
        return (root, query, cb) -> cb.equal(root.get("active"), active);
    }
}
```

- [ ] **Step 4: Run `ProductServiceTest` to verify it passes**

Run from `example-crud`: `.\mvnw.cmd test -Dtest=ProductServiceTest`
Expected: PASS (all 5 unit tests green).

- [ ] **Step 5: Verify implementation**

Check that `getById` and `update` use `findWithCategoryById` so `Response.from` never triggers an extra lazy query.

---

### Task 7: `ProductController` (`/api/v1/products`)

**Files:**
- Create: `example-crud/src/main/java/id/autochem/examplecrud/product/ProductController.java`
- Test: `example-crud/src/test/java/id/autochem/examplecrud/product/ProductControllerTest.java`

**Interfaces:**
- Consumes: `ProductService`, `ProductDtos`, `PageResponse`
- Produces: HTTP endpoints `/api/v1/products`: `POST`, `GET`, `GET /{id}`, `PUT /{id}`, `PATCH /{id}/deactivate`, `PATCH /{id}/activate`, `DELETE /{id}`

- [ ] **Step 1: Write the failing `@WebMvcTest` for `ProductController`**

Create `example-crud/src/test/java/id/autochem/examplecrud/product/ProductControllerTest.java`:
```java
package id.autochem.examplecrud.product;

import id.autochem.examplecrud.common.BusinessRuleException;
import id.autochem.examplecrud.common.CorrelationIdFilter;
import id.autochem.examplecrud.common.GlobalExceptionHandler;
import id.autochem.examplecrud.common.PageResponse;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.List;

import static org.hamcrest.Matchers.containsString;
import static org.hamcrest.Matchers.endsWith;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.delete;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.patch;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.put;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.header;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(ProductController.class)
@Import({GlobalExceptionHandler.class, CorrelationIdFilter.class})
class ProductControllerTest {

    @Autowired MockMvc mvc;
    @MockitoBean ProductService service;

    @Test
    void create_valid_returns_201_and_location() throws Exception {
        ProductDtos.Response res = new ProductDtos.Response(
                20L, "SKU-100", "Ethanol", null, new BigDecimal("95000.00"), 15,
                1L, "CHEM-SOLV", "Solvents", true, 0L, Instant.now(), Instant.now());
        when(service.create(any())).thenReturn(res);

        mvc.perform(post("/api/v1/products")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {
                                  "sku": "SKU-100",
                                  "name": "Ethanol",
                                  "price": 95000.00,
                                  "stock": 15,
                                  "categoryId": 1
                                }"""))
                .andExpect(status().isCreated())
                .andExpect(header().string("Location", endsWith("/api/v1/products/20")))
                .andExpect(jsonPath("$.sku").value("SKU-100"))
                .andExpect(jsonPath("$.categoryCode").value("CHEM-SOLV"));
    }

    @Test
    void create_negative_price_returns_400() throws Exception {
        mvc.perform(post("/api/v1/products")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {
                                  "sku": "SKU-100",
                                  "name": "Ethanol",
                                  "price": -1.00,
                                  "stock": 15,
                                  "categoryId": 1
                                }"""))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errors[0]").value(containsString("price")));
        verify(service, never()).create(any());
    }

    @Test
    void inactive_category_returns_422_problem_detail() throws Exception {
        when(service.create(any())).thenThrow(new BusinessRuleException("Category 'OLD' is inactive"));

        mvc.perform(post("/api/v1/products")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {
                                  "sku": "SKU-100",
                                  "name": "Ethanol",
                                  "price": 100.00,
                                  "stock": 1,
                                  "categoryId": 2
                                }"""))
                .andExpect(status().isUnprocessableContent())
                .andExpect(jsonPath("$.detail").value(containsString("inactive")));
    }

    @Test
    void list_get_update_toggle_and_delete_delegate_to_service() throws Exception {
        ProductDtos.Response res = new ProductDtos.Response(
                20L, "SKU-100", "Ethanol", null, new BigDecimal("95000.00"), 15,
                1L, "CHEM-SOLV", "Solvents", true, 0L, Instant.now(), Instant.now());
        when(service.list(eq("eth"), eq(1L), eq(true), any()))
                .thenReturn(PageResponse.of(new PageImpl<>(List.of(res), PageRequest.of(0, 20), 1)));
        when(service.getById(20L)).thenReturn(res);
        when(service.update(eq(20L), any())).thenReturn(res);

        mvc.perform(get("/api/v1/products")
                        .param("q", "eth")
                        .param("categoryId", "1")
                        .param("active", "true"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.content[0].sku").value("SKU-100"));

        mvc.perform(get("/api/v1/products/20"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.id").value(20));

        mvc.perform(put("/api/v1/products/20")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {
                                  "name": "Ethanol 96%",
                                  "price": 98000.00,
                                  "stock": 20,
                                  "categoryId": 1
                                }"""))
                .andExpect(status().isOk());

        mvc.perform(patch("/api/v1/products/20/deactivate")).andExpect(status().isNoContent());
        mvc.perform(patch("/api/v1/products/20/activate")).andExpect(status().isNoContent());
        mvc.perform(delete("/api/v1/products/20")).andExpect(status().isNoContent());
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run from `example-crud`: `.\mvnw.cmd test -Dtest=ProductControllerTest`
Expected: FAIL with compilation error (`ProductController` does not exist).

- [ ] **Step 3: Implement `ProductController`**

Create `example-crud/src/main/java/id/autochem/examplecrud/product/ProductController.java`:
```java
package id.autochem.examplecrud.product;

import id.autochem.examplecrud.common.PageResponse;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springdoc.core.annotations.ParameterObject;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;

@Tag(name = "Products", description = "Master product CRUD operations")
@RestController
@RequestMapping("/api/v1/products")
@RequiredArgsConstructor
public class ProductController {

    private final ProductService service;

    @Operation(summary = "Create product")
    @ApiResponse(responseCode = "201", description = "Product created")
    @ApiResponse(responseCode = "400", description = "Validation error")
    @ApiResponse(responseCode = "409", description = "Duplicate SKU")
    @ApiResponse(responseCode = "422", description = "Referenced category is inactive")
    @PostMapping
    public ResponseEntity<ProductDtos.Response> create(@Valid @RequestBody ProductDtos.CreateRequest req) {
        ProductDtos.Response created = service.create(req);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(created.id())
                .toUri();
        return ResponseEntity.created(location).body(created);
    }

    @Operation(summary = "List products (paginated & filterable)")
    @GetMapping
    public PageResponse<ProductDtos.Response> list(
            @Parameter(description = "Search by SKU or name") @RequestParam(required = false) String q,
            @Parameter(description = "Filter by category ID") @RequestParam(required = false) Long categoryId,
            @Parameter(description = "Filter by active flag") @RequestParam(required = false) Boolean active,
            @ParameterObject @PageableDefault(size = 20, sort = "name") Pageable pageable) {
        return service.list(q, categoryId, active, pageable);
    }

    @Operation(summary = "Get product detail")
    @ApiResponse(responseCode = "200", description = "Product found")
    @ApiResponse(responseCode = "404", description = "Product not found")
    @GetMapping("/{id}")
    public ProductDtos.Response get(@PathVariable Long id) {
        return service.getById(id);
    }

    @Operation(summary = "Update product details and category (SKU is immutable)")
    @PutMapping("/{id}")
    public ProductDtos.Response update(
            @PathVariable Long id,
            @Valid @RequestBody ProductDtos.UpdateRequest req) {
        return service.update(id, req);
    }

    @Operation(summary = "Deactivate product (idempotent)")
    @PatchMapping("/{id}/deactivate")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deactivate(@PathVariable Long id) {
        service.deactivate(id);
    }

    @Operation(summary = "Activate product (idempotent)")
    @PatchMapping("/{id}/activate")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void activate(@PathVariable Long id) {
        service.activate(id);
    }

    @Operation(summary = "Delete product")
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        service.delete(id);
    }
}
```

- [ ] **Step 4: Run `ProductControllerTest` to verify it passes**

Run from `example-crud`: `.\mvnw.cmd test -Dtest=ProductControllerTest`
Expected: PASS (all 4 tests green).

- [ ] **Step 5: Verify implementation**

Run all unit + slice tests: `.\mvnw.cmd test`
Expected: PASS (`GlobalExceptionHandlerTest`, `CategoryServiceTest`, `CategoryControllerTest`, `ProductServiceTest`, `ProductControllerTest`).

---

### Task 8: End-to-End Integration Tests (`CategoryApiIT`, `ProductApiIT`) & `README.md`

**Files:**
- Create: `example-crud/src/test/java/id/autochem/examplecrud/api/CategoryApiIT.java`
- Create: `example-crud/src/test/java/id/autochem/examplecrud/api/ProductApiIT.java`
- Create: `example-crud/README.md`

**Interfaces:**
- Consumes: All REST endpoints `/api/v1/categories` and `/api/v1/products`, `TestcontainersConfiguration`, `PageResponse`, `CategoryDtos`, `ProductDtos`

- [ ] **Step 1: Write `CategoryApiIT` and `ProductApiIT` end-to-end tests**

Create `example-crud/src/test/java/id/autochem/examplecrud/api/CategoryApiIT.java`:
```java
package id.autochem.examplecrud.api;

import id.autochem.examplecrud.TestcontainersConfiguration;
import id.autochem.examplecrud.category.CategoryDtos;
import id.autochem.examplecrud.common.PageResponse;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.context.annotation.Import;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.web.client.HttpClientErrorException;
import org.springframework.web.client.RestClient;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Import(TestcontainersConfiguration.class)
class CategoryApiIT {

    @LocalServerPort int port;
    @Autowired JdbcTemplate jdbc;

    RestClient client;

    @BeforeEach
    void setUp() {
        client = RestClient.builder().baseUrl("http://localhost:" + port + "/api/v1").build();
    }

    @Test
    void full_crud_lifecycle_and_delete_guard_work_end_to_end() {
        ResponseEntity<CategoryDtos.Response> created = client.post()
                .uri("/categories")
                .contentType(MediaType.APPLICATION_JSON)
                .body(new CategoryDtos.CreateRequest("LAB-GLASS", "Lab Glassware", "Beakers and flasks"))
                .retrieve()
                .toEntity(CategoryDtos.Response.class);

        assertThat(created.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(created.getHeaders().getLocation()).isNotNull();
        Long id = created.getBody().id();

        PageResponse<CategoryDtos.Response> listed = client.get()
                .uri("/categories?q=glass&active=true")
                .retrieve()
                .body(new ParameterizedTypeReference<>() {});
        assertThat(listed.content()).extracting(CategoryDtos.Response::id).contains(id);

        CategoryDtos.Response updated = client.put()
                .uri("/categories/{id}", id)
                .contentType(MediaType.APPLICATION_JSON)
                .body(new CategoryDtos.UpdateRequest("Laboratory Glassware", "Borosilicate"))
                .retrieve()
                .body(CategoryDtos.Response.class);
        assertThat(updated.name()).isEqualTo("Laboratory Glassware");

        assertThat(client.patch().uri("/categories/{id}/deactivate", id).retrieve().toBodilessEntity().getStatusCode())
                .isEqualTo(HttpStatus.NO_CONTENT);
        assertThat(client.get().uri("/categories/{id}", id).retrieve().body(CategoryDtos.Response.class).active())
                .isFalse();

        assertThat(client.delete().uri("/categories/{id}", id).retrieve().toBodilessEntity().getStatusCode())
                .isEqualTo(HttpStatus.NO_CONTENT);

        Long usedId = jdbc.queryForObject("SELECT id FROM category WHERE code = 'CHEM-SOLV'", Long.class);
        assertThatThrownBy(() -> client.delete().uri("/categories/{id}", usedId).retrieve().toBodilessEntity())
                .isInstanceOf(HttpClientErrorException.class)
                .satisfies(ex -> assertThat(((HttpClientErrorException) ex).getStatusCode())
                        .isEqualTo(HttpStatus.UNPROCESSABLE_CONTENT));
    }
}
```

Create `example-crud/src/test/java/id/autochem/examplecrud/api/ProductApiIT.java`:
```java
package id.autochem.examplecrud.api;

import id.autochem.examplecrud.TestcontainersConfiguration;
import id.autochem.examplecrud.common.PageResponse;
import id.autochem.examplecrud.product.ProductDtos;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.context.annotation.Import;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.web.client.HttpClientErrorException;
import org.springframework.web.client.RestClient;

import java.math.BigDecimal;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Import(TestcontainersConfiguration.class)
class ProductApiIT {

    @LocalServerPort int port;
    @Autowired JdbcTemplate jdbc;

    RestClient client;

    @BeforeEach
    void setUp() {
        client = RestClient.builder().baseUrl("http://localhost:" + port + "/api/v1").build();
    }

    @Test
    void full_crud_lifecycle_and_duplicate_sku_check_work_end_to_end() {
        Long categoryId = jdbc.queryForObject("SELECT id FROM category WHERE code = 'CHEM-SOLV'", Long.class);

        ResponseEntity<ProductDtos.Response> created = client.post()
                .uri("/products")
                .contentType(MediaType.APPLICATION_JSON)
                .body(new ProductDtos.CreateRequest(
                        "SOLV-ETH-5L", "Ethanol 96% (5L)", "Lab ethanol",
                        new BigDecimal("185000.00"), 12, categoryId))
                .retrieve()
                .toEntity(ProductDtos.Response.class);

        assertThat(created.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        Long id = created.getBody().id();
        assertThat(created.getBody().categoryCode()).isEqualTo("CHEM-SOLV");

        assertThatThrownBy(() -> client.post()
                .uri("/products")
                .contentType(MediaType.APPLICATION_JSON)
                .body(new ProductDtos.CreateRequest(
                        "solv-eth-5l", "Duplicate", null,
                        new BigDecimal("100.00"), 1, categoryId))
                .retrieve()
                .toBodilessEntity())
                .isInstanceOf(HttpClientErrorException.Conflict.class);

        PageResponse<ProductDtos.Response> page = client.get()
                .uri("/products?q=ethanol&categoryId=" + categoryId)
                .retrieve()
                .body(new ParameterizedTypeReference<>() {});
        assertThat(page.content()).extracting(ProductDtos.Response::id).contains(id);

        ProductDtos.Response updated = client.put()
                .uri("/products/{id}", id)
                .contentType(MediaType.APPLICATION_JSON)
                .body(new ProductDtos.UpdateRequest(
                        "Ethanol 96% Technical (5L)", "Updated desc",
                        new BigDecimal("190000.00"), 20, categoryId))
                .retrieve()
                .body(ProductDtos.Response.class);
        assertThat(updated.name()).isEqualTo("Ethanol 96% Technical (5L)");
        assertThat(updated.stock()).isEqualTo(20);

        assertThat(client.delete().uri("/products/{id}", id).retrieve().toBodilessEntity().getStatusCode())
                .isEqualTo(HttpStatus.NO_CONTENT);

        assertThatThrownBy(() -> client.get().uri("/products/{id}", id).retrieve().toBodilessEntity())
                .isInstanceOf(HttpClientErrorException.NotFound.class);
    }
}
```

- [ ] **Step 2: Run full Maven verification (`test` + `verify` for all `*IT`)**

Run from `example-crud`: `.\mvnw.cmd verify`
Expected: PASS (`GlobalExceptionHandlerTest`, `CategoryServiceTest`, `CategoryControllerTest`, `ProductServiceTest`, `ProductControllerTest`, `MigrationIT`, `RepositoryPersistenceIT`, `CategoryApiIT`, `ProductApiIT` all pass).

- [ ] **Step 3: Write `example-crud/README.md`**

Create `example-crud/README.md`:
```markdown
# example-crud

Reference Spring Boot 4.2.0 / Java 25 CRUD template aligned with `sesisatu`–`sesisepuluh` conventions.

## Highlights
- **Package-by-feature**: `category`, `product`, `common`
- **Persistence**: PostgreSQL + Flyway (`ddl-auto: validate`, `open-in-view: false`), `@Version` optimistic locking, `@EntityGraph` anti-N+1
- **API & Validation**: Java `record` DTOs, Jakarta Validation, `PageResponse<T>`, OpenAPI Swagger UI (`/swagger-ui`)
- **Error Handling**: RFC 7807/9457 `ProblemDetail` (`400`, `404`, `409`, `422`) + `X-Correlation-Id` MDC propagation

## Run Locally
```powershell
.\mvnw.cmd spring-boot:run
```
Swagger UI: `http://localhost:8080/swagger-ui`

## Run Tests
```powershell
# Unit + @WebMvcTest slice tests
.\mvnw.cmd test

# Full build + Testcontainers PostgreSQL integration tests (*IT)
.\mvnw.cmd verify
```
```

- [ ] **Step 4: Re-run `.\mvnw.cmd verify` after final edit**

Run from `example-crud`: `.\mvnw.cmd verify`
Expected: PASS with zero failures or skipped tests.

- [ ] **Step 5: Verify implementation**

Confirm all files in `example-crud/` exist, Swagger UI path `/swagger-ui` is configured, and no auto git commit was performed.
