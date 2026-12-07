# 02 — E-commerce Distributed System

## Goal
Explore service boundaries, asynchronous communication, distributed consistency, and resilience.

## Candidate capabilities
- Product catalogue
- Ordering
- Inventory
- Payments
- Notifications

## Topics
Database per Service, messaging, RabbitMQ, Outbox/Inbox, idempotency, Saga, retries, timeouts, circuit breakers, observability.

## Rule
Start with business capabilities and failure scenarios. Do not assume every capability must become a separate microservice.
