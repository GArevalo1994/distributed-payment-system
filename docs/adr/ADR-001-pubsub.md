# ADR-001: Use Google Cloud Pub/Sub for asynchronous messaging

## Status
Accepted

## Context
The platform requires asynchronous communication, retries, and decoupled service processing in GCP.

## Decision
Use Google Cloud Pub/Sub as the default event bus with topic-per-event-family, subscriptions per consumer, and dedicated DLQ topics/subscriptions.

## Consequences
- Native GCP managed messaging with horizontal scalability.
- At-least-once delivery requires idempotent consumers.
- Local development uses Pub/Sub emulator.
