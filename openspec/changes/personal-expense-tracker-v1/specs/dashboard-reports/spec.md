# Spec Delta

## Purpose

Provides month-selectable financial dashboard summaries and analytical reports (daily, weekly, monthly, yearly, account-wise, category-wise, income-vs-expense, and savings) along with chart datasets.

## ADDED Requirements

### Requirement: Monthly financial dashboard summary
The system SHALL display a dashboard for a user-selected month (defaulting to the current month) showing total available balance across active accounts, monthly income, monthly expenses, monthly savings (`income - expenses`), account-wise balances, recent transactions, category-wise expense summary, and income-versus-expense chart data.

#### Scenario: View dashboard for a selected month
- **WHEN** a user selects month `2026-03` on the dashboard
- **THEN** the system returns total active balance, March 2026 income, March 2026 expenses, March 2026 savings, per-account balances, recent transactions, and category/comparison chart series

### Requirement: Time-based expense reports
The system SHALL generate daily, weekly, monthly, and yearly expense reports over user-selected periods using decimal aggregation and excluding transfers.

#### Scenario: Generate monthly and yearly expense breakdown
- **WHEN** a user requests a yearly report for `2026`
- **THEN** the system returns total expenses and monthly breakdown points suitable for bar and line trend charts

### Requirement: Account-wise, category-wise, income-vs-expense, and savings reports
The system SHALL generate account-wise activity reports, category-wise expense pie-chart breakdowns, income-versus-expense comparisons, and net savings reports.

#### Scenario: Category-wise expense pie chart report
- **WHEN** a user requests category-wise expense analytics for a date range
- **THEN** the system returns each expense category's total spent and share percentage, excluding transfers and deleted records

#### Scenario: Savings and income-vs-expense report
- **WHEN** a user requests an income-versus-expense and savings report across multiple months
- **THEN** the system returns per-month income, expense, and net savings (`income - expense`) series
