# Proposal

## Why

Individuals who manage money across multiple bank accounts, cash, UPI, and digital wallets need a unified, private financial workspace accessible on both Android and Web, even when offline. Establishing the Personal Expense Tracker v1.0 specification and architecture now gives us a single contract across the ASP.NET Core backend, PostgreSQL database, Flutter Android app, and React + Vite web app before writing application code.

## What Changes

- Introduce a greenfield multi-user Personal Expense Tracker platform (`v1.0`) defaulting to Indian Rupee (INR) with strict per-user data isolation.
- Build an ASP.NET Core Web API (C#) backed by PostgreSQL and Entity Framework Core, using ASP.NET Core Identity + Google OAuth and refresh token session management.
- Build cross-platform offline-first clients: Flutter (Dart) with Drift/SQLite for Android, and React + Vite with IndexedDB for Web.
- Implement core financial capabilities: multi-account management (Cash, Bank, UPI, Wallet), expense and income tracking, account-to-account transfers (excluded from income/expense reports), custom categories, monthly/category budgets with 80%/100% alerts, monthly dashboard and analytics charts/reports, settings with backup/restore, and bidirectional offline/online synchronization.
- Explicitly exclude from v1.0: automatic bank/statement sync, SMS parsing, AI predictions, receipt OCR, investment portfolios, loans, subscriptions, and multi-currency conversion.

## Capabilities

### New Capabilities
- `user-auth`: Multi-user registration, email/password & Google OAuth login, JWT/refresh-token sessions, password reset/change, profile management, account deletion, and per-user data isolation.
- `financial-accounts`: Manual management of Cash, Bank, UPI, and Wallet accounts, opening/current balances, edit/archive/delete flows, combined active balance, and per-account history.
- `categories`: Default and custom income/expense categories with icon and color metadata, strict type separation, and safe deletion constraints.
- `transactions`: Expense and income CRUD with decimal precision, account balance updates, search, multi-criteria filtering, sorting, and pagination.
- `account-transfers`: Transfers between two active accounts owned by the same user, atomic balance updates, transfer history, and exclusion from income/expense report totals.
- `budgets`: Overall monthly and category-wise spending limits, spent/remaining/percentage calculations, and 80% warning and 100% exceeded notifications.
- `dashboard-reports`: Month-selectable dashboard summaries and daily, weekly, monthly, yearly, account-wise, category-wise, income-vs-expense, and savings reports with chart datasets.
- `offline-sync`: Client local storage (SQLite/Drift on Android, IndexedDB on Web), offline mutations with pending sync metadata, incremental sync endpoints, deduplication, retry handling, and conflict resolution.
- `user-settings`: Theme selection (light/dark), default currency (INR), notification preferences, and user data backup/restore.

### Modified Capabilities
<!-- None — greenfield project with no existing specs -->

## Impact

- **Repository structure (planned)**: New backend (`ASP.NET Core Web API`, EF Core migrations, PostgreSQL), web frontend (`React + Vite`, IndexedDB), Android client (`Flutter`, Drift/SQLite), and API test collection (`Postman`).
- **Database schema**: Initial tables `Users`, `Accounts`, `Categories`, `Transactions`, `Transfers`, `Budgets`, `RefreshTokens`, plus schema placeholders or deferred migrations for `SavingsGoals` and `GoalContributions` (later phase).
- **External dependencies**: Google OAuth 2.0 client credentials, PostgreSQL server, email delivery provider (for password reset), and Postman/CI tooling.
