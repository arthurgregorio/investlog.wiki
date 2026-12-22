# Server stack

The API in `server/`. This page is an overview; `server/CLAUDE.md` is the authoritative reference for conventions and the design reasoning behind each feature package.

## Technologies

| Area | Choice |
|---|---|
| Language and runtime | Kotlin 2.4 on a Java 25 toolchain |
| Framework | Spring Boot 4.1, servlet Spring MVC (not WebFlux) |
| Persistence | PostgreSQL 18 through **jOOQ** (typed SQL, no ORM) |
| Schema migrations | **Liquibase**, applied automatically on startup |
| Security | Spring Security sessions, OAuth2 client (Google), TOTP via `dev.samstevens.totp` |
| JSON | Jackson 3 with the Kotlin module |
| Caching | Spring Cache on Caffeine |
| E-mail | Spring Boot mail starter, Thymeleaf templates |
| PDF | Thymeleaf template printed by openhtmltopdf (PDFBox), with the Inter font embedded |
| HTTP clients | Spring `@HttpExchange` interfaces for brapi.dev, CoinGecko and AwesomeAPI |
| Logging | `kotlin-logging` over SLF4J |
| Monitoring | Spring Boot Actuator |
| Build | Gradle (Kotlin DSL) wrapper; image via Cloud Native Buildpacks on BellSoft's Alpaquita (musl) builder |
| Tests | JUnit 5, Testcontainers PostgreSQL, WireMock for external APIs, Kover for coverage |

## Design

**Feature packages, flat layout.** The root package is `br.com.investlog.server`. Each feature is one package — `<feature>/<Controller>.kt` plus `services/`, `repositories/` and `rest/payloads/` — with no separate domain layer. A controller calls a repository directly when there is nothing to do in between; a `@Service` exists only when there is real logic. Main packages:

| Package | Owns |
|---|---|
| `auth`, `profile`, `usersadmin`, `shared/security` | Login, registration, password recovery, TOTP, trusted devices, Google OAuth, the current user, admin user management |
| `wallets`, `walletdetail`, `walletledger`, `walletmoves` | Wallet CRUD, the wallet dashboard payload, the ledger, moving holdings between wallets |
| `stockholdings`, `cryptoholdings`, `fundholdings`, `holdingsoverview`, `holdingledger` | The three holding kinds, the cross-kind holdings view and each holding's history |
| `stockincome` | Dividends, JCP and distributions on stock holdings |
| `results`, `reinvestments`, `cash` | Withdrawals and average-cost exit math, reinvestments, wallet cash and transfers |
| `strategies` | Strategies, classes, targets, allocation and the contribution planner |
| `overview`, `walletsnapshots` | Portfolio summary and series, nightly snapshots |
| `investmentreport` | The PDF investment report |
| `mail`, `notifications` | SMTP settings, account e-mails, reports and alerts |
| `stockpricesync`, `cryptopricesync`, `usdpricesync` | Scheduled price refresh |
| `typelists`, `currencyrates`, `configurations` | Types and segments, currency rates, runtime toggles |
| `config`, `shared/*` | Web, security, scheduling, caching, exception mapping, pagination helpers |

**The database does the arithmetic.** Net positions, gains, wallet totals, the capital timeline and the wallet cash replay are SQL views and a `plpgsql` function, so every endpoint that shows a number reads the same definition. The cash balance, for example, is replayed from events rather than stored, so backdated entries stay correct.

**jOOQ code generation from the real schema.** `./gradlew jooqCodegen` (run automatically before `compileKotlin`) starts a throwaway `postgres:18-alpine` Testcontainer, applies the Liquibase changelog to it and generates the Kotlin table classes into `build/generated-sources/jooq/main`. That is why building or testing the server needs Docker running.

**Migrations are append-only.** Every schema change is a new changelog file under `src/main/resources/db/changelog/changes/<year>/<month>/` included from `db.changelog-master.xml`; an applied changeset is never edited.

**Errors are `ProblemDetail`.** Domain exceptions are mapped once in `GlobalExceptionHandler` to RFC 7807 responses (400 validation, 404 not found, 409 conflicts, 429 lockouts).

## Tests and coverage

Integration tests boot the application against a Testcontainers PostgreSQL, one fresh container per test class, and external APIs are stubbed with WireMock. Kover enforces coverage floors (line 98%, instruction 97%, branch 80%) in CI, and the floors only ever go up. See [Local development](Local-development) for the commands and [CI pipeline](CI-pipeline) for how they run on PRs.

## Packaging

`bootJar` produces a layered `server.jar`; `bootBuildImage` builds the OCI image on a JVM 25 musl base. See [Build from source](Build-from-source) and [Releases & deployment](Releases-and-deployment).
