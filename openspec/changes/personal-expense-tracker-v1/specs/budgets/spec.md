# Spec Delta

## Purpose

Manages overall monthly spending limits and category-wise monthly budgets, tracks spent/remaining amounts and consumption percentages, and triggers threshold notifications at 80% and 100% consumption.

## ADDED Requirements

### Requirement: Configure overall and category-wise monthly budgets
The system SHALL allow users to create, update, and delete an overall monthly budget and per-category monthly expense budgets for a given year and month.

#### Scenario: Set overall and category budgets for a month
- **WHEN** a user sets an overall monthly budget of `₹40,000.00` and a "Food" category budget of `₹8,000.00` for `2026-04`
- **THEN** the system persists both budget limits scoped to that user and month

#### Scenario: Prevent category budget on income category
- **WHEN** a user attempts to create a budget linked to an `Income` category
- **THEN** the system rejects the request with a validation error

### Requirement: Calculate spent, remaining, and consumption percentage
The system SHALL compute amount spent, remaining budget (`limit - spent`), and consumption percentage (`(spent / limit) * 100`) from non-deleted expenses in that month, excluding transfers.

#### Scenario: Budget status reflects recorded expenses
- **WHEN** a user has a "Food" budget of `₹8,000.00` and records `₹6,400.00` in "Food" expenses during that month
- **THEN** the budget summary reports spent `₹6,400.00`, remaining `₹1,600.00`, and consumption `80.00%`

### Requirement: Budget threshold notifications at 80% and 100%
The system SHALL notify users (respecting notification preferences) when an overall or category budget reaches or crosses 80% consumption and when it exceeds 100% consumption.

#### Scenario: Warning triggered at 80% consumption
- **WHEN** a new or edited expense causes a monthly budget's consumption to reach at least 80% and below 100%
- **THEN** the system emits an 80% budget warning notification once for that threshold in that month

#### Scenario: Exceeded alert triggered above 100% consumption
- **WHEN** a new or edited expense causes a monthly budget's consumption to exceed 100%
- **THEN** the system marks the budget as exceeded and emits a budget-exceeded notification
