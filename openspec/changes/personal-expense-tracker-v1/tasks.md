# Tasks

## 1. Phase 1 – Project Setup

- [ ] 1.1 Initialize Git repository with root `.gitignore`, `.env.example`, and monorepo directories (`/backend`, `/web`, `/mobile`, `/postman`) and verify `git status` is clean of build artifacts.
- [ ] 1.2 Add `docker-compose.yml` for local PostgreSQL (`16+`) with persistent volume and healthcheck, and verify database connectivity via `psql` or `docker compose ps`.
- [ ] 1.3 Scaffold the ASP.NET Core Web API solution in `/backend` (`Domain`, `Application`, `Infrastructure`, `Api`, and `Tests` projects) with EF Core + Npgsql dependencies and verify `dotnet build` succeeds.
- [ ] 1.4 Define core domain entities, PostgreSQL `NUMERIC(18,2)` precision mappings, sync metadata columns (`ServerSeq`, `Version`, `IsDeleted`), and initial EF Core migration covering `Users`, `RefreshTokens`, `Accounts`, `Categories`, `Transactions`, `Transfers`, `Budgets`, `SyncMutationLogs`, `SavingsGoals`, and `GoalContributions`, and verify `dotnet ef database update` succeeds.
- [ ] 1.5 Scaffold the React + Vite + TypeScript app in `/web` with routing, IndexedDB wrapper, decimal-safe formatting for `INR`, and responsive layout shell, and verify `npm run build` succeeds.
- [ ] 1.6 Scaffold the Flutter Android app in `/mobile` with Drift (SQLite), secure storage, state management, and Material 3 theme shell, and verify `flutter analyze` and `flutter test` succeed.

## 2. Phase 2 – Authentication & User Isolation

- [ ] 2.1 Configure ASP.NET Core Identity, JWT bearer authentication, and `RefreshTokens` rotation/revocation in `/backend`, verifying token issuance and password hashing with unit/integration tests.
- [ ] 2.2 Implement registration, email/password login, refresh, logout, forgot-password, reset-password, change-password, profile update, and delete-account endpoints in `/backend`, verifying authorization and cross-user isolation tests pass via `dotnet test`.
- [ ] 2.3 Implement Google OAuth ID token verification (`POST /api/auth/google`) and automatic workspace/default-category seeding in `/backend`, verifying valid/invalid token scenarios in backend integration tests.
- [ ] 2.4 Build authentication, Google sign-in, password reset, profile, and account-deletion screens and protected route guards in `/web` and `/mobile`, verifying login/logout/session persistence via component/widget tests.

## 3. Phase 3 – Financial Account Management

- [ ] 3.1 Implement `/api/accounts` CRUD, archive/restore, combined active balance, and paginated account history endpoints in `/backend` with strict `UserId` isolation and safe-delete constraints, verifying via `dotnet test`.
- [ ] 3.2 Build account management UI (add Cash/Bank/UPI/Wallet accounts, edit, archive/delete, individual and combined balances, account history) in `/web` and verify with Vitest/React Testing Library tests.
- [ ] 3.3 Build account management screens and local Drift persistence in `/mobile` and verify with Flutter widget and repository tests.

## 4. Phase 4 – Categories, Expenses, Income & Transfers

- [ ] 4.1 Implement default category seeding (10 expense, 7 income) and `/api/categories` CRUD with icon/color metadata, income/expense type separation, and safe-deletion checks in `/backend`, verified via `dotnet test`.
- [ ] 4.2 Implement `/api/transactions` (expenses and income) with atomic balance updates, search, multi-criteria filtering (date, category, account, type), sorting, and pagination in `/backend`, verified via `dotnet test`.
- [ ] 4.3 Implement `/api/transfers` for same-user account-to-account transfers with atomic source/destination balance updates and exclusion from income/expense aggregates in `/backend`, verified via `dotnet test`.
- [ ] 4.4 Build Category, Expense, Income, and Transfer flows with search/filter/sort UI in `/web` and verify client balance updates and form validations via frontend tests.
- [ ] 4.5 Build Category, Expense, Income, and Transfer screens with search/filter/sort in `/mobile` and verify via Flutter widget and Drift database tests.

## 5. Phase 5 – Dashboard & Reports

- [ ] 5.1 Implement `/api/dashboard` (month-selectable totals, savings, account-wise balances, recent transactions, category breakdown, income-vs-expense series) and `/api/reports` (daily, weekly, monthly, yearly, account-wise, category-wise, income-vs-expense, savings) in `/backend`, verifying transfer exclusion and decimal totals via `dotnet test`.
- [ ] 5.2 Build the month-selectable Dashboard and Reports views (pie, bar, and line charts) in `/web` and verify chart data rendering and month switching via frontend tests.
- [ ] 5.3 Build the month-selectable Dashboard and Reports screens (pie, bar, and line charts) in `/mobile` and verify via Flutter widget tests.

## 6. Phase 6 – Budget Management & Settings

- [ ] 6.1 Implement `/api/budgets` (overall monthly and per-category expense limits, spent/remaining/percentage calculations, 80% and 100% alert state) and `/api/settings` (theme, INR currency, notification preferences, JSON backup/restore) in `/backend`, verified via `dotnet test`.
- [ ] 6.2 Build Budget management UI (progress bars, 80%/100% alerts) and Settings UI (light/dark theme, notification toggles, backup export/restore) in `/web` and verify via frontend tests.
- [ ] 6.3 Build Budget management and Settings screens (light/dark theme, notification alerts, backup export/restore) in `/mobile` and verify via Flutter tests.

## 7. Phase 7 – Offline & Online Synchronization

- [ ] 7.1 Implement `/api/sync/push` (idempotent `SyncMutationLogs`, version-checked conflict resolution, balance recomputation) and `/api/sync/pull` (cursor-based incremental changes including tombstones) in `/backend`, verifying duplicate suppression and concurrent Android/Web conflict resolution via `dotnet test`.
- [ ] 7.2 Implement Web `IndexedDB` local store, pending mutation outbox, online-event auto-sync, retry backoff, and sync status indicator in `/web`, verifying offline CRUD and reconnect sync via frontend integration tests.
- [ ] 7.3 Implement Android `Drift` local outbox, `connectivity_plus` auto-sync, retry backoff, and sync status indicator in `/mobile`, verifying offline CRUD and cross-device sync convergence via Dart unit/integration tests.

## 8. Phase 8 – End-to-End Integration, Testing & Deployment Readiness

- [ ] 8.1 Create and run a comprehensive Postman collection in `/postman` covering auth, accounts, categories, transactions, transfers, budgets, dashboard/reports, settings/backup, sync, and cross-user isolation checks (`newman` or Postman runner passes all assertions).
- [ ] 8.2 Execute full cross-platform verification (`dotnet test`, Web unit/build checks, `flutter test` & Android debug APK build, and offline-to-online Android ↔ Web sync smoke test) and confirm all SRS acceptance criteria pass.
- [ ] 8.3 Document environment setup, HTTPS/OAuth configuration, database migration steps, and deployment checklist in `README.md`, verifying fresh-start instructions against local Docker Compose.
