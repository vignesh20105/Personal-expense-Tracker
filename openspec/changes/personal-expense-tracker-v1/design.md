# Design

## Context

This is a greenfield multi-platform Personal Expense Tracker (`v1.0`). The workspace currently contains only the OpenSpec scaffolding (`openspec/`) with no application source code or Git history yet.

Key constraints from the SRS and architecture requirements (see [proposal.md](file:///home/vignesh/Desktop/Project/expense%20tracker/openspec/changes/personal-expense-tracker-v1/proposal.md) and the capability specs under `specs/`):
- **Clients**: Android via Flutter (Dart) + SQLite (`Drift`); Web via React + Vite + `IndexedDB`.
- **Backend & Persistence**: ASP.NET Core Web API (C# / .NET 10), Entity Framework Core, PostgreSQL.
- **Auth**: ASP.NET Core Identity + Google OAuth + `RefreshTokens` session management.
- **Default Currency**: `INR` with strict decimal precision across financial calculations.
- **Offline-First Sync**: Both Android and Web must support offline CRUD and converge cleanly without duplicates or lost edits when connectivity returns.

## Goals / Non-Goals

**Goals:**
- Provide a unified, versioned REST API contract consumed identically by Android, Web, and Postman tests.
- Enforce strict per-user tenant isolation at the API authorization and EF Core query layers.
- Guarantee exact financial balances (`NUMERIC(18,2)`) across concurrent edits, transfers, and offline-to-online sync.
- Support deterministic, idempotent, incremental bidirectional synchronization across Android and Web.
- Keep `v1.0` schema compatible with planned later-phase tables (`SavingsGoals`, `GoalContributions`).

**Non-Goals:**
- Automatic bank/statement API integrations, SMS parsing, receipt OCR, AI predictions, investments, loans, subscriptions, or multi-currency FX conversion.
- Real-time WebSocket push sync (HTTP incremental pull/push triggered on connectivity restore, app foreground, and user actions is sufficient for v1.0).

## Decisions

### 1. Repository & Solution Structure
Organize the project as a single monorepo so API contracts, migrations, and cross-platform sync semantics stay version-aligned:
- `/backend/` — ASP.NET Core solution (`Api`, `Application`, `Domain`, `Infrastructure`, and xUnit integration/unit test projects).
- `/web/` — React + Vite + TypeScript SPA with `IndexedDB` local store and responsive UI.
- `/mobile/` — Flutter Android app with `Drift` (SQLite) local database and Material 3 UI.
- `/postman/` — Postman collection & environment files covering all endpoints.
- `/docker-compose.yml` — Local PostgreSQL (and optional Adminer/pgAdmin) for reproducible development.

*Alternative considered*: Separate repositories per platform. Rejected because the offline sync protocol and DTO schemas evolve tightly across backend, Android, and Web during v1.0.

### 2. Data Model, Soft Deletes, and Decimal Precision
All user-owned financial entities (`Accounts`, `Categories`, `Transactions`, `Transfers`, `Budgets`) use:
- **Client-generated UUID (`Guid`) primary keys** so records created offline on Android or Web never collide with server IDs.
- **Sync metadata columns**: `CreatedAtUtc`, `UpdatedAtUtc`, `IsDeleted` (tombstone flag for sync propagation), `DeletedAtUtc`, `ServerSeq` (PostgreSQL `BIGINT` generated from a monotonic sequence on every write), and `Version` (`int` optimistic concurrency / conflict counter).
- **Decimal precision**: PostgreSQL `NUMERIC(18,2)` mapped to C# `decimal`. On Web (`IndexedDB`/JSON), monetary amounts are serialized either as exact decimal strings or integer paise (`bigint`/safe integer) at the UI/storage boundary and formatted cleanly for `INR` (`₹`), avoiding IEEE-754 floating-point rounding drift. On Flutter/Drift, store amounts in integer paise (`INT64`) or fixed-scale decimal helper mapped to `NUMERIC(18,2)` strings in JSON.
- **Database tables**:
  - `Users` (ASP.NET Core Identity `AspNetUsers` extended with `DisplayName`, `DefaultCurrency = "INR"`, `ThemePreference`, `BudgetAlertsEnabled`, `GoogleSubjectId`, `CreatedAtUtc`)
  - `RefreshTokens` (`Id`, `UserId`, `TokenHash`, `ExpiresAtUtc`, `CreatedAtUtc`, `RevokedAtUtc`, `ReplacedByTokenHash`)
  - `Accounts` (`Id`, `UserId`, `Name`, `BankName`, `Nickname`, `AccountType`, `OpeningBalance`, `CurrentBalance`, `Currency`, `IsArchived`, + sync fields)
  - `Categories` (`Id`, `UserId`, `Name`, `Type` [`Expense`|`Income`], `Icon`, `Color`, `IsDefault`, + sync fields)
  - `Transactions` (`Id`, `UserId`, `AccountId`, `CategoryId`, `Type` [`Expense`|`Income`], `Amount`, `TransactionDate`, `PaymentMethod`, `Description`, `Notes`, + sync fields)
  - `Transfers` (`Id`, `UserId`, `FromAccountId`, `ToAccountId`, `Amount`, `TransferDate`, `Description`, + sync fields)
  - `Budgets` (`Id`, `UserId`, `Year`, `Month`, `CategoryId` nullable for overall monthly budget, `LimitAmount`, `Alert80SentAtUtc`, `Alert100SentAtUtc`, + sync fields)
  - `SyncMutationLogs` (`UserId`, `ClientMutationId`, `EntityType`, `EntityId`, `AppliedAtUtc`) for strict idempotency on retried sync pushes.
  - `SavingsGoals` and `GoalContributions` created in schema as later-phase entities (with migrations ready, endpoints deferred beyond v1.0 per SRS Section 4 & 6).

*Alternative considered*: Auto-increment integer primary keys with temporary client IDs remapped on sync. Rejected because remapping foreign keys (`AccountId`, `CategoryId`) across queued offline transactions and transfers is brittle and error-prone.

### 3. Authentication & Per-User Isolation
- **Identity + JWT + Refresh Token Rotation**:
  - ASP.NET Core Identity handles password hashing (PBKDF2) and password reset token generation.
  - Google OAuth uses Google Sign-In on Android/Web returning a Google ID token, verified server-side via `Google.Apis.Auth` (`GoogleJsonWebSignature.ValidateAsync`) to issue the same internal JWT + `RefreshToken` pair.
  - Access tokens are short-lived JWTs (e.g., 15 minutes); refresh tokens are cryptographically random strings stored hashed (`SHA-256`) in `RefreshTokens` and rotated on every `/auth/refresh` call (with reuse detection revoking the token family).
- **Per-User Data Isolation**:
  - Every private API controller requires `[Authorize]`.
  - Application services extract `UserId` solely from `ClaimsPrincipal` (`sub`), never from request bodies or query parameters.
  - EF Core configures global query filters on `UserId` (via an `ICurrentUserService`) plus explicit ownership assertions on foreign keys (`AccountId`, `CategoryId`, `FromAccountId`, `ToAccountId`) before writes.
- **Token storage on clients**:
  - Android: `flutter_secure_storage` (EncryptedSharedPreferences / Keystore).
  - Web: Access token in memory + refresh token in `HttpOnly; Secure; SameSite=Lax` cookie (or configurable fallback when cross-origin in local dev).

### 4. Account Balance Integrity & Transfer Separation
- `CurrentBalance` on `Accounts` is persisted for fast dashboard reads and recalculated authoritatively from:
  `OpeningBalance + SUM(Income Transactions) - SUM(Expense Transactions) + SUM(Incoming Transfers) - SUM(Outgoing Transfers)` (excluding `IsDeleted = true`).
- Whenever online CRUD or `/sync/push` mutates transactions, transfers, or account opening balances, the backend executes inside a PostgreSQL database transaction (`IsolationLevel.Serializable` or `ReadCommitted` with row-level `FOR UPDATE` / deterministic balance recomputation for touched accounts) so balances never drift under concurrent updates.
- `Transfers` live in their own table (`Transfers`) rather than as paired expense/income rows in `Transactions`, guaranteeing by schema design that reports, category breakdowns, and budgets never count transfers as income or expenses.

### 5. Offline-First Sync Protocol
- **Local Outbox Pattern (Android Drift & Web IndexedDB)**:
  - Clients maintain local tables mirroring the user's workspace plus a `PendingMutations` outbox table (`MutationId` UUID, `EntityType`, `EntityId`, `Operation` [`Upsert`|`Delete`], `PayloadJson`, `BaseVersion`, `CreatedAtUtc`, `RetryCount`, `LastError`).
  - Offline mutations immediately update local SQLite/IndexedDB state (including optimistic local account balance updates) and append/coalesce an outbox item.
- **Incremental Sync Endpoints**:
  - `POST /api/sync/push`: Accepts `{ deviceId, mutations: [...] }` ordered chronologically. Each mutation checks `SyncMutationLogs` by `(UserId, ClientMutationId)` — if already applied, return `AlreadyApplied` idempotently.
  - **Conflict Resolution**:
    - Each mutation includes `BaseVersion` (the record version the client last observed, `0` for new creates).
    - If server `Version == BaseVersion`: apply change, increment `Version`, assign next `ServerSeq`.
    - If server `Version > BaseVersion`: deterministic Last-Write-Wins based on `ClientUpdatedAtUtc` vs server `UpdatedAtUtc` (with server delete tombstone winning if deleted more recently, or server-authoritative resolution returned in the push response `conflicts` / `resolvedEntities` payload) plus recomputation of affected account balances. Clients apply the returned authoritative entity so all devices converge identically.
  - `GET /api/sync/pull?sinceSeq={cursor}&limit={n}`: Returns paginated changes (`Accounts`, `Categories`, `Transactions`, `Transfers`, `Budgets`, including `IsDeleted = true` tombstones) where `ServerSeq > sinceSeq` scoped to `UserId`, plus `nextSeq` and `hasMore`.
- **Triggers & Retries**:
  - Trigger sync automatically on app launch, connectivity restored events (`connectivity_plus` on Android; `window.addEventListener('online')` on Web), and after local writes when online.
  - Exponential backoff on transient network/5xx errors; permanent 4xx validation conflicts are surfaced in a sync status drawer so records are never silently dropped.

*Alternative considered*: Full-state snapshot sync on every reconnect. Rejected because it violates performance/incremental update requirements and causes overwrite data loss across Android and Web.

### 6. Dashboard, Reports, and Budget Thresholds
- Dashboard (`GET /api/dashboard?year=YYYY&month=MM`) aggregates balances, monthly totals, recent transactions, category breakdown, and income-vs-expense series in single-round-trip SQL queries (and equivalent local queries on Drift/IndexedDB when offline).
- Reports (`GET /api/reports/...`) support daily, weekly, monthly, yearly, account-wise, category-wise, income-vs-expense, and savings datasets using server-side `GROUP BY` over non-deleted `Transactions`.
- Budget evaluation runs on expense mutations and during sync push: when consumption reaches `>= 80%` (and `< 100%`), record `Alert80SentAtUtc` and emit an alert event/notification payload; when `> 100%`, record `Alert100SentAtUtc` and emit an exceeded alert.

### 7. Backup & Restore
- `GET /api/settings/backup` exports a versioned JSON archive (`schemaVersion: "1.0"`, exported timestamp, user settings, accounts, categories, transactions, transfers, budgets).
- `POST /api/settings/restore` validates schema version and referential integrity inside a DB transaction, upserts records scoped strictly to the authenticated `UserId` (ignoring any foreign user IDs in the file), bumps `ServerSeq` so connected devices pull restored state, and recomputes all account balances.

## Risks / Trade-offs

- **[Offline balance drift between optimistic client updates and server conflict resolution]** → Mitigation: Clients recompute local account balances from their local ledger whenever `/sync/pull` or `/sync/push` returns authoritative entities, keeping local and server balances convergent.
- **[Clock skew across Android/Web devices affecting timestamp tie-breakers]** → Mitigation: Primary concurrency check uses server-assigned `Version` integers; timestamps act only as a deterministic tie-breaker, and `ServerSeq` (server-side monotonic sequence) governs incremental pull cursors.
- **[Google OAuth configuration differences between Android SHA-1/Client ID and Web Client ID]** → Mitigation: Backend verifies Google ID tokens against an allowlist of configured `GoogleAuth:AllowedClientIds` (Web + Android client IDs).
- **[JavaScript floating-point inaccuracy on Web]** → Mitigation: Store and transmit monetary values as exact decimal strings or integer paise (`1 INR = 100 paise`) in IndexedDB/TypeScript calculations, formatting for display only at UI boundaries.

## Migration / Deployment Plan

1. Initialize Git repository and monorepo structure (`/backend`, `/web`, `/mobile`, `/postman`).
2. Provision PostgreSQL via `docker-compose.yml` for local development and apply EF Core initial migration creating all v1.0 tables plus `SavingsGoals` / `GoalContributions` phase-ready schema.
3. Configure environment secrets (`ConnectionStrings__DefaultConnection`, `Jwt__SigningKey`, `GoogleAuth__AllowedClientIds`, SMTP settings) via user-secrets / `.env` templates (never committed).
4. Deploy backend API behind HTTPS reverse proxy, build React SPA static bundle, and build signed Android APK/AAB for Flutter.
