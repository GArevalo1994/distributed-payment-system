# ADR-002: Use Transactional Outbox Pattern

## Status
Accepted

## Context
Dual-write risk exists when persisting state to PostgreSQL and publishing events directly to Pub/Sub.

## Decision
Each service writes domain change + outbox event in one DB transaction. A background publisher reads unpublished outbox rows and publishes to Pub/Sub, then marks records as published.

## Consequences
- Prevents lost events due to dual-write inconsistency.
- Adds outbox table and publisher component complexity.
- Requires monitoring for outbox lag and stuck rows.
