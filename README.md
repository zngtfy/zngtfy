# Toan Nguyen — Senior Backend, Platform & Distributed Systems Engineer

Backend and platform engineer whose software engineering career dates back to 2008, spanning fintech, enterprise, and analytics domains. I design distributed systems end-to-end — from domain-driven backend services and identity boundaries to Kubernetes infrastructure, GitOps delivery, and cloud deployment.

---

## CSNP — Core Services Network Platform

An independent, self-funded engineering project to explore and validate architecture decisions under realistic system constraints, modeled after exchange-style fintech architecture. End-to-end engineering across application code, infrastructure, GitOps, documentation, and deployment validation.

**What's inside:**

- **6 business domains** (.NET 10 / C#, DDD, CQRS): Wallet, Payment, Trading, Ledger, Payout, Compliance
- **Event-driven reliability**: Outbox/Inbox with MassTransit + RabbitMQ; Saga pattern for distributed transaction coordination
- **Reconciliation**: Wallet↔Ledger and Payment↔Provider boundaries — idempotent processing and reconciliation
- **Trading engine**: In-memory order matching with `Channel<T>`, price-time priority order book, real-time SignalR feed
- **Identity and access**: Keycloak-based OIDC/JWT authentication and authorization boundaries
- **Presentation and BFF**: Go BFF, Angular admin, and Next.js web apps using same-origin access patterns
- **Infrastructure from bare-metal**: Proxmox VE → VM provisioning (Terraform + Ansible) → Kubernetes (kubeadm v1.35, Calico CNI)
- **Network segmentation**: pfSense 4-zone architecture (WAN / LAN / DMZ / MGMT), Zero Trust isolation
- **AWS deployment validation**: VPC, EKS + IRSA (OIDC), and ALB Ingress deployed and smoke-tested in lab/staging environments
- **GitOps and runtime delivery**: Kubernetes and Docker GitOps flows with DEV → UAT → PROD environment alignment
- **Security**: Keycloak, OIDC/JWT, and HashiCorp Vault secrets injection
- **Documentation**: ADRs, C4/UML, HLD/LLD, runbooks, and Day-0 → Day-2 operational playbooks

---

## Tech Stack

| Layer | Stack |
|---|---|
| Backend | .NET 10 / C#, Go, Java / Spring Boot |
| Frontend | Angular, Next.js, React, TypeScript |
| Architecture | Clean Architecture, DDD, CQRS, Outbox/Inbox, Saga, Reconciliation |
| Messaging | MassTransit, RabbitMQ, Kafka, SignalR |
| Data | PostgreSQL, SQL Server, Oracle (primary focus); MySQL (additional relational experience); MongoDB, Redis |
| Platform | Kubernetes (kubeadm + EKS), Helm, ArgoCD, Jenkins, Harbor |
| Cloud & IaC | AWS (VPC, EKS, ALB, IRSA, S3, Cognito; lab/staging validation), Azure (.NET application delivery), Terraform, Ansible, Proxmox VE |
| Networking | pfSense, Zero Trust, 4-zone segmentation |
| Security | Keycloak, OAuth2/OIDC, JWT, HashiCorp Vault, SSH governance |
| Observability | Prometheus, Grafana, Loki |

---

> Building distributed systems that are reliable, auditable, and operationally correct — from domain model through deployment validation.
