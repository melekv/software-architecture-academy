# Learning Roadmap

The roadmap is iterative. Topics may be revisited when project work reveals gaps.

## Phase 1 — Architecture foundations
- Software architecture and architectural drivers
- Functional vs non-functional requirements
- Quality attributes: availability, reliability, performance, security, modifiability, scalability
- Constraints, trade-offs, technical debt
- Architecture styles and patterns

**Project:** Enterprise Booking Platform

## Phase 2 — Modular design and domain modelling
- Layered, Hexagonal (Ports & Adapters), and Clean Architecture
- Modular Monolith and module boundaries
- Strategic and Tactical DDD
- Bounded Contexts and Context Mapping
- Aggregates, invariants, domain events
- Dependency management and architecture tests

**Project:** Enterprise Booking Platform

## Phase 3 — Data and concurrency
- Relational modelling, normalization, denormalization
- Indexes and query plans
- Transactions and isolation levels
- MVCC, optimistic/pessimistic locking, deadlocks
- Caching and consistency
- CQRS and read models

**Project:** Enterprise Booking Platform

## Phase 4 — Distributed systems
- Service boundaries and Database per Service
- Synchronous vs asynchronous communication
- REST, messaging, RabbitMQ
- Event-driven architecture
- Eventual consistency
- Transactional Outbox and Inbox
- Idempotency, retries, timeouts
- Saga orchestration/choreography
- Circuit Breaker, Bulkhead, backpressure

**Project:** E-commerce Distributed System

## Phase 5 — Data-intensive systems
- Kafka fundamentals and event streaming
- Partitioning, ordering, consumer groups
- Delivery semantics and replay
- Stream and batch processing
- Data pipelines and read models
- Search/indexing architecture

**Project:** High-Scale Analytics Platform

## Phase 6 — Production architecture
- Scalability and performance engineering
- Security architecture: OAuth 2.0, OIDC, authorization, secrets
- Observability: logs, metrics, traces, OpenTelemetry
- SLI, SLO, SLA and error budgets
- Resilience, disaster recovery, backup and restore
- Load, stress, and failure testing

**Projects:** All projects

## Phase 7 — Infrastructure and delivery
- Docker and reproducible local environments
- CI/CD and deployment strategies
- Kubernetes fundamentals
- Infrastructure as Code
- Cloud architecture concepts
- Configuration and secrets management

**Projects:** All projects

## Phase 8 — Architecture communication and evaluation
- C4 Model and UML where useful
- Architecture Decision Records (ADR)
- Architecture reviews and risk analysis
- ATAM concepts
- Architecture fitness functions
- System Design exercises and architecture katas

**Project:** Architecture Review & System Design

## Completion criteria

A topic is not complete merely because it was explained. The learner should be able to:
1. Explain the problem the concept addresses.
2. Identify when it is and is not appropriate.
3. Compare at least one alternative.
4. Explain important failure modes and operational costs.
5. Apply it in a project and defend the decision.
