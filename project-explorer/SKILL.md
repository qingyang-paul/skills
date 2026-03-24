---
name: project-explorer
description: This skill should be used when the user asks to "analyze this project", "help me understand this codebase", "create a project overview", "explain the architecture", "map out this repo", "give me a project architecture book", "trace the data flow", "what does each module do", "explain the dependencies", "梳理这个项目", "帮我了解这个项目", "分析项目架构", or wants a comprehensive understanding report of any software project. Apply this skill whenever the user wants to deeply understand an unfamiliar codebase — not just quick grep answers, but a full layered analysis covering structure, modules, algorithms, data flow, and dependencies.
version: 1.0.0
tools: [Read, Glob, Grep, Bash, WebSearch, WebFetch, Write, Agent]
argument-hint: [project-path]
---

# Project Explorer

Produce a complete "Architecture Book" for any software project — a layered report covering document structure, module decomposition, public interface catalog, data flow traces, data definitions, dependency analysis, core algorithms, and reproduction guidance.

**Primary deliverable:** `PROJECT_OVERVIEW.md` written to the project root.

Accept an optional `[project-path]` argument. Default to the current working directory if omitted.

**Write incrementally:** After each phase completes, append that section to `PROJECT_OVERVIEW.md` and notify the user with one line of progress (e.g., "Module decomposition complete — 6 modules identified. Moving to data flow...").

---

## Phase 1 — Orient

Run these in parallel to form a project profile:

```bash
ls -la <project-root>
head -80 <project-root>/README.md 2>/dev/null
# read whichever manifest exists:
cat <project-root>/package.json <project-root>/pyproject.toml <project-root>/go.mod \
    <project-root>/Cargo.toml <project-root>/pom.xml <project-root>/requirements.txt 2>/dev/null | head -100
find <project-root> -maxdepth 4 -type f | wc -l
find <project-root> -maxdepth 4 -type f | head -200
```

From this pass, determine:
- **Primary language(s)** — drives which exploration patterns to apply (see `references/language-patterns.md`)
- **Project category** — web service, CLI tool, library, data pipeline, mobile app, etc.
- **Size** — small (<50 files), medium (50–500), large (>500)

**Large project mode (>500 files):** activate progressive exploration — read only entry points, index/barrel files, and the 20 most-imported files. Mark sections `[PARTIAL]` and offer deeper dives on request. Spawn parallel Agent subagents for independent module groups.

Write the file header and Quick Reference block immediately after this phase.

---

## Phase 2 — Document Structure

Map the repository at the file-system level before touching source code:

- Root files: README, LICENSE, CHANGELOG, CONTRIBUTING, Makefile, Dockerfile, CI configs (`.github/`, `.gitlab-ci.yml`)
- Configuration: linters, formatters, build tools, environment templates (`.env.example`)
- Documentation: `docs/`, `wiki/`, `api-docs/`
- Test layout: `tests/`, `spec/`, `__tests__/`, `test/`
- Deployment artifacts: `docker-compose.yml`, `k8s/`, `terraform/`, Helm charts

Summarize each non-trivial root file/directory in one sentence. Note missing documentation that would normally be expected for this project type.

---

## Phase 3 — Module Decomposition

Identify the logical modules or packages that compose the system:

1. List every top-level source package/directory (`src/`, `lib/`, `pkg/`, `app/`, etc.)
2. For each module, read its entry point file (`index.ts`, `__init__.py`, `mod.rs`, `main.go`, etc.) — first 80 lines is usually sufficient
3. State: what is this module's single responsibility? What does it own? What does it NOT own?
4. Draw the dependency graph between modules (which modules import which) — ASCII format
5. Identify tightly coupled pairs and the most central module (highest fan-in)
6. Look for abstraction seams: interfaces, traits, protocols, dependency injection patterns

See `references/language-patterns.md` for language-specific conventions on finding module boundaries.

---

## Phase 4 — Public Interface Catalog

Catalog the ~20 most important function and type signatures at module boundaries. Focus on:

- Exported/public functions with parameter types and return types
- Public classes and their primary methods
- REST/GraphQL/RPC endpoints and their shapes
- CLI entry points and flags
- Event handlers or message consumers

To find the most-called functions:
```bash
# Find a function and count its callers
grep -rn "functionName" <project-root>/src --include="*.ts" | wc -l
```

Present signatures in a language-appropriate format (TypeScript interface, Python type stub, Go func declaration, Rust fn signature). Group by module.

---

## Phase 5 — Data Flow Analysis

Trace how data moves through the system from an external trigger to a result.

1. Identify the primary user-facing entry point (HTTP handler, CLI `main`, event consumer)
2. Follow one representative request/command end-to-end, naming **actual functions** at each step:
   - Input parsing and validation
   - Business logic transformation steps
   - Storage reads/writes
   - Output serialization
3. Render as a numbered step chain (e.g., `1. main() → 2. parseArgs() → 3. run() → ...`)
4. Note where data is mutated vs. passed through, caching layers, async boundaries, queues

For web services: trace one GET and one POST/mutation.
For CLIs: trace the primary command execution path.
For libraries: trace the primary public API call.

---

## Phase 6 — Data Definitions

Catalog the core data structures the system operates on:

- Database schemas or ORM models (look for `models/`, `schema.*`, `migrations/`)
- Core domain types: structs, dataclasses, interfaces, type aliases
- API request/response shapes
- Configuration schemas
- Event/message payload types

For each definition: what real-world entity does it represent? Which module owns it? Which modules consume it?

If a database is present, identify the engine (PostgreSQL, MySQL, SQLite, MongoDB, Redis, etc.) and extract table/collection names with their primary relationships and key fields.

See `references/database-patterns.md` for extraction patterns by ORM and database type.

---

## Phase 7 — Dependency Analysis

Analyze all external dependencies declared in the manifest file(s):

1. List all direct dependencies with version constraints
2. Group by role: runtime core / HTTP+networking / database+storage / auth+security / testing / dev tooling / CLI+config / serialization / observability
3. For the top ~15 runtime dependencies, explain in one sentence: what problem does it solve and why does this project use it?
4. Flag unusual, outdated, or potentially problematic dependencies
5. Note the absence of a standard tool where one would be expected

For packages with unclear purpose, search:
```
<package-name> <ecosystem> purpose use case
```

See `references/dependency-glossaries.md` for pre-explained common packages per ecosystem — most packages won't require a web search.

---

## Phase 8 — Core Algorithm Identification

Identify the 1–5 algorithms or non-trivial logic patterns that are the "heart" of the system:

- Targets: recursive functions, graph/tree traversal, custom scoring/ranking, rate limiting, retry logic, pagination cursors, concurrency primitives, caching strategies, cryptographic operations, custom parsers
- For each algorithm:
  1. Name it and locate it (file + approximate line range)
  2. Explain what problem it solves in plain language
  3. Describe the approach (not pseudocode unless illuminating)
  4. Trace the full call chain from the user-facing entry point to this function, naming each step

Grep for complexity signals:
```bash
grep -rn "recursion\|while True\|async\|await\|lock\|mutex\|cache\|retry\|queue\|heap\|sort\|binary" \
  <project-root>/src --include="*.py" | head -40
```

---

## Phase 9 — Reproduction Guidance

Provide concrete guidance for someone wanting to re-implement the core of this system:

1. **Minimal file set:** the 3–5 files that contain the essential logic — someone could understand 80% of the system from just these
2. **Design decisions:** what choices were made and why (infer from structure, comments, naming; check git log if available)
3. **Non-obvious gotchas:** what would a re-implementer stumble on that isn't obvious from a quick read?
4. **Skeleton:** a 15–40 line pseudocode or structural skeleton showing the core pattern

```bash
git -C <project-root> log --oneline -20 2>/dev/null
git -C <project-root> log --oneline --no-walk --tags 2>/dev/null | head -5
```

---

## Output Format

Write `PROJECT_OVERVIEW.md` to the project root using this structure:

```markdown
# Project Overview: [Project Name]

> Generated by project-explorer · [date] · [N] source files analyzed

## Quick Reference
| Key | Value |
|-----|-------|
| Type | [web service / CLI / library / data pipeline / etc.] |
| Language(s) | [primary languages] |
| Size | [~N files, ~N LOC] |
| Entry point | [path/to/main] |
| Run locally | `[one-line command from README]` |

---

## 1. Document Structure
## 2. Module Decomposition
### Dependency Graph
### Coupling Analysis
## 3. Public Interface Catalog
## 4. Data Flow
## 5. Data Definitions
### Database (if applicable)
## 6. Dependency Analysis
## 7. Core Algorithms
## 8. Reproduction Guidance

---
*Sections marked [PARTIAL] indicate areas where deeper analysis is available on request.*
```

**Length targets:** ~2,000 words (small project), ~3,500 (medium), ~5,000 (large).

Use tables for function catalogs and dependency lists. Use plain ASCII for module graphs (no Mermaid — portability matters).

---

## Console Summary (after writing the file)

Print to the user:
1. A 3–5 sentence plain-English description of what the project does
2. The single most interesting architectural finding ("the aha insight")
3. Which sections are `[PARTIAL]` and exactly what to say to go deeper
4. The path where `PROJECT_OVERVIEW.md` was written

Example format:
```
Analysis complete. PROJECT_OVERVIEW.md written to /path/to/project/PROJECT_OVERVIEW.md

[Name] is a [type] that [does X]. Built in [language] using [key framework].
[N] modules organized around [pattern/principle].

Most interesting: [one-sentence architectural insight]

Sections marked [PARTIAL]: [list]. To go deeper, ask: "[example follow-up]"
```

---

## Reference Files

Load these when their domain is relevant — do not load all of them up front:

- **`references/language-patterns.md`** — entry point and public symbol discovery for Go, Python, TypeScript/JavaScript, Rust, Java, Ruby, C#. Load during Phase 1 once the language is known.
- **`references/database-patterns.md`** — schema extraction from major ORMs and raw SQL/NoSQL. Load during Phase 6 when a database is detected.
- **`references/dependency-glossaries.md`** — 50+ common packages per ecosystem with role labels. Load during Phase 7 to avoid web searches for well-known packages.
- **`references/output-template.md`** — complete filled-in example `PROJECT_OVERVIEW.md`. Load if unsure about target depth or formatting for a given section.
