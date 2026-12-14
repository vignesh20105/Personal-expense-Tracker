# Spec Delta

## Purpose

Enables offline financial record management on Android and Web via local persistence and pending sync queues, with incremental bidirectional synchronization, deduplication, retryable failure handling, and conflict resolution.

## ADDED Requirements

### Requirement: Local offline persistence and mutation queueing
The system SHALL persist accounts, categories, transactions, transfers, and budgets locally on Android and Web so users can view, add, edit, and delete records while offline, recording pending sync metadata with client-generated unique UUID identifiers.

#### Scenario: Add and edit transactions offline
- **WHEN** a user creates an expense and edits its amount while the device has no internet connection
- **THEN** the client stores the record and pending mutation locally, updates local account balances immediately, and marks the record as pending sync

### Requirement: Automatic and incremental bidirectional synchronization
The system SHALL automatically trigger synchronization when connectivity returns, pushing pending local mutations and pulling incremental server changes since the client's last sync checkpoint.

#### Scenario: Connectivity restored triggers incremental sync
- **WHEN** a previously offline device regains internet connectivity
- **THEN** the client pushes pending local mutations to the sync endpoint, pulls changes since its last server cursor, and updates synchronization status to synced

### Requirement: Idempotent deduplication and retryable failures
The system MUST prevent duplicate records during retries or repeated sync attempts by keying records on unique identifiers and idempotency/mutation IDs, and MUST retain failed mutations for safe retry without data loss.

#### Scenario: Network interruption during sync push
- **WHEN** a sync request fails mid-flight or times out and the client retries the same batch
- **THEN** the server applies each unapplied mutation once, skips already-applied mutation IDs without creating duplicates, and keeps unsynced items queued until acknowledged

### Requirement: Safe conflict resolution across Android and Web
The system SHALL detect concurrent modifications across devices using record version/timestamp metadata and resolve conflicts deterministically without corrupting balances or silently dropping user records.

#### Scenario: Concurrent edit across Android and Web
- **WHEN** the same record is edited offline on Android and modified earlier or concurrently on Web before both sync
- **THEN** the server applies deterministic conflict resolution (preserving server-authoritative version ordering, soft-delete tombstones, and recalculated balances) and returns the winning state to both clients
