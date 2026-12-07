# Booking Platform — Project Context

## Purpose
Learning project for architecture fundamentals, modular design, DDD, data modelling, transactions, and concurrency.

## Status
Discovery; implementation has not started.

## Technology baseline
Java, Spring Boot, PostgreSQL, Docker Compose. Redis and other infrastructure are conditional on demonstrated requirements.

## Initial domain areas (hypotheses, not final boundaries)
- Organization and identity
- Resource management
- Reservation management
- Notifications / integrations

## Key design questions
- What is the exact reservation lifecycle?
- Which invariants must always hold?
- Can a resource be reserved by multiple organizations?
- How are availability and time zones represented?
- How do we prevent overlapping reservations under concurrent requests?
- Which operations require strong consistency?
- Which module owns each piece of data?

## Decisions
No binding architecture decisions have been made yet. Record decisions as ADRs.

## Current next step
Discover stakeholders, business goals, functional requirements, quality attributes, and constraints before defining module boundaries.
