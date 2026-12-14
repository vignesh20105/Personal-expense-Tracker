# Spec Delta

## Purpose

Manages recording, updating, deleting, searching, filtering, sorting, and paginating expense and income transactions while maintaining exact account balances using decimal precision.

## ADDED Requirements

### Requirement: Record expense transactions
The system SHALL allow users to record an expense with decimal amount (> 0), expense category, active account, transaction date, payment method, description, and optional notes, deducting the amount from the selected account balance.

#### Scenario: Add valid expense updates account balance
- **WHEN** a user records an expense of `₹450.00` against "HDFC Savings" (balance `₹35,000.00`) in category "Food"
- **THEN** the system persists the expense and updates "HDFC Savings" balance to `₹34,550.00`

#### Scenario: Reject expense using an income category or foreign account
- **WHEN** a user submits an expense referencing an `Income` category or an account not owned by the user
- **THEN** the system rejects the request with a validation or authorization error

### Requirement: Record income transactions
The system SHALL allow users to record income with decimal amount (> 0), income category, receiving active account, transaction date, optional payment method/source, description, and optional notes, adding the amount to the receiving account balance.

#### Scenario: Add valid income updates receiving account balance
- **WHEN** a user records income of `₹50,000.00` in category "Salary" into "SBI Savings" (balance `₹20,000.00`)
- **THEN** the system persists the income record and updates "SBI Savings" balance to `₹70,000.00`

### Requirement: Edit and delete transactions with balance reconciliation
The system SHALL allow users to edit or delete their own expense and income transactions and SHALL atomically reconcile affected account balances when amount, type, or account changes.

#### Scenario: Edit expense amount and account
- **WHEN** a user changes an expense from `₹500.00` on Account A to `₹800.00` on Account B
- **THEN** the system restores `₹500.00` to Account A, deducts `₹800.00` from Account B, and persists the updated transaction

#### Scenario: Delete income reverses balance credit
- **WHEN** a user deletes an income transaction of `₹2,000.00` from Account A
- **THEN** the system removes or tombstones the transaction and decreases Account A's balance by `₹2,000.00`

### Requirement: Search, filter, sort, and paginate transactions
The system SHALL support searching transactions by description/notes, filtering by transaction type (`Expense`/`Income`), date range, category, and account, sorting by date or amount, and paginated retrieval.

#### Scenario: Filter and sort paginated expenses
- **WHEN** a user queries transactions filtered by category "Food", account "UPI Account", date range within March 2026, and sorted by amount descending with page size 20
- **THEN** the system returns up to 20 matching user-owned transactions ordered by amount descending alongside pagination metadata
