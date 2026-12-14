# Spec Delta

## Purpose

Manages user-owned financial accounts across Cash, Bank Account, UPI, and Wallet types, including manual opening balances, editing, archiving/deletion, combined balance calculation, and account transaction history.

## ADDED Requirements

### Requirement: Create financial accounts across supported types
The system SHALL allow users to create multiple financial accounts of type `Cash`, `BankAccount`, `UPI`, or `Wallet` with a display name, opening balance in decimal precision, and optional bank name and nickname.

#### Scenario: Create a bank account with opening balance
- **WHEN** a user creates a `BankAccount` with bank name "SBI", display name "SBI Savings", optional nickname, and opening balance `20000.00`
- **THEN** the system stores the active account with current balance `20000.00` in default currency `INR`

#### Scenario: Create multiple accounts of the same or different types
- **WHEN** a user creates additional bank accounts, a `Cash` wallet, and a `UPI` account
- **THEN** the system persists each account independently under that user's workspace

### Requirement: Edit, archive, and delete financial accounts
The system SHALL allow users to edit account metadata and either archive an account to preserve history or delete an account according to safety constraints.

#### Scenario: Edit account details
- **WHEN** a user updates an account's display name, bank name, or nickname
- **THEN** the system persists the changes without altering historical transactions or computed balance

#### Scenario: Archive an account
- **WHEN** a user archives an active account
- **THEN** the system marks the account as archived, retains its historical records, and excludes it from new transaction selections and combined active balance

#### Scenario: Delete an unused account
- **WHEN** a user deletes an account that has no linked transactions or transfers
- **THEN** the system removes or tombstones the account from active listings

#### Scenario: Prevent unsafe hard deletion when transactions exist
- **WHEN** a user attempts to delete an account with linked transactions or transfers
- **THEN** the system rejects destructive removal and instructs the user to archive the account instead

### Requirement: Individual and combined active account balances
The system SHALL compute and display each account's current balance and the combined total balance across all active accounts using decimal arithmetic.

#### Scenario: Combined balance excludes archived accounts
- **WHEN** a user has active accounts totaling `₹78,000.00` and an archived account with `₹2,000.00`
- **THEN** the combined active balance equals `₹78,000.00`

### Requirement: Account transaction history
The system SHALL provide a chronological transaction and transfer history scoped to a specific account owned by the user.

#### Scenario: View account history
- **WHEN** a user opens a specific account's history view
- **THEN** the system lists expenses, incomes, and transfers involving that account in reverse chronological order with pagination
