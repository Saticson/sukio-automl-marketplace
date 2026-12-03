# Sukio (`code/backend-java`) — Java & Spring Boot Viva / Report Factsheet

Verified directly against `code/backend-java` (`pom.xml` + 68 `.java` files, compiled with JDK 21.0.12 & Maven 3.9.9).

---

## 1. Project Structure & Build System (`Maven` + `Java 21`)
- **Build tool**: Apache Maven **3.9.9** (`mvnw` / `mvnw.cmd`, `pom.xml`).
- **Java version**: **Java 21** (`<java.version>21</java.version>`).
- **Framework**: **Spring Boot 3.3.4** (`spring-boot-starter-parent`).
- **Standard Maven layout**:
  - `src/main/java/com/axiomcloud/` — `config/`, `controller/`, `dto/`, `model/`, `repository/`, `service/`, `service/ml/`
  - `src/main/resources/` — `application.yml`, `application-local.yml`, `application-showcase.yml`, `templates/` (Thymeleaf), `static/` (`css/sukio.css`)
  - `src/test/java/` — test root

### What `pom.xml` Contains
- **Spring Boot Starters**: `spring-boot-starter-web` (REST + Tomcat + Jackson), `spring-boot-starter-data-jpa` (Hibernate + JPA + HikariCP), `spring-boot-starter-validation`, `spring-boot-starter-thymeleaf`, `spring-boot-starter-security`, `spring-boot-starter-test`.
- **Database Drivers**: `org.postgresql:postgresql` (runtime), `com.h2database:h2` (runtime, standalone/showcase).
- **ML & Vision**: `com.github.haifengl:smile-core` & `smile-base` **3.0.2**, `com.microsoft.onnxruntime:onnxruntime` **1.18.0**.
- **Auth, Docs & JSON**: `com.google.firebase:firebase-admin` **9.2.0**, `org.apache.poi:poi` & `poi-ooxml` **5.2.5** (Excel parsing), `com.fasterxml.jackson.datatype:jackson-datatype-jsr310` (`OffsetDateTime` serialization).

---

## 2. Controllers & APIs (9 Controllers + 1 Global Exception Handler)
A **Controller** receives HTTP requests, validates/binds inputs (`@RequestBody`, `@PathVariable`, `@RequestParam`, `MultipartFile`), delegates business logic to `@Service` classes, and returns either JSON (`@RestController` -> `ResponseEntity<DTO>`) or Thymeleaf HTML views (`@Controller`).

- **1 Global Advice**: `ApiExceptionHandler` (`@RestControllerAdvice`) — centralized error-to-JSON mapping.
- **8 REST Controllers (`@RestController`)** + **1 MVC View Controller (`@Controller`)** = **9 controllers**, **68 route mappings** total:

| Controller | Annotation / Base Path | Endpoints | Role |
|---|---|---|---|
| `AuthController` | `@RestController`, `/api` | 2 | User sync/lookup (`/auth/user`, `/auth/user/{firebase_uid}`) |
| `DatasetController` | `@RestController`, `/api` | 14 | Upload CSV/XLSX, profile, quality/EDA/leakage/drift reports, clean, examples |
| `TrainingController` | `@RestController`, `/api` | 9 | Launch AutoML, poll status, list jobs, local GPU spec/sync, experiments |
| `ModelController` | `@RestController`, `/api` | 12 | List/get models, SHAP, LIME, monitoring, deploy/undeploy, download, delete |
| `PredictionController` | `@RestController`, `/api` | 2 | Tabular inference (`/predict`), deployed models list (`/deployed-models`) |
| `MetricsController` | `@RestController`, `/api` | 2 | Job metrics (`/metrics/{job_id}`), dashboard summary |
| `HealthController` | `@RestController` | 3 | `/api/health`, `/api/health/gpu`, `/api` |
| `ShowcaseController` | `@RestController`, `/api/showcase` | 4 | Demo session, guided tours, benchmark suites |
| `FrontendController` | `@Controller` | 20 | Thymeleaf + HTMX pages (`/`, `/dashboard`, `/datasets`, `/training`, `/models`, `/predict`, `/marketplace`, `/hire`, etc.) |

---

## 3. DTOs (Data Transfer Objects — 12 Classes in `dto/`)
- **Used**: Yes — `DashboardSummaryDto`, `DatasetResponseDto`, `ExperimentRunResponseDto`, `ExpertCommissionDto`, `MarketplaceListingDto`, `ModelResponseDto`, `NlpPredictionResponseDto`, `PredictionRequestDto`, `PredictionResponseDto`, `TrainingConfigDto`, `TrainingJobResponseDto`, `VisionPredictionResponseDto`.
- **Purpose**: Decouples public JSON contracts (`@JsonProperty("snake_case")`) from internal JPA `@Entity` classes, prevents over-posting, and formats `JsonNode` / `OffsetDateTime` fields cleanly for Jackson.

---

## 4. Entities (`jakarta.persistence.*`) & Repositories (`JpaRepository`)
- **8 JPA Entities** (`model/*.java`) using `jakarta.persistence.*` (`@Entity`, `@Table`, `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)`, `@Column`) + Hibernate `@JdbcTypeCode(SqlTypes.JSON)` for `JsonNode` columns and `@CreationTimestamp` / `@UpdateTimestamp`:
  1. `UserEntity` -> `users`
  2. `DatasetEntity` -> `datasets`
  3. `TrainingJobEntity` -> `training_jobs`
  4. `ExperimentRunEntity` -> `experiment_runs`
  5. `TrainedModelEntity` -> `trained_models`
  6. `MarketplaceListingEntity` -> `marketplace_listings`
  7. `ExpertCommissionEntity` -> `expert_commissions`
  8. `CommissionProposalEntity` -> `commission_proposals`
- **8 Repositories** (`repository/*.java`): Each is an interface extending `JpaRepository<Entity, ID>` (e.g., `DatasetRepository extends JpaRepository<DatasetEntity, Integer>`). Spring Data JPA generates proxy implementations at startup (no manual SQL boilerplate for CRUD).

---

## 5. Database Connection, JDBC & `ResultSet` Extraction
- **Connection Pooling**: **HikariCP** (`com.zaxxer.hikari.HikariDataSource`) auto-configured by `spring-boot-starter-data-jpa`.
- **Config (`application.yml` / `application-showcase.yml`)**:
  - Production: `jdbc:postgresql://localhost:5432/sigmacloud` (`org.postgresql.Driver`, `PostgreSQLDialect`)
  - Local / Showcase: `jdbc:h2:mem:axiomcloud_showcase;MODE=PostgreSQL` (`org.h2.Driver`, `H2Dialect`)
- **Imports for DB/Persistence**: `jakarta.persistence.*`, `org.springframework.data.jpa.repository.JpaRepository`, `org.hibernate.annotations.*` (drivers `org.postgresql.Driver` / `org.h2.Driver` loaded at runtime via `pom.xml`).
- **JDBC & `ResultSet` extraction**: There is **no manual `DriverManager` / raw `ResultSet` loop** in application code. Hibernate ORM sits on top of HikariCP JDBC: it acquires a `java.sql.Connection`, executes `PreparedStatement`, reads the JDBC `ResultSet`, and hydrates `@Entity` Java objects automatically.

---

## 6. Data Flow: SQL -> JSON (Jackson)
1. HTTP request hits **Spring Security FilterChain** (`OncePerRequestFilter`).
2. `DispatcherServlet` routes URL via `@GetMapping`/`@PostMapping` to `@RestController`.
3. Controller calls `@Service` -> `JpaRepository` method.
4. **Hibernate + HikariCP (JDBC)** runs SQL against PostgreSQL/H2 -> extracts `ResultSet` -> maps rows to `@Entity`.
5. `@Service` converts `@Entity` -> `ResponseDto` (with `@JsonProperty` annotations).
6. **Jackson (`ObjectMapper` + `jackson-datatype-jsr310`)** serializes `ResponseDto` + `JsonNode` + `OffsetDateTime` -> **HTTP JSON response**.

---

## 7. Spring Framework, Beans, Object Instantiation, Inheritance, Interfaces & LLD
- **Spring Framework & Beans**: `@SpringBootApplication` + `@EnableAsync` (`AxiomCloudApplication`) scans `com.axiomcloud.*` and registers singleton Spring Beans (`@RestController`, `@Controller`, `@Service`, `@Repository`, `@Component`, `@Configuration`, plus explicit `@Bean` methods in `AsyncConfig`, `SecurityConfig`, `ShowcaseSecurityConfig`).
- **Object Instantiation**:
  - **Spring-managed beans**: Instantiated once by the Spring IoC container and wired via **constructor injection** (no field `@Autowired`).
  - **Per-request / transient objects**: DTOs, `@Entity` instances, `PipelineBundle`, and Smile/ONNX tensors are instantiated per request/job.
- **Inheritance**:
  - `FirebaseAuthenticationFilter extends OncePerRequestFilter`
  - `ShowcaseAuthenticationFilter extends OncePerRequestFilter`
  - `RequestIdFilter extends OncePerRequestFilter`
- **Interfaces**:
  - 8 `JpaRepository<T, ID>` sub-interfaces (`DatasetRepository`, `TrainingJobRepository`, etc.)
  - `MarketplaceDataInitializer implements CommandLineRunner`
  - `PipelineBundle implements Serializable`
- **Security Classes**: `SecurityConfig` (`@Profile("!showcase")`, stateless JWT/Firebase via `FirebaseAuthenticationFilter`, CORS), `ShowcaseSecurityConfig` (`@Profile("showcase")`, CSRF cookie + `ShowcaseAuthenticationFilter`), `FirebaseConfig`, `RequestIdFilter`.
- **LLD Patterns**:
  - **Layered MVC** (`Controller -> Service -> Repository -> Entity`)
  - **Repository Pattern** (`JpaRepository` abstractions)
  - **DTO Pattern** (`dto/*`)
  - **Facade Pattern** (`TrainingService`, `MlEngineClient`)
  - **Pipeline / Strategy Pattern** (`service/ml/*`: `SmileDataPreprocessor`, `SmileTrainer`, `SmileInferenceEngine`, `OnnxVisionEngine`, `TabularProfiler`, `ConformalPredictor`, `CounterfactualRecourseEngine`, `LabelNoiseDetector`)
  - **Chain of Responsibility** (Spring Security `SecurityFilterChain` + `OncePerRequestFilter`)

---

## 8. AutoML Pipeline Controllers & Storage
- **AutoML Controllers**:
  1. `DatasetController` — upload CSV/XLSX, profile, quality/EDA/leakage/drift checks
  2. `TrainingController` — launch async training (`@EnableAsync` + `trainingExecutor` bean), track `TrainingJobEntity` & `ExperimentRunEntity`, local GPU agent sync
  3. `ModelController` — trained model leaderboard, SHAP/LIME explainability, deploy/undeploy, artifact download
  4. `PredictionController` — live inference via `SmileInferenceEngine` / `OnnxVisionEngine`
- **Storage (`StorageProperties.java`)**: Local filesystem directories auto-created via `@PostConstruct`:
  - `./storage/datasets` (or `./storage-showcase/datasets`)
  - `./storage/models` (serialized `PipelineBundle` `.bin` & `.onnx` artifacts)
  - `./storage/reports`
