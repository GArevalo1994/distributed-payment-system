# ADR-003: Idempotency via PostgreSQL source of truth + Redis optimization

## Status
Accepted

## Context
Payment and refund creation endpoints must prevent duplicate processing under retries and client/network failures.

## Decision
Persist idempotency records in PostgreSQL with unique constraints as source of truth. Use Redis as fast lookup cache and short-lived lock mechanism to reduce contention and duplicate in-flight requests.

## Consequences
- Strong correctness via DB constraints.
- Faster repeat request handling via Redis cache.
- Redis failures degrade performance, not correctness.
