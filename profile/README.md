# ERP Microservices POC

A polyglot microservices POC showcasing:
- Event-driven architecture (RabbitMQ)
- Hexagonal architecture (Ports & Adapters)
- gRPC for queries
- Kubernetes (k3s) on AWS Free Tier
- Observability (Prometheus/Grafana + Elasticsearch/Kibana)
- Keycloak for JWT auth

## Repositories
- Platform (docs + infra): https://github.com/<ORG>/poc-platform
- CRM (.NET + MongoDB): https://github.com/<ORG>/poc-crm
- Financial (Python + FastAPI + Postgres): https://github.com/<ORG>/poc-financial
- Banking Integration (Java + CNAB240 + S3): https://github.com/<ORG>/poc-banking-integration
- SCM (Spring): https://github.com/<ORG>/poc-scm
- HCM (Laravel): https://github.com/<ORG>/poc-hcm

## Main flow (Showcase)
Invoice → Accounts Receivable → CNAB240 → S3
Documentation: https://github.com/<ORG>/poc-platform/tree/main/docs

## Topics
All repositories are tagged with:
`poc-erp`, `microservices`, `event-driven`, `hexagonal-architecture`, `kubernetes`, `aws-free-tier`, `rabbit-mq`, `grpc`

