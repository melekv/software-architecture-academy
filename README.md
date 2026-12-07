# Software Architecture Academy

A practical, project-based learning program focused on software architecture, system design, distributed systems, and production engineering.

The repository is the **source of truth** for the learning roadmap, project specifications, architecture decisions, and progress.

## Learning approach

Each learning unit follows this cycle:

1. **Understand** — concepts, terminology, and trade-offs.
2. **Analyze** — identify business goals, constraints, and quality attributes.
3. **Design** — explore alternatives and document decisions.
4. **Implement** — build incrementally; avoid copy-paste solutions.
5. **Review** — evaluate the architecture, failure modes, and trade-offs.
6. **Reflect** — record lessons learned and update progress.

## Technology baseline

- Primary learning language: Java with Spring Boot
- Comparative language/framework: PHP with Symfony
- Data: PostgreSQL, Redis, Elasticsearch/OpenSearch
- Messaging: RabbitMQ, Apache Kafka
- Local infrastructure: Docker and Docker Compose
- Testing: JUnit, integration tests, Testcontainers
- Documentation: Markdown, C4 Model, Architecture Decision Records (ADR)

Technology choices are learning defaults, not mandatory answers. Each significant choice should be justified.

## Repository map

- `roadmap/` — curriculum and progress
- `fundamentals/` — architecture concepts and study notes
- `projects/` — four practical learning projects
- `knowledge-base/` — reusable technical notes
- `templates/` — ADR, lesson, and architecture review templates

## Current status

See [roadmap/progress.md](roadmap/progress.md) and [roadmap/next-session.md](roadmap/next-session.md).

## Mentoring principles

- Explain in Polish; keep standard technical terminology in English where useful.
- Do not provide complete implementations immediately.
- Ask the learner to make and defend design decisions.
- Explain alternatives, costs, risks, and trade-offs.
- Prefer realistic requirements and failure scenarios over toy examples.
- Do not introduce complexity without a demonstrated need.
