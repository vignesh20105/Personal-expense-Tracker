# Spec Delta

## Purpose

Supports transferring money between two accounts owned by the same user, updating source and destination balances atomically while excluding transfers from income and expense report totals.

## ADDED Requirements

### Requirement: Create account-to-account money transfer
The system SHALL allow users to record a transfer of a positive decimal amount from a source active account to a distinct destination active account owned by the same user, with transaction date and optional description.

#### Scenario: Successful transfer updates both balances
- **WHEN** a user transfers `₹5,000.00` from "SBI Savings" (`₹20,000.00`) to "HDFC Savings" (`₹35,000.00`)
- **THEN** the system records the transfer, updates "SBI Savings" to `₹15,000.00`, and updates "HDFC Savings" to `₹40,000.00`

#### Scenario: Reject same-account or cross-user transfer
- **WHEN** a user attempts to transfer money where source equals destination or either account belongs to another user
- **THEN** the system rejects the transfer with a validation or authorization error and leaves balances unchanged

### Requirement: Edit, delete, and view transfer history
The system SHALL maintain a paginated transfer history and allow editing or deleting transfers with atomic balance reconciliation on both source and destination accounts.

#### Scenario: Delete transfer reverses both account balances
- **WHEN** a user deletes a previously recorded `₹5,000.00` transfer from "SBI Savings" to "HDFC Savings"
- **THEN** the system removes or tombstones the transfer, credits `₹5,000.00` back to "SBI Savings", and deducts `₹5,000.00` from "HDFC Savings"

### Requirement: Exclude transfers from income and expense totals
The system MUST NOT count account-to-account transfers as income or expenses in dashboard summaries, budgets, or financial reports.

#### Scenario: Transfer preserves monthly income, expense, and combined balance
- **WHEN** a user transfers `₹5,000.00` between two active accounts in a month with `₹50,000.00` income and `₹10,000.00` expenses
- **THEN** monthly income remains `₹50,000.00`, monthly expenses remain `₹10,000.00`, and combined active balance remains unchanged
