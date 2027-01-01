# OSGi Utils - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/osgi-utils
**License:** Apache License 2.0
**Java Version:** 21 (compile) / 17 (runtime target)
**Build System:** Maven with Maven Wrapper (`./mvnw`), OSGi Bundle Plugin 5.1.8, Karaf Maven Plugin 4.4.7

1. Provides bundle lifecycle tracking via `BundleTrackerManager` — register callbacks for bundle start/stop events with optional predicate filtering
2. Provides configuration change tracking via `ConfigurationTrackerManager` — monitor OSGi Configuration Admin create/update/delete events
3. Implements ranked service caching (`ServiceCache`, `ServiceCacheByProperty`) using `ConcurrentSkipListMap` for thread-safe, ranking-aware service lookup
4. Offers bundle utilities (`BundleUtil`, `PropertiesUtil`, `BundleDelegatingClassLoader`, `StaticServiceReference`) for manifest parsing, resource extraction, class loading delegation, and property conversion
5. Provides `MockOsgi` testing utility that activates/deactivates OSGi DS components and binds/unbinds `@Reference` dependencies via reflection without requiring a running OSGi container

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
osgi-utils/
├── osgi-api/           # Public API — interfaces, utilities, service caching
│   └── src/main/java/hu/blackbelt/osgi/utils/osgi/api/
├── osgi-impl/          # OSGi DS component implementations
│   └── src/main/java/hu/blackbelt/osgi/utils/internal/impl/
├── osgi-test/          # Mock OSGi testing utilities
│   └── src/main/java/hu/blackbelt/osgi/utils/test/
├── features/           # Karaf feature XML descriptor
│   └── src/main/feature/feature.xml
├── kar/                # Karaf KAR archive assembly
├── reports/            # JaCoCo aggregate coverage reports
├── .github/workflows/  # GitHub Actions CI/CD
└── openspec/           # OpenSpec project specs
```

## Core Modules

### API Layer

| Module | Type | Purpose |
|--------|------|---------|
| `osgi-api/` | OSGi bundle | Public interfaces (`BundleTrackerManager`, `ConfigurationTrackerManager`, `BundleCallback`, `ConfigurationCallback`, `ServiceCallback`, `ServiceReady`, `ClassBasedCache`), utility classes (`BundleUtil`, `PropertiesUtil`, `BundleDelegatingClassLoader`, `StaticServiceReference`), service caches (`ServiceCache<O>`, `ServiceCacheByProperty<O,K>`), data types (`ConfigurationInfo`, `DefaultServiceReady`), abstract base (`AbstractOsgiClassBasedCache`) |

### Implementation Layer

| Module | Type | Purpose |
|--------|------|---------|
| `osgi-impl/` | OSGi bundle | `BundleTrackerManagerImpl` — DS component using `SynchronousBundleListener` with thread management for async callbacks. `ConfigurationTrackerManagerImpl` — DS component using `SynchronousConfigurationListener` and `ConfigurationAdmin` reference. `OsgiUtil` — static helper to retrieve services from outside the OSGi container |

### Testing Layer

| Module | Type | Purpose |
|--------|------|---------|
| `osgi-test/` | OSGi bundle | `MockOsgi` — reflection-based mock that handles both Felix SCR and standard OSGi DS annotations; supports field injection and setter injection, activate/deactivate lifecycle, and bind/unbind references. `BeanUtil` — functional reflection helpers (`callMethod`, `setField`) |

### Packaging Layer

| Module | Type | Purpose |
|--------|------|---------|
| `features/` | Karaf feature | Defines `osgi-utils` feature depending on `guava-33` and `scr` features, bundles `osgi-api` and `osgi-impl` |
| `kar/` | Karaf KAR | Packages feature into a deployable KAR archive |
| `reports/` | POM | Aggregates JaCoCo code coverage from all modules |

## Technology Stack

### Core Technologies
- **OSGi Core 6.0** / **OSGi Compendium 6.0** — framework APIs, Configuration Admin, Declarative Services
- **OSGi DS annotations 1.3** — `@Component`, `@Reference`, `@Activate`, `@Deactivate`
- **Google Guava 30.0-jre** — `ImmutableList`, `ImmutableMap`, `Preconditions`, functional utilities
- **Lombok 1.18.48** — `@Slf4j`, `@Getter`, `@Setter`, `@Synchronized`, `@SneakyThrows`
- **SLF4J 1.7.25** / **Logback 1.5.12** — logging
- **Apache Karaf 4.4.7** — runtime container, feature/KAR packaging

### Testing
- **JUnit 4.13** — test framework
- **Mockito 5.25.0** — mocking
- **Hamcrest 2.0.0.0** — test matchers
- **PAX Exam 4.13.3** — OSGi integration testing with Apache Felix 6.0.3
- **Javassist 3.19.0-GA** — bytecode manipulation for annotation scanning in `MockOsgi`
- **Reflections 0.9.10** — classpath scanning

### Build & Quality
- **Maven Bundle Plugin 5.1.8** — generates OSGi bundle manifests and JARs
- **Maven Surefire 3.5.1** — test execution with `--add-opens` JVM flags for Java module access
- **JaCoCo 0.8.16** — code coverage
- **SonarQube** — code quality analysis (hosted at sonar.judo.technology)
- **Flatten Maven Plugin 1.3.0** — resolves `${revision}` CI-friendly versioning
- **Lombok Maven Plugin** — delombok for JavaDoc generation

## Build Commands

```bash
# Full build with tests
./mvnw clean install

# Tests only
./mvnw clean test

# Single test class
./mvnw test -pl osgi-impl -Dtest=BundleTrackerManagerImplTest

# Skip tests
./mvnw clean install -DskipTests

# Build without submodules (parent POM only)
./mvnw clean install -DskipModules=true

# Code coverage (reports in reports/target/site/jacoco-aggregate/)
./mvnw clean verify
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Active by default — includes all submodules (disabled with `-DskipModules=true`) |
| `sign-artifacts` | GPG-sign artifacts via `sign-maven-plugin` |
| `release-dummy` | Deploy to local `/tmp/` filesystem for testing |
| `release-judong` | Deploy to JuDong Nexus (nexus.judo.technology) |
| `release-central` | Deploy to Maven Central via Sonatype OSSRH |
| `generate-github-asciidoc-diagrams` | Generate PNG diagrams from PlantUML in `.github/` |
| `update-source-code-license` | Update Apache 2.0 license headers in all source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Root POM — defines all dependency versions, plugin configurations, and profiles |
| `osgi-api/pom.xml` | API module POM — `bundle` packaging, Export-Package for `hu.blackbelt.osgi.utils.osgi.api` |
| `osgi-impl/pom.xml` | Impl module POM — `bundle` packaging, Export-Package for `hu.blackbelt.osgi.utils.internal.impl` |
| `osgi-test/pom.xml` | Test module POM — `bundle` packaging with compile-scoped Mockito and Reflections |
| `features/src/main/feature/feature.xml` | Karaf feature descriptor — bundles and feature dependencies |
| `logback-test.xml` | Logback configuration for test execution (console appender, INFO level) |
| `.github/workflows/build.yml` | GitHub Actions CI/CD — build, deploy, tag, release |
| `.mvn/extensions.xml` | Maven extensions — wagon-file and wagon-webdav-jackrabbit for deployment |

## Development Environment

**Required:**
- Java 21 JDK (Zulu distribution recommended)
- Maven 3.8+ (or use included `./mvnw` wrapper)

**JVM test flags:** Surefire is configured with `--add-opens` flags for `java.base/java.lang`, `java.base/java.util`, `java.base/java.time`, `java.base/java.net` (required for reflection-based testing with Mockito and MockOsgi).

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** `${revision}` property, currently `1.1.1-SNAPSHOT`; CI generates dynamic versions with timestamp and commit hash
- **Branch naming:** `feature/JNG-xxx_summary`, `bugfix/JNG-xxx_summary`, `release/X.Y-betaN`
- **Commit rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **CI:** GitHub Actions on `judong` runner, deploys to Nexus, creates GitHub releases on `develop`

## Important Notes

1. All implementations use **synchronous listeners** (`SynchronousBundleListener`, `SynchronousConfigurationListener`) — callbacks execute in the OSGi event thread, not asynchronously
2. `ServiceCache` uses `ConcurrentSkipListMap` with OSGi `SERVICE_RANKING` — higher-ranked services are preferred when multiple implementations exist for the same class
3. `MockOsgi` supports both **Felix SCR annotations** (`org.apache.felix.scr.annotations`) and **standard OSGi DS annotations** (`org.osgi.service.component.annotations`) — it uses Javassist to read class-level annotations at runtime
4. `BundleCallback.process()` returns an optional `Thread` for async processing — `BundleTrackerManagerImpl` manages these threads and interrupts them on unregistration
5. The project uses `flatten-maven-plugin` to resolve `${revision}` at build time — never edit `.flattened-pom.xml` files directly
6. `osgi-test` module has **compile-scoped** dependencies on Mockito and Reflections (not test-scoped) because it's a library consumed by other projects' tests

## Related Documentation

- [README.md](README.md) — project overview with architecture diagrams
- [CONTRIBUTING.md](CONTRIBUTING.md) — contribution guidelines and build commands
- [.github/CIFLOW.md](.github/CIFLOW.md) — CI/CD workflow documentation with branch strategy

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
