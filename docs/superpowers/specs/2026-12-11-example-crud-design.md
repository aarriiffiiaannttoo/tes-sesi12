# Example CRUD Design Specification

**Date:** 2026-12-11  
**Target Directory:** `example-crud/` (`c:\belajar-spring\hacktiv8\example-crud`)  
**Status:** Approved for implementation planning

---

## 1. Goal & Scope

Build a clean, efficient, production-style Spring Boot basic CRUD reference project (`example-crud`) aligned with the conventions established across `sesisatu`–`sesisepuluh`:

- **Domain:** General master-data CRUD with two related entities — `Category` (parent) and `Product` (child, `@ManyToOne`) — neutral enough to reuse as a starter template while demonstrating relationship validation, anti-N+1 loading, unique code/SKU enforcement, soft-deactivation, and guarded hard deletion.
- **Included:** Java 25, Spring Boot 4.2.0, PostgreSQL + Flyway (`ddl-auto: validate`, `open-in-view: false`), Lombok (`@Getter`, `@NoArgsConstructor(access = AccessLevel.PROTECTED)`, `@RequiredArgsConstructor`), package-by-feature flat layout, Java `record` DTOs with Jakarta Validation, `PageResponse<T>` pagination, `ProblemDetail` (RFC 7807/9457) error handling with `CorrelationIdFilter`, and OpenAPI/Swagger UI (`springdoc-openapi-starter-webmvc-ui:3.2.1`).
- **Out of Scope (YAGNI):** Authentication/JWT/RBAC, multi-tenancy, Hibernate Envers, idempotency keys, microservices/Spring Cloud, and MapStruct.

---

## 2. Architecture & Package Layout

Package-by-feature flat layout under `id.autochem.examplecrud`:

```text
id.autochem.examplecrud
├── ExampleCrudApplication.java
├── common/
│   ├── BusinessRuleException.java
│   ├── CorrelationIdFilter.java
│   ├── DuplicateResourceException.java
│   ├── GlobalExceptionHandler.java
│   ├── NotFoundException.java
│   └── PageResponse.java
├── category/
│   ├── Category.java
│   ├── CategoryController.java
│   ├── CategoryDtos.java
│   ├── CategoryRepository.java
│   └── CategoryService.java
└── product/
    ├── Product.java
    ├── ProductController.java
    ├── ProductDtos.java
    ├── ProductRepository.java
    └── ProductService.java
```

---

## 3. Database Schema & Persistence

- **Flyway migrations** following team naming format `V<seq>_<DDMMYYYY>_<HHMM>__<description>.sql`:
  - `V1_11122026_1650__init_schema.sql`:
    - `category`: `id` (`BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY`), `code` (`VARCHAR(20) NOT NULL UNIQUE`), `name` (`VARCHAR(120) NOT NULL`), `description` (`VARCHAR(255)`), `active` (`BOOLEAN NOT NULL DEFAULT TRUE`), `version` (`BIGINT NOT NULL DEFAULT 0`), `created_at` (`TIMESTAMPTZ NOT NULL`), `updated_at` (`TIMESTAMPTZ NOT NULL`).
    - `product`: `id` (`BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY`), `sku` (`VARCHAR(30) NOT NULL UNIQUE`), `name` (`VARCHAR(150) NOT NULL`), `description` (`VARCHAR(500)`), `price` (`NUMERIC(19, 2) NOT NULL CHECK (price >= 0)`), `stock` (`INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0)`), `category_id` (`BIGINT NOT NULL REFERENCES category(id)`), `active` (`BOOLEAN NOT NULL DEFAULT TRUE`), `version` (`BIGINT NOT NULL DEFAULT 0`), `created_at` (`TIMESTAMPTZ NOT NULL`), `updated_at` (`TIMESTAMPTZ NOT NULL`).
    - Indexes: `idx_category_active_code` on `category(active, code)`, `idx_product_category_id` on `product(category_id)`, `idx_product_active_name` on `product(active, name)`.
  - `V2_11122026_1651__seed_master_data.sql`: sample categories and products so the API is immediately browsable on startup.
- **JPA Entities**:
  - `@Getter`, `@NoArgsConstructor(access = AccessLevel.PROTECTED)`, no public `@Setter`.
  - Created via static factories `Category.of(...)` / `Product.of(...)`; mutated via domain methods `update(...)`, `deactivate()`, `activate()`.
  - `@Version` for optimistic locking; `@PrePersist`/`@PreUpdate` for `createdAt`/`updatedAt`.
  - `Product.category` uses `@ManyToOne(fetch = FetchType.LAZY, optional = false)`.
- **Repositories**:
  - `CategoryRepository extends JpaRepository<Category, Long>, JpaSpecificationExecutor<Category>`
  - `ProductRepository extends JpaRepository<Product, Long>, JpaSpecificationExecutor<Product>`
  - Anti-N+1 on `ProductRepository`: `@EntityGraph(attributePaths = "category")` on `findAll(Specification<Product>, Pageable)` and `findWithCategoryById(Long id)`.

---

## 4. DTOs, Services & REST API

- **DTOs**: Nested `public record` types inside `public final class CategoryDtos` and `ProductDtos`:
  - `CategoryDtos`: `CreateRequest(code, name, description)`, `UpdateRequest(name, description)`, `Response(id, code, name, description, active, version, createdAt, updatedAt)` with `Response.from(Category)`.
  - `ProductDtos`: `CreateRequest(sku, name, description, price, stock, categoryId)`, `UpdateRequest(name, description, price, stock, categoryId)`, `Response(id, sku, name, description, price, stock, categoryId, categoryCode, categoryName, active, version, createdAt, updatedAt)` with `Response.from(Product)`.
  - Code/SKU formats validated with `@NotBlank`, `@Size`, `@Pattern(regexp = "^[A-Za-z0-9_-]+$")`; prices with `@NotNull @DecimalMin("0.00") @Digits(integer = 17, fraction = 2)`; stock with `@NotNull @Min(0)`.
- **Services**:
  - `@Service`, `@RequiredArgsConstructor`, `@Transactional(readOnly = true)` at class level, `@Transactional` on write methods.
  - Business invariants:
    - Duplicate `code` / `sku` (case-insensitive) -> `DuplicateResourceException` (HTTP 409).
    - Missing entity -> `NotFoundException` (HTTP 404).
    - Creating/updating a `Product` under an inactive `Category` -> `BusinessRuleException` (HTTP 422).
    - Deleting a `Category` that still has `Product` rows -> `BusinessRuleException` (HTTP 422).
- **Controllers**:
  - `/api/v1/categories` and `/api/v1/products`, documented with Springdoc OpenAPI annotations (`@Tag`, `@Operation`, `@ApiResponse`).
  - Endpoints for both resources:
    - `POST` -> `201 Created` + `Location` header + `Response`
    - `GET` (supports `q`, `active`, `Pageable`, plus `categoryId` on products) -> `200 OK` + `PageResponse<Response>`
    - `GET /{id}` -> `200 OK`
    - `PUT /{id}` -> `200 OK` (`code`/`sku` remain immutable)
    - `PATCH /{id}/deactivate` and `PATCH /{id}/activate` -> `204 No Content` (idempotent)
    - `DELETE /{id}` -> `204 No Content`

---

## 5. Error Handling, Observability & Testing

- `CorrelationIdFilter` (`OncePerRequestFilter`, `@Order(Ordered.HIGHEST_PRECEDENCE)`) reads/generates `X-Correlation-Id`, binds MDC key `correlationId`, and echoes the header on responses.
- `GlobalExceptionHandler` (`@RestControllerAdvice extends ResponseEntityExceptionHandler`) returns `ProblemDetail` (`application/problem+json`) enriched with `correlationId` and `timestamp`:
  - `400`: `MethodArgumentNotValidException` (`errors` sorted list), malformed JSON, `PropertyReferenceException` (invalid sort property), `MethodArgumentTypeMismatchException`.
  - `404`: `NotFoundException`.
  - `409`: `DuplicateResourceException`, `ObjectOptimisticLockingFailureException`, `DataIntegrityViolationException`.
  - `422`: `BusinessRuleException` (`HttpStatus.UNPROCESSABLE_CONTENT`).
- **Verification Layers**:
  - Unit tests (`*ServiceTest`) with JUnit 5 & Mockito.
  - Web slice tests (`*ControllerTest`, `GlobalExceptionHandlerTest`) with `@WebMvcTest` & `@MockitoBean`.
  - Integration tests (`MigrationIT`, `CategoryApiIT`, `ProductApiIT`) via `maven-failsafe-plugin` against Testcontainers PostgreSQL (`postgres:17-alpine`) + Flyway.
