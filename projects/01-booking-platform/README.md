# 01 — Enterprise Booking Platform

## Goal
Design and implement a realistic resource-booking platform, beginning as a Modular Monolith. The focus is architectural reasoning, domain boundaries, data consistency, and concurrency.

## Initial technology baseline
- Java and Spring Boot
- PostgreSQL
- Redis (introduced only when justified)
- Docker Compose
- JUnit and Testcontainers

## Business capabilities to explore
- Organizations and memberships
- Users and roles
- Resource catalogue and availability
- Reservations and reservation lifecycle
- Notifications and external integrations (later)

## Architectural constraints
- Start with a Modular Monolith.
- Do not split into microservices prematurely.
- Keep module boundaries explicit.
- Model important business invariants.
- Treat concurrent reservation attempts as a first-class design problem.

## Documents
- [Project context](PROJECT_CONTEXT.md)
- [Requirements](requirements.md)
- [Architecture decisions](architecture/adr/)
- [Lessons learned](lessons-learned.md)
