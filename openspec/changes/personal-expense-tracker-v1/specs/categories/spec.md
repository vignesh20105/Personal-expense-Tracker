# Spec Delta

## Purpose

Manages default and user-defined income and expense categories with icon and color attributes, enforcing separation between income and expense categories and safe deletion rules.

## ADDED Requirements

### Requirement: Default income and expense categories provisioned per user
The system SHALL provision default expense categories (Food, Transportation, Shopping, Bills, Healthcare, Entertainment, Education, Rent, Personal, Others) and default income categories (Salary, Freelancing, Business, Interest, Investment returns, Gifts, Other income) for each newly registered user.

#### Scenario: New user receives default categories
- **WHEN** a new user completes registration
- **THEN** the user's workspace contains all 10 default expense categories and 7 default income categories with preset icons and colors

### Requirement: Custom category creation and editing
The system SHALL allow users to create custom categories and edit category name, icon, and color while preserving strict separation between `Expense` and `Income` category types.

#### Scenario: Create custom expense category
- **WHEN** a user creates a category named "Subscriptions" of type `Expense` with a chosen icon and color
- **THEN** the category becomes available for expense selection and expense budget assignment, and is excluded from income category lists

#### Scenario: Edit category metadata
- **WHEN** a user renames a category or changes its icon or color
- **THEN** the system updates the category and reflects the new display attributes on linked historical transactions

### Requirement: Safe category deletion
The system SHALL allow users to delete a category only when doing so is safe, preventing deletion or requiring reassignment when active transactions or budgets reference that category.

#### Scenario: Delete unused custom category
- **WHEN** a user deletes a custom category that has no referencing transactions or budgets
- **THEN** the system removes or tombstones the category from the user's category list

#### Scenario: Block unsafe deletion of referenced category
- **WHEN** a user attempts to delete a category referenced by existing transactions or budgets
- **THEN** the system rejects the deletion with a validation message explaining the existing references
