# Language-Specific Exploration Patterns

Reference for Phase 1 (Orient) and Phase 3 (Module Decomposition). Load this file once the primary language is identified in Phase 1.

---

## Go

**Entry points:**
- `main.go` at the repo root or `cmd/<name>/main.go` for multi-binary repos
- Read `go.mod` for the module path and Go version
- `go.sum` is auto-generated — skip it

**Module boundaries:**
- Each directory is a package; the directory name is the package name (usually)
- Exported symbols = capitalized identifiers (`FuncName`, `TypeName`, `ConstName`)
- Internal packages (`internal/`) are only importable by code in the parent tree

**Finding public interfaces:**
```bash
# List all exported functions in a package
grep -rn "^func [A-Z]" <pkg-dir> --include="*.go"
# Find interface definitions
grep -rn "^type.*interface" <project-root> --include="*.go"
# Find struct definitions
grep -rn "^type.*struct" <project-root> --include="*.go"
```

**Module dependency graph:**
```bash
# Who imports whom
grep -rn "\"<module-path>/<pkg>\"" <project-root> --include="*.go" | grep import
# Or use go tools if available
go list -m all 2>/dev/null
```

**Key files to read first:**
1. `go.mod` — module name, Go version, dependencies
2. `cmd/<name>/main.go` — entry point, flag parsing, subcommand setup
3. `internal/` root files — core domain packages
4. Any file named `handler.go`, `server.go`, `router.go`, `service.go`

**Common structure patterns:**
- `cmd/` — binary entry points
- `internal/` — private packages (not importable by external code)
- `pkg/` — public reusable packages
- `api/` — protobuf/OpenAPI definitions

---

## Python

**Entry points:**
- `pyproject.toml` → `[project.scripts]` section for CLI entry points
- `setup.py` / `setup.cfg` → `entry_points` → `console_scripts`
- `__main__.py` in a package enables `python -m <package>`
- Look for `if __name__ == "__main__":` blocks

**Module boundaries:**
- A directory with `__init__.py` is a package
- `__all__` in `__init__.py` defines the public API
- Convention: single underscore prefix (`_func`) = private, double (`__func`) = name-mangled

**Finding public interfaces:**
```bash
# All class definitions
grep -rn "^class " <project-root> --include="*.py"
# All top-level function definitions (public)
grep -rn "^def [a-z]" <project-root> --include="*.py" | grep -v "def _"
# Type annotations (Python 3.5+)
grep -rn "def.*->.*:" <project-root> --include="*.py" | head -40
# Pydantic models (common for API shapes)
grep -rn "class.*BaseModel" <project-root> --include="*.py"
# dataclasses
grep -rn "@dataclass" <project-root> --include="*.py"
```

**Module dependency graph:**
```bash
# Find all imports of a specific module
grep -rn "from <module> import\|import <module>" <project-root> --include="*.py"
```

**Key files to read first:**
1. `pyproject.toml` or `setup.py` — project metadata, dependencies, entry points
2. `<package>/__init__.py` — public API surface
3. Files named `app.py`, `main.py`, `cli.py`, `server.py`, `api.py`
4. `models.py` or `models/` — data definitions
5. `routes.py` or `views.py` — for web frameworks

**Common framework signals:**
- `FastAPI` / `Flask` / `Django` — look for `app = FastAPI()`, `@app.route`, `urlpatterns`
- `Click` / `Typer` — look for `@click.command()`, `@app.command()`
- `Celery` — look for `@app.task`
- `SQLAlchemy` — look for `class.*Base`, `Column`, `relationship`

---

## TypeScript / JavaScript

**Entry points:**
- `package.json` → `"main"` (CJS entry), `"module"` (ESM entry), `"exports"` (conditional exports), `"bin"` (CLI)
- For apps: look for `src/index.ts`, `src/main.ts`, `src/app.ts`, `pages/_app.tsx` (Next.js), `src/server.ts`
- `tsconfig.json` → `"rootDir"` shows where source lives

**Module boundaries:**
- Barrel files: `index.ts` re-exports from sibling files — this IS the public API of a directory
- `export` keyword marks public symbols; no `export` = file-private

**Finding public interfaces:**
```bash
# All exports from index files (barrel files)
grep -rn "^export" <project-root>/src --include="*.ts" | grep "index.ts"
# Interface definitions
grep -rn "^export interface\|^export type" <project-root>/src --include="*.ts" | head -40
# Function exports
grep -rn "^export (async )?function\|^export const.*=.*=>" <project-root>/src --include="*.ts" | head -40
# Class exports
grep -rn "^export (default )?class" <project-root>/src --include="*.ts" | head -20
```

**Module dependency graph:**
```bash
# Who imports a specific module
grep -rn "from ['\"].*<module-name>['\"]" <project-root>/src --include="*.ts"
# Find all relative imports (internal deps)
grep -rn "from '\.\." <project-root>/src --include="*.ts" | head -40
```

**Key files to read first:**
1. `package.json` — scripts, dependencies, entry points
2. `tsconfig.json` — path aliases (e.g., `@/` → `src/`), strict mode
3. `src/index.ts` or `src/app.ts` — root entry
4. Any file in `src/routes/`, `src/controllers/`, `src/api/`
5. `src/types/` or `src/models/` — shared type definitions

**Monorepo signals:**
- `pnpm-workspace.yaml`, `lerna.json`, `nx.json` → multi-package repo
- `packages/` directory → each subdirectory is a separate package with its own `package.json`

**Common framework signals:**
- `express` / `fastify` / `hono` — look for `app.get(`, `router.post(`
- `next` — `pages/` or `app/` directory, `getServerSideProps`, `async function Page(`
- `react` — `jsx`/`tsx` files, component function patterns
- `zod` — look for `z.object(`, `z.string()` for schema definitions

---

## Rust

**Entry points:**
- `src/main.rs` — binary crate entry, contains `fn main()`
- `src/lib.rs` — library crate entry, defines public API
- `Cargo.toml` → `[[bin]]` sections for multiple binaries
- Workspace: root `Cargo.toml` with `[workspace]` and `members = [...]`

**Module boundaries:**
- `pub mod <name>;` in `lib.rs` or `main.rs` declares submodules
- `pub use` re-exports bring items into scope
- `pub(crate)` = visible within crate only, effectively internal

**Finding public interfaces:**
```bash
# Public functions
grep -rn "^pub fn\|^    pub fn" <project-root>/src --include="*.rs" | head -40
# Public structs and enums
grep -rn "^pub struct\|^pub enum" <project-root>/src --include="*.rs" | head -30
# Trait definitions (interfaces)
grep -rn "^pub trait" <project-root>/src --include="*.rs"
# Trait implementations
grep -rn "^impl.*for" <project-root>/src --include="*.rs" | head -30
```

**Module dependency graph:**
```bash
# Find use statements (imports)
grep -rn "^use " <project-root>/src --include="*.rs" | head -50
```

**Key files to read first:**
1. `Cargo.toml` — package name, version, dependencies, features
2. `src/lib.rs` — crate root, module declarations, public re-exports
3. `src/main.rs` — binary entry if present
4. `src/error.rs` — error types reveal domain concepts
5. `src/types.rs` or `src/models.rs` — core data types

**Common patterns:**
- `tokio` → async runtime; look for `#[tokio::main]` and `async fn`
- `serde` → serialization; look for `#[derive(Serialize, Deserialize)]`
- `clap` → CLI; look for `#[derive(Parser)]`
- `axum` / `actix-web` → web; look for `.route(`, `Router::new()`

---

## Java

**Entry points:**
- Look for `public static void main(String[] args)` — grep for it
- Spring Boot: `@SpringBootApplication` annotation marks the main class
- Maven: `pom.xml` → `<mainClass>` in build plugin config
- Gradle: `application { mainClass = '...' }` in `build.gradle`

**Module boundaries:**
- Package = directory hierarchy (e.g., `com/example/service/`)
- `public` class/method = exported; package-private (no modifier) = internal to package
- Spring layer conventions: `@Controller`, `@Service`, `@Repository`, `@Component`

**Finding public interfaces:**
```bash
# Interface definitions
grep -rn "^public interface" <project-root>/src --include="*.java"
# Abstract classes
grep -rn "^public abstract class" <project-root>/src --include="*.java"
# Spring REST endpoints
grep -rn "@GetMapping\|@PostMapping\|@RequestMapping\|@RestController" <project-root>/src --include="*.java" | head -30
# JPA entities (database models)
grep -rn "@Entity\|@Table" <project-root>/src --include="*.java"
```

**Key files to read first:**
1. `pom.xml` or `build.gradle` — dependencies, Java version, project structure
2. Main class with `@SpringBootApplication` or `main()`
3. `*Controller.java` files — REST API surface
4. `*Service.java` files — business logic
5. `*Repository.java` files — data access layer
6. `*Entity.java` or `*Model.java` files — data definitions

**Common structure (Spring Boot):**
```
src/main/java/com/example/
├── Application.java          # Entry point
├── controller/               # REST endpoints
├── service/                  # Business logic
├── repository/               # Data access (JPA)
├── model/                    # JPA entities
└── config/                   # Spring configuration
```

---

## Ruby

**Entry points:**
- `bin/` directory — executable scripts
- `lib/<gem-name>.rb` — gem entry point
- Rails: `config/routes.rb` defines all HTTP routes; `config/application.rb` is app entry
- `Rakefile` — task definitions

**Module boundaries:**
- `module <Name>` creates a namespace
- `require` / `require_relative` for explicit loading
- `attr_reader`, `attr_writer`, `attr_accessor` define public interface of classes

**Finding public interfaces:**
```bash
# Class definitions
grep -rn "^class " <project-root>/lib --include="*.rb"
# Module definitions
grep -rn "^module " <project-root>/lib --include="*.rb"
# Public methods (methods before 'private' keyword are public by default)
grep -rn "  def [a-z]" <project-root>/lib --include="*.rb" | head -40
# Rails routes
cat <project-root>/config/routes.rb 2>/dev/null | head -60
```

**Key files to read first:**
1. `Gemfile` — dependencies and their versions
2. `lib/<name>.rb` — main entry, requires/autoloads other files
3. Rails: `app/models/`, `app/controllers/`, `app/services/`
4. `config/routes.rb` (Rails) — complete URL→controller mapping

---

## C#

**Entry points:**
- `Program.cs` — entry point (`Main` method or top-level statements in .NET 6+)
- `.csproj` files — project configuration; look for `<OutputType>Exe</OutputType>`
- Solution file (`.sln`) — lists all projects in a multi-project solution

**Module boundaries:**
- `namespace` groups types; mirrors directory structure conventionally
- `public` = exported; `internal` = assembly-private; `private` = class-private
- Interfaces by convention start with `I` (e.g., `IUserService`)

**Finding public interfaces:**
```bash
# Interface definitions
grep -rn "^public interface" <project-root> --include="*.cs"
# Public classes
grep -rn "^public class\|^public abstract class" <project-root> --include="*.cs" | head -30
# ASP.NET Core controllers
grep -rn "\[ApiController\]\|\[Route\]" <project-root> --include="*.cs" | head -20
# Entity Framework models
grep -rn "DbSet<\|: DbContext" <project-root> --include="*.cs"
```

**Key files to read first:**
1. `.csproj` — `<PackageReference>` entries for dependencies
2. `Program.cs` — startup, DI registration, middleware pipeline
3. `appsettings.json` — configuration schema
4. `Controllers/` — API surface
5. `Services/` or `Domain/` — business logic
6. `Data/` or `Repositories/` — data access, EF Core `DbContext`
