# Talaia Bank

> Talaia Bank is a fictional entity created for learning purposes. It is not related to any real financial institution.

A software architecture study project. It starts as a modular monolith and evolves, stage by stage, into a system deployed on AWS. The goal is not the product but the decisions: every architectural choice is recorded as an ADR with its trade-offs.

## Status

Stage 0 — setup. No application code yet.

## Planned functional scope

1. Customers and onboarding / KYC
2. Accounts
3. Double-entry ledger (source of truth for balances)
4. Transfers and payments (internal ACID transfers; simulated SEPA transfers as a saga)
5. Fraud detection
6. Notifications
7. Identity (own Authorization Server, compared against a managed IdP)
8. Open Banking (PSD2: AIS, then PIS)
9. Minimal Angular front end

## Architectural roadmap

| Stage | Architecture |
|---|---|
| E1 | Modular monolith (Spring Modulith) |
| E2 | + Double-entry ledger + internal events with outbox |
| E3 | + Identity / OAuth2 |
| E4 | Extraction of Notifications and Fraud + Kafka + SEPA saga |
| E5 | Containers + gateway + observability |
| E6 | AWS: ECS Fargate + RDS + infrastructure as code |
| E7 | Serverless pieces + EventBridge/SQS + Cognito + CQRS projection in DynamoDB |
| E8 | Real Multi-AZ, designed multi-region |

Stages are planned, not built. This table is updated as each one is completed.

## Tech baseline

- Java 25, Spring Boot 4.2, Spring Modulith 2.2
- PostgreSQL
- Base package: `com.talaiabank`

## Repository layout

```
docs/adr/         Architecture Decision Records (ADR-NNN-title.md)
docs/c4/          C4 diagrams
docs/solution/    Solution document, DR and cost estimates
infra/terraform/  Infrastructure as code
services/         Modules and services
```

## Conventions

- Decisions live in `docs/adr/`, starting from the template `ADR-000-plantilla.md`.
- No new service without an ADR explaining which problem it solves.
- AWS resource prefix: `talaia-`.
