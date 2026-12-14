# Spec Delta

## Purpose

Manages multi-user registration, email/password and Google OAuth authentication, session tokens, password recovery, profile management, account deletion, and strict per-user workspace isolation.

## ADDED Requirements

### Requirement: Email and password registration
The system SHALL allow new users to register with a unique email address and a password, storing only a secure cryptographic password hash.

#### Scenario: Successful user registration
- **WHEN** a user submits a valid unused email address and compliant password
- **THEN** the system creates the user account, hashes the password, and initializes default categories and user settings

#### Scenario: Duplicate email registration rejected
- **WHEN** a user submits an email address already registered in the system
- **THEN** the system rejects the registration with a conflict error and does not expose existing account details

### Requirement: Email and password login
The system SHALL authenticate registered users via email and password and issue a short-lived access token alongside a persisted refresh token.

#### Scenario: Valid credentials login
- **WHEN** a registered user submits valid email and password credentials
- **THEN** the system verifies the password hash and returns an access token and refresh token

#### Scenario: Invalid credentials rejected
- **WHEN** a user submits an incorrect password or unknown email
- **THEN** the system rejects authentication with an unauthorized error

### Requirement: Google OAuth authentication
The system SHALL allow users to authenticate using a verified Google OAuth identity token, creating or linking their private workspace automatically.

#### Scenario: First-time Google sign-in
- **WHEN** a user signs in with a valid Google OAuth token whose email has no existing account
- **THEN** the system creates a new user record linked to the Google subject, provisions default categories, and issues session tokens

#### Scenario: Returning Google sign-in
- **WHEN** a user signs in with a valid Google OAuth token matching an existing user
- **THEN** the system authenticates the user and issues session tokens without duplicating the user record

### Requirement: Session refresh and logout
The system SHALL manage authentication sessions using refresh token rotation and revoke active refresh tokens upon logout.

#### Scenario: Token refresh with valid refresh token
- **WHEN** a client presents an active, unrevoked refresh token
- **THEN** the system issues a new access token and rotates the refresh token, invalidating the prior refresh token

#### Scenario: Logout revokes session
- **WHEN** an authenticated user logs out
- **THEN** the system revokes the current refresh token so it can no longer be used to obtain access tokens

### Requirement: Password reset and password change
The system SHALL support forgot-password recovery via time-limited reset tokens and authenticated password changes requiring current password verification.

#### Scenario: Forgot and reset password flow
- **WHEN** a user requests a password reset and submits a valid unexpired reset token with a new password
- **THEN** the system updates the stored password hash and revokes existing refresh tokens

#### Scenario: Authenticated password change
- **WHEN** an authenticated user submits their valid current password and a new password
- **THEN** the system updates the password hash and preserves workspace access

### Requirement: Profile management and account deletion
The system SHALL allow authenticated users to view and update their profile details and permanently delete their account and associated financial workspace.

#### Scenario: Profile update
- **WHEN** an authenticated user updates their display name or profile preferences
- **THEN** the system persists the updated profile fields for that user only

#### Scenario: Account deletion removes user workspace
- **WHEN** an authenticated user confirms deletion of their account
- **THEN** the system revokes all sessions and deletes or purges the user's profile and private financial records

### Requirement: Strict per-user authorization and data isolation
The system MUST enforce authentication on all private endpoints and MUST restrict every query and mutation so users can access only records they own.

#### Scenario: Unauthenticated request rejected
- **WHEN** a client requests a protected endpoint without a valid access token
- **THEN** the system returns an unauthorized error without returning financial data

#### Scenario: Cross-user access denied
- **WHEN** an authenticated user requests, updates, or deletes a resource owned by another user
- **THEN** the system denies access with a not-found or forbidden response and leaves the other user's data untouched
