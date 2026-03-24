# Dependency Glossaries by Ecosystem

Reference for Phase 7 (Dependency Analysis). Load this file to explain common packages without requiring a web search. If a package is not listed here, fall back to `WebSearch`.

---

## npm / Node.js / TypeScript

### HTTP & Web Frameworks
| Package | Role | One-liner |
|---------|------|-----------|
| `express` | Web framework | Minimal, flexible HTTP server framework; de facto Node.js standard |
| `fastify` | Web framework | High-performance HTTP framework with built-in schema validation |
| `hono` | Web framework | Ultra-lightweight multi-runtime HTTP framework (Cloudflare Workers, Bun, Deno) |
| `koa` | Web framework | Minimal middleware-based framework from the Express team |
| `next` | Full-stack React | React framework with SSR, file-based routing, API routes, and edge runtime |
| `nuxt` | Full-stack Vue | Vue equivalent of Next.js — SSR, file routing, composables |
| `@nestjs/core` | Backend framework | Opinionated Angular-style Node.js framework with DI, decorators, modules |
| `hapi` | Web framework | Configuration-centric enterprise HTTP framework |
| `restify` | REST framework | Strict REST-optimized framework used by npm's own registry |

### HTTP Clients
| Package | Role | One-liner |
|---------|------|-----------|
| `axios` | HTTP client | Promise-based HTTP client with interceptors, auto JSON parsing |
| `node-fetch` / `undici` | HTTP client | Fetch API implementation for Node.js |
| `got` | HTTP client | Feature-rich HTTP client with streams, retries, pagination support |
| `superagent` | HTTP client | Chainable HTTP client, popular in tests |

### Database & ORM
| Package | Role | One-liner |
|---------|------|-----------|
| `prisma` | ORM | Type-safe ORM with schema-first approach and migration tooling |
| `typeorm` | ORM | Decorator-based ORM supporting Active Record and Data Mapper patterns |
| `sequelize` | ORM | Mature Promise-based ORM for SQL databases |
| `drizzle-orm` | ORM | Lightweight type-safe SQL query builder / ORM |
| `knex` | Query builder | SQL query builder (not full ORM), used under many ORMs |
| `mongoose` | MongoDB ODM | Schema-based MongoDB object modeling |
| `pg` | PostgreSQL | Low-level PostgreSQL driver |
| `mysql2` | MySQL | Fast MySQL driver with Promise support |
| `better-sqlite3` | SQLite | Synchronous SQLite bindings for Node.js |
| `redis` / `ioredis` | Redis client | Redis client; `ioredis` has cluster/sentinel support |
| `@prisma/client` | ORM runtime | Auto-generated Prisma query client |

### Auth & Security
| Package | Role | One-liner |
|---------|------|-----------|
| `jsonwebtoken` | JWT | Sign and verify JSON Web Tokens |
| `passport` | Auth middleware | Authentication middleware with 500+ strategy plugins |
| `bcrypt` / `bcryptjs` | Password hashing | bcrypt password hashing; `bcryptjs` is pure JS (no native deps) |
| `argon2` | Password hashing | Modern password hashing (recommended over bcrypt) |
| `helmet` | HTTP security | Sets security-related HTTP headers (CSP, HSTS, etc.) |
| `cors` | CORS | Express/Fastify middleware for Cross-Origin Resource Sharing |
| `express-rate-limit` | Rate limiting | IP-based rate limiting middleware for Express |
| `crypto-js` | Crypto | Pure-JS cryptographic algorithms |

### Validation & Serialization
| Package | Role | One-liner |
|---------|------|-----------|
| `zod` | Schema validation | TypeScript-first schema declaration and validation library |
| `joi` | Schema validation | Object schema validation, popular in Express/Hapi apps |
| `yup` | Schema validation | Schema builder for form/object validation, popular with Formik |
| `class-validator` | Validation | Decorator-based validation for TypeScript classes |
| `superstruct` | Schema validation | Composable struct-based validation |
| `ajv` | JSON Schema | Fast JSON Schema validator; used internally by many frameworks |

### CLI & Config
| Package | Role | One-liner |
|---------|------|-----------|
| `commander` | CLI parsing | Argument parser and subcommand framework for Node.js CLIs |
| `yargs` | CLI parsing | Feature-rich argv parser with built-in help generation |
| `meow` | CLI parsing | Minimal CLI helper |
| `chalk` | Terminal colors | Terminal string styling (colors, bold, etc.) |
| `ora` | Terminal spinner | Elegant terminal spinner for async operations |
| `inquirer` | Interactive prompts | Interactive command-line prompts (select, input, confirm) |
| `dotenv` | Env loading | Loads `.env` file into `process.env` |
| `config` / `convict` | Config | Hierarchical config management with schema validation |

### Testing
| Package | Role | One-liner |
|---------|------|-----------|
| `jest` | Test framework | All-in-one test runner, assertion, and mocking framework |
| `vitest` | Test framework | Vite-native test framework, API-compatible with Jest but faster |
| `mocha` | Test runner | Flexible test runner (needs separate assertion/mock libraries) |
| `chai` | Assertions | BDD/TDD assertion library, pairs with Mocha |
| `sinon` | Mocking | Standalone spies, stubs, and mocks |
| `supertest` | HTTP testing | HTTP assertion library for testing Express/Fastify routes |
| `@testing-library/react` | UI testing | React component testing focused on user behavior |
| `cypress` | E2E testing | Browser-based end-to-end testing |
| `playwright` | E2E testing | Multi-browser automation for E2E and integration tests |

### Observability & Logging
| Package | Role | One-liner |
|---------|------|-----------|
| `pino` | Logging | Fast, low-overhead JSON logger |
| `winston` | Logging | Multi-transport logger with log levels and formatting |
| `morgan` | HTTP logging | HTTP request logger middleware for Express |
| `@opentelemetry/*` | Tracing | OpenTelemetry SDK for distributed tracing and metrics |

### Build & Dev Tools
| Package | Role | One-liner |
|---------|------|-----------|
| `typescript` | Type checker | JavaScript superset with static types |
| `esbuild` | Bundler | Extremely fast JS/TS bundler and minifier |
| `vite` | Dev server + bundler | Fast dev server with HMR and optimized production builds |
| `webpack` | Bundler | Feature-rich module bundler (older, more configurable) |
| `tsx` / `ts-node` | TS runner | Run TypeScript files directly without pre-compilation |
| `eslint` | Linter | Pluggable JavaScript/TypeScript linter |
| `prettier` | Formatter | Opinionated code formatter |
| `husky` | Git hooks | Easy Git hooks (pre-commit, pre-push) |

### Utilities
| Package | Role | One-liner |
|---------|------|-----------|
| `lodash` | Utility library | Utility functions for arrays, objects, strings |
| `date-fns` / `dayjs` | Date handling | Date manipulation; alternatives to Moment.js |
| `uuid` | UUID generation | Generates RFC-compliant UUIDs |
| `nanoid` | ID generation | Tiny, secure URL-friendly unique ID generator |
| `p-limit` / `p-queue` | Concurrency | Limit concurrent async operations |
| `rxjs` | Reactive | Reactive programming with observables (used by Angular) |
| `socket.io` | WebSockets | Real-time bidirectional event-based communication |
| `bull` / `bullmq` | Job queue | Redis-backed job and message queue |

---

## PyPI / Python

### Web Frameworks
| Package | Role | One-liner |
|---------|------|-----------|
| `fastapi` | API framework | Modern async API framework with automatic OpenAPI docs |
| `flask` | Web framework | Minimal WSGI web framework — "micro" framework |
| `django` | Full-stack framework | Batteries-included framework: ORM, auth, admin, forms |
| `starlette` | ASGI toolkit | Lightweight async framework; FastAPI is built on it |
| `tornado` | Async web | Async networking library and web framework |
| `aiohttp` | Async HTTP | Async HTTP client/server library |
| `uvicorn` | ASGI server | Fast ASGI server (used to run FastAPI/Starlette) |
| `gunicorn` | WSGI server | Production WSGI server (used to run Flask/Django) |

### HTTP Clients
| Package | Role | One-liner |
|---------|------|-----------|
| `requests` | HTTP client | Simple, human-friendly HTTP library |
| `httpx` | HTTP client | `requests`-compatible async/sync HTTP client |
| `aiohttp` | Async HTTP client | Async HTTP client (also a server) |

### Database & ORM
| Package | Role | One-liner |
|---------|------|-----------|
| `sqlalchemy` | ORM + SQL toolkit | Most powerful Python ORM; supports both ORM and Core SQL |
| `alembic` | Migrations | Database migration tool for SQLAlchemy |
| `django` | ORM (built-in) | Django's ORM is bundled with the framework |
| `peewee` | ORM | Small, simple ORM for SQLite/MySQL/PostgreSQL |
| `tortoise-orm` | Async ORM | Django-inspired async ORM |
| `psycopg2` / `psycopg` | PostgreSQL | PostgreSQL adapter; `psycopg` is the v3 async version |
| `pymysql` / `mysqlclient` | MySQL | MySQL drivers |
| `pymongo` | MongoDB | Official MongoDB Python driver |
| `motor` | Async MongoDB | Async MongoDB driver built on pymongo |
| `redis` / `aioredis` | Redis | Redis clients; `aioredis` for async |
| `elasticsearch-py` | Elasticsearch | Official Elasticsearch client |

### Auth & Security
| Package | Role | One-liner |
|---------|------|-----------|
| `python-jose` / `pyjwt` | JWT | JWT encode/decode |
| `passlib` | Password hashing | Comprehensive password hashing library (bcrypt, argon2) |
| `cryptography` | Crypto | Low-level cryptographic primitives |
| `python-dotenv` | Env loading | Loads `.env` files into environment variables |
| `pydantic-settings` | Config | Settings management using Pydantic (for FastAPI) |

### Validation & Serialization
| Package | Role | One-liner |
|---------|------|-----------|
| `pydantic` | Data validation | Data validation and settings using Python type hints |
| `marshmallow` | Serialization | Object serialization/deserialization with schema validation |
| `cerberus` | Validation | Lightweight data validation library |
| `attrs` | Data classes | Classes without boilerplate (predates Python dataclasses) |

### CLI
| Package | Role | One-liner |
|---------|------|-----------|
| `click` | CLI framework | Composable CLI with decorators |
| `typer` | CLI framework | Click-based CLI framework with type hints |
| `argparse` | CLI parsing | Standard library argument parser |
| `rich` | Terminal UI | Rich text and beautiful formatting in the terminal |

### Testing
| Package | Role | One-liner |
|---------|------|-----------|
| `pytest` | Test framework | Most popular Python test framework |
| `pytest-asyncio` | Async testing | pytest plugin for testing async functions |
| `httpx` | HTTP testing | Used with `TestClient` for FastAPI testing |
| `factory-boy` | Test factories | Fixtures replacement using factory pattern |
| `faker` | Fake data | Generate realistic fake data for tests |
| `unittest.mock` | Mocking | Standard library mocking |

### Data & ML
| Package | Role | One-liner |
|---------|------|-----------|
| `pandas` | Data frames | Data analysis and manipulation with DataFrame API |
| `numpy` | Numerical | Fundamental array computing package |
| `scipy` | Scientific computing | Scientific algorithms built on NumPy |
| `scikit-learn` | ML | Machine learning algorithms |
| `torch` | Deep learning | PyTorch deep learning framework |
| `tensorflow` | Deep learning | TensorFlow deep learning framework |
| `celery` | Task queue | Distributed task queue for async/scheduled jobs |

---

## Go Modules

### Web Frameworks & HTTP
| Module | Role | One-liner |
|--------|------|-----------|
| `github.com/gin-gonic/gin` | Web framework | Fast HTTP framework with routing, middleware, JSON binding |
| `github.com/labstack/echo/v4` | Web framework | Minimalist high-performance web framework |
| `github.com/gofiber/fiber/v2` | Web framework | Express-inspired framework built on fasthttp |
| `github.com/go-chi/chi/v5` | Router | Lightweight, composable router; middleware-friendly |
| `net/http` | Standard library | Go's built-in HTTP server — used directly in many projects |

### Database & ORM
| Module | Role | One-liner |
|--------|------|-----------|
| `gorm.io/gorm` | ORM | Feature-rich ORM for Go; supports PostgreSQL, MySQL, SQLite |
| `gorm.io/driver/*` | GORM drivers | Database-specific drivers for GORM |
| `github.com/jmoiron/sqlx` | SQL extension | Extensions to `database/sql` — named queries, struct scanning |
| `github.com/lib/pq` | PostgreSQL | Pure Go PostgreSQL driver |
| `github.com/go-redis/redis/v8` | Redis | Full-featured Redis client |
| `go.mongodb.org/mongo-driver` | MongoDB | Official MongoDB Go driver |

### Config & CLI
| Module | Role | One-liner |
|--------|------|-----------|
| `github.com/spf13/cobra` | CLI framework | CLI framework used by kubectl, Hugo, GitHub CLI |
| `github.com/spf13/viper` | Config | Config solution supporting env vars, flags, config files |
| `github.com/spf13/pflag` | Flag parsing | POSIX-compliant flag parsing; pairs with Cobra |

### Async & Concurrency
| Module | Role | One-liner |
|--------|------|-----------|
| `golang.org/x/sync` | Sync primitives | `errgroup`, `singleflight`, and other sync utilities |
| `github.com/sourcegraph/conc` | Concurrency | Structured concurrency utilities |

### Logging & Observability
| Module | Role | One-liner |
|--------|------|-----------|
| `go.uber.org/zap` | Logging | Blazing fast, structured, leveled logging |
| `github.com/rs/zerolog` | Logging | Zero-allocation JSON logger |
| `github.com/sirupsen/logrus` | Logging | Structured logger with hooks (older but widely used) |
| `go.opentelemetry.io/otel` | Tracing | OpenTelemetry Go SDK |
| `github.com/prometheus/client_golang` | Metrics | Prometheus metrics instrumentation |

### Utilities
| Module | Role | One-liner |
|--------|------|-----------|
| `github.com/pkg/errors` | Error wrapping | Error wrapping with stack traces (predates `fmt.Errorf %w`) |
| `github.com/google/uuid` | UUID | UUID generation |
| `github.com/stretchr/testify` | Testing | Assertion, require, mock, and suite packages for tests |
| `github.com/golang-jwt/jwt/v5` | JWT | JWT parsing and generation |

---

## Cargo / Rust

| Crate | Role | One-liner |
|-------|------|-----------|
| `tokio` | Async runtime | The de facto async runtime for Rust |
| `serde` + `serde_json` | Serialization | Serialization framework; `serde_json` for JSON |
| `axum` | Web framework | Ergonomic async web framework built on hyper and tokio |
| `actix-web` | Web framework | High-performance actor-based web framework |
| `warp` | Web framework | Composable filter-based web framework |
| `reqwest` | HTTP client | Ergonomic async HTTP client built on hyper |
| `hyper` | HTTP | Low-level async HTTP library (used by most frameworks) |
| `clap` | CLI parsing | Powerful CLI argument parser with derive macros |
| `anyhow` | Error handling | Flexible error handling for application code |
| `thiserror` | Error handling | Derive macro for custom error types (libraries) |
| `tracing` | Structured logging | Application-level tracing and structured diagnostics |
| `sqlx` | Database | Async SQL library with compile-time query checking |
| `diesel` | ORM | Safe, high-performance ORM and query builder |
| `sea-orm` | ORM | Async ORM built on sqlx |
| `redis` | Redis client | Redis client for Rust |
| `rayon` | Parallelism | Data-parallelism library using work-stealing |
| `chrono` | Date/time | Date and time library |
| `uuid` | UUID | UUID generation |
| `config` | Config | Layered configuration system |

---

## Maven / Gradle (Java)

### Spring Ecosystem
| Artifact | Role | One-liner |
|----------|------|-----------|
| `spring-boot-starter-web` | Web | Spring MVC + embedded Tomcat for REST APIs |
| `spring-boot-starter-data-jpa` | ORM | JPA/Hibernate with Spring Data repositories |
| `spring-boot-starter-security` | Auth | Authentication, authorization, CSRF protection |
| `spring-boot-starter-validation` | Validation | Bean Validation (JSR-380) with Hibernate Validator |
| `spring-boot-starter-actuator` | Observability | Health checks, metrics, info endpoints |
| `spring-cloud-*` | Microservices | Service discovery, config server, circuit breaker |
| `spring-boot-starter-cache` | Caching | Spring's caching abstraction |
| `spring-boot-starter-amqp` | Messaging | RabbitMQ integration |
| `spring-kafka` | Messaging | Apache Kafka integration |

### Database
| Artifact | Role | One-liner |
|----------|------|-----------|
| `postgresql` | Driver | PostgreSQL JDBC driver |
| `mysql-connector-java` | Driver | MySQL JDBC driver |
| `h2` | In-memory DB | In-memory database for testing |
| `flyway-core` | Migrations | SQL migration tool |
| `liquibase-core` | Migrations | Database change management |
| `mongodb-driver-sync` | MongoDB | Official MongoDB Java driver |
| `jedis` / `lettuce-core` | Redis | Redis clients; `lettuce` is async |

### Utilities
| Artifact | Role | One-liner |
|----------|------|-----------|
| `lombok` | Boilerplate reduction | Annotations to auto-generate getters, builders, constructors |
| `mapstruct` | Bean mapping | Compile-time type-safe bean mapper |
| `jackson-databind` | JSON | JSON serialization/deserialization |
| `guava` | Utilities | Google's utility library for collections, caching, I/O |
| `commons-lang3` | Utilities | Apache Commons string/object utilities |
| `slf4j-api` + `logback` | Logging | SLF4J logging facade with Logback implementation |

### Testing
| Artifact | Role | One-liner |
|----------|------|-----------|
| `junit-jupiter` (JUnit 5) | Test framework | Modern Java test framework |
| `mockito-core` | Mocking | Mocking framework for unit tests |
| `spring-boot-starter-test` | Test bundle | JUnit 5 + Mockito + AssertJ + more |
| `testcontainers` | Integration tests | Real Docker containers for database/service testing |
| `rest-assured` | HTTP testing | REST API testing DSL |

---

## When to Fall Back to WebSearch

Use `WebSearch "<package-name> <ecosystem> purpose"` when:
- The package is not listed above
- The version is significantly newer and behavior may have changed
- The package name is ambiguous (common word, multiple packages with similar names)
- The project uses a niche framework not covered here (e.g., NestJS decorators, Spring Batch, specific cloud SDKs)
