# Spec Delta

## Purpose

Manages user-level application preferences including light/dark theme selection, default currency (INR), notification toggles, and user workspace backup and restore.

## ADDED Requirements

### Requirement: Theme, currency, and notification preferences
The system SHALL allow users to switch between light and dark themes, view/confirm default currency `INR`, and toggle notification preferences (including budget threshold alerts).

#### Scenario: Toggle dark theme and budget alert preference
- **WHEN** a user changes their theme to dark mode and disables or enables budget notifications
- **THEN** the system persists the settings and applies the selected theme immediately across sessions

### Requirement: Workspace backup and restore
The system SHALL allow authenticated users to export a portable backup of their own financial workspace and restore from a valid backup without affecting other users or creating duplicate records.

#### Scenario: Export and restore user backup
- **WHEN** an authenticated user exports their backup file and later restores it to their workspace
- **THEN** the system validates schema ownership and integrity, restores accounts, categories, transactions, transfers, and budgets idempotently, and recalculates account balances
