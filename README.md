# MiniTech Store — Mini Order Platform

A production-inspired **e-commerce microservices monorepo** built with **Java 25**, **Spring Boot 4.1**, **PostgreSQL**, **Redis Streams**, **Docker**, and **Playwright E2E**.

The platform consists of **15 independently deployable services** (14 domain microservices + a custom **API Gateway** without its own database), **14 isolated PostgreSQL databases** (*Database-per-Service*), the **MiniTech Store** customer storefront, and the **MiniTech Control Center** operator & diagnostics dashboard.

![Java 25](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot 4.1](https://img.shields.io/badge/Spring%20Boot-4.1.0-6DB33F?logo=springboot)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14_DBs-4169E1?logo=postgresql)
![Redis Streams](https://img.shields.io/badge/Redis-Streams-DC382D?logo=redis)
![Playwright](https://img.shields.io/badge/Playwright-E2E-2EAD33?logo=playwright)
![Docker](https://img.shields.io/badge/Docker%20%26%20K8s-Ready-2496ED?logo=docker)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Engineering Highlights

- **Microservices & Database-per-Service:** 14 domain services with strict schema ownership (zero shared tables) behind a custom **API Gateway** (`RestClient` proxy, hop-by-hop header filtering, safe-method retry policy, W3C `traceparent` and `X-Correlation-Id` / MDC propagation).
- **Event-Driven Reliability:** Asynchronous order, payment, notification, and billing workflows powered by **Redis Streams**, leased **Transactional Outbox** publishers, durable **Consumer Inboxes** (ACK only after SQL commit), **Saga** order consistency & recovery, idempotent commands, and **Resilience4j** (Circuit Breaker, Retry) with HTTP calls executed strictly outside DB transactions.
- **Security & Secrets Management:** Shared `platform-security` module, JWT/JWKS rotation, **Refresh Token Rotation** with replay family revocation, **WebAuthn (Passkeys)**, TOTP MFA with versioned encryption keys, atomic Redis IP rate limiting, and **SOPS + age** encrypted local secret vaults.
- **Payments & VAT Billing:** Supports local payment simulation and **Stripe Checkout** (signed webhooks, durable recovery, refunds), deferred cash-on-delivery/pickup settlement, and automated VAT invoice (`FV/YYYY/MM/...`) & credit note (`KOR/YYYY/MM/...`) PDF generation with streaming ZIP export.
- **Performance & Data Lifecycle:** Cursor-based pagination (`X-Has-More` / `X-Next-Cursor`), batched catalog/availability reads (up to 100 IDs), bounded worker queues with graceful shutdown, scheduled data retention policies, and customer data export/deletion workflows.
- **Multi-Layer Quality Gates:** Unit tests, PostgreSQL/Redis **Testcontainers** integration tests, OpenAPI response-schema contract tests across all 14 services, **Playwright** browser regression (Chromium, Firefox, WebKit, Mobile) + accessibility checks, **OWASP ZAP** DAST scans, k6/JMeter load tests, and Chaos resilience tests.
- **Observability & Operations:** Local **Control Center** web dashboard (`:18100`) & CLI, **Prometheus**, **Grafana**, **Alertmanager** (10 alert rules), **Mailpit** local SMTP inbox, durable notification DLQ replay, and encrypted database/Redis backup & restore drills.
- **Containers & Deployment Templates:** Containerized builds for all 15 services + frontend, validated Kubernetes manifests (`deploy/components.json`), and a GitHub Actions CI pipeline with **Trivy** vulnerability scanning and **Cosign** image signing.

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph Clients["Clients"]
        UI["MiniTech Storefront (:18070)<br/>Native ES Modules"]
        CC["Control Center (:18100)<br/>Operator Dashboard & Test Runner"]
    end

    GW["API Gateway (:18080)<br/>Routing, Redis Rate Limiting, Resilience4j, MDC/Traceparent"]

    subgraph Core["Core Commerce Services (Java 25 + Spring Boot 4.1)"]
        CAT["Product (:18081) & Promotion (:18089)"]
        ORD["Order (:18082) & Inventory (:18083)"]
        PAY["Payment (:18084) & Billing (:18095)"]
        CUS["Customer (:18087) & Delivery (:18088)"]
    end

    subgraph Engagement["Engagement & Support Services"]
        SUP["Notification (:18086), Chat (:18093), Returns (:18094)"]
        SOC["Wishlist (:18090), Review (:18091), Recommendation (:18092)"]
    end

    subgraph Infra["Local Infrastructure (127.0.0.1)"]
        PG[("14 Independent PostgreSQL DBs<br/>(:15432 – :15445)")]
        RED[("Redis Streams & Rate Limit<br/>(:16379)")]
        MAIL["Mailpit SMTP (:11025 / :18025)"]
        MON["Prometheus (:19090) + Grafana (:13000) + Alertmanager (:19093)"]
    end

    UI --> GW
    CC --> GW
    GW --> CAT & ORD & PAY & CUS & SUP & SOC
    CAT & ORD & PAY & CUS & SUP & SOC --> PG
    GW & PAY & SUP --> RED
    SUP --> MAIL
    Core & Engagement -. "/actuator/prometheus" .-> MON
```

---

## Visual Showcase

### MiniTech Store (Client Storefront)

The frontend client (`http://127.0.0.1:18070`) connects through the API Gateway and supports catalog browsing, daily Hot Shot promotions, cart & checkout, account security, order history, invoice downloads, returns, and live support chat.

| Main Storefront & Promotions | Customer Authentication & Passkeys |
| :---: | :---: |
| ![MiniTech Storefront Homepage](docs/screenshots/storefront-home.png) | ![Customer Authentication Modal](docs/screenshots/storefront-auth.png) |

| Real-Time Customer Support Chat |
| :---: |
| ![Live Support Chat](docs/screenshots/storefront-chat.png) |

### MiniTech Control Center (Operator Dashboard)

The dark-themed local operator dashboard (`http://127.0.0.1:18100`) manages service health, SOPS secrets, quality gates, backups, diagnostics, and live cross-database business inspection.

| Operations Dashboard (15 Services & 14 DBs) | Operations & SOPS Secrets Management |
| :---: | :---: |
| ![Control Center Dashboard](docs/screenshots/control-center-dashboard.png) | ![Control Center Operations](docs/screenshots/control-center-operations.png) |

| Quality Gates & Test Suite Runner | Cross-Database Business Data Inspector |
| :---: | :---: |
| ![Control Center Tests](docs/screenshots/control-center-tests.png) | ![Control Center Business Data](docs/screenshots/control-center-data.png) |

---

## Services & Data Ownership

Every domain service owns its own PostgreSQL database (no cross-service table sharing) and shares the `platform-security` module and root Maven parent.

| Service | Directory | HTTP Port | PostgreSQL Port | Responsibility |
| :--- | :--- | ---: | ---: | :--- |
| **API Gateway** | `api-gateway` | `18080` | *(none)* | Unified `/api/v1/**` routing, Redis rate limiting, correlation IDs, Resilience4j |
| **Product Service** | `product-service` | `18081` | `15433` | Product catalog, SKU, technical specs, pricing, batched checkout lookups |
| **Order Service** | `order-service` | `18082` | `15432` | Order lifecycle, Saga orchestration, cancellation fencing, server-side pricing |
| **Inventory Service** | `inventory-service` | `18083` | `15434` | Stock levels, atomic receipts & ledger, reservations, versioned stock corrections |
| **Payment Service** | `payment-service` | `18084` | `15435` | Simulated & Stripe Checkout payments, idempotent commands, `payment-events` outbox |
| **Notification Service** | `notification-service` | `18086` | `15436` | Event consumer inbox, Mailpit SMTP dispatch, durable DLQ with operator replay |
| **Customer Service** | `customer-service` | `18087` | `15437` | Accounts, JWT/JWKS, Refresh Token Rotation, WebAuthn Passkeys, TOTP MFA, audit |
| **Delivery Service** | `delivery-service` | `18088` | `15438` | Delivery methods, quotes, pickup locations, shipment tracking |
| **Promotion Service** | `promotion-service` | `18089` | `15439` | Daily Hot Shot rotation, price history, promo codes, paid bestsellers |
| **Wishlist Service** | `wishlist-service` | `18090` | `15440` | Customer favourite products list |
| **Review Service** | `review-service` | `18091` | `15441` | Verified-purchase product reviews with moderation (`PENDING` → published) |
| **Recommendation Service** | `recommendation-service` | `18092` | `15442` | Similar products and personalized recommendations from paid order history |
| **Chat Service** | `chat-service` | `18093` | `15443` | Customer support conversations and operator replies via Control Center |
| **Returns Service** | `returns-service` | `18094` | `15444` | Return and complaint requests with status workflow |
| **Billing Service** | `billing-service` | `18095` | `15445` | VAT invoices (`FV/YYYY/MM/...`), credit notes (`KOR/...`), PDF cache, streaming ZIP export |

Shared infrastructure (bound exclusively to `127.0.0.1`):
- **Redis Event Broker & Rate Limiting:** `127.0.0.1:16379` (`payment-events`, `invoice-events`)
- **Mailpit (local SMTP & Web UI):** `127.0.0.1:11025` / `http://127.0.0.1:18025`
- **Monitoring (`docker-compose.monitoring.yaml`):** Prometheus `http://127.0.0.1:19090`, Grafana `http://127.0.0.1:13000`, Alertmanager `http://127.0.0.1:19093`

---

## Quick Start

> **Environment & resource note:** The full local stack runs **15 Spring Boot services + 14 PostgreSQL databases + Redis + Mailpit + Nginx** (~32 containers, ~8 GB RAM recommended) on WSL2 / Linux / macOS via Control Center using **SOPS + age** encrypted vaults stored outside the repository. Reviewers looking for a quick architecture walkthrough can review the Mermaid diagram, service ownership table, visual showcase, and green GitHub Actions CI above without provisioning the full cluster. The `prod` profile contains validated Kubernetes/OpenBao/TLS templates and is intentionally blocked for local execution until target cluster secrets and payment/SMTP providers are provisioned.

### 1. Start Control Center (Recommended)

```bash
# WSL / Linux / macOS
bash ./scripts/start.sh

# Terminal menu mode (CLI)
bash ./scripts/start.sh --cli

# Windows PowerShell helper (opens WSL)
.\scripts\start.ps1
```

Open **`http://127.0.0.1:18100`** and use **Operations → Profiles and secrets → Create DEV secrets** (if setting up for the first time), then launch infrastructure and services.

### 2. CLI Startup Sequence (`dev` profile)

```bash
# Environment & repository checks
bash scripts/control-center/control-center.sh github-check
bash scripts/control-center/control-center.sh environment-check

# Initialize local encrypted secrets (first time only)
bash scripts/control-center/control-center.sh secrets-init
bash scripts/control-center/control-center.sh secrets-setup dev

# Start infrastructure, all 15 services, storefront, and diagnostics
bash scripts/control-center/control-center.sh profile-set dev
bash scripts/control-center/control-center.sh infra-up
bash scripts/control-center/control-center.sh broker-up
bash scripts/control-center/control-center.sh mailpit-up
bash scripts/control-center/control-center.sh app-run-all
bash scripts/control-center/control-center.sh frontend-up
bash scripts/control-center/control-center.sh doctor
```

### 3. Containerized Services & Monitoring

```bash
# Build images and run all 15 services + frontend in Docker
bash scripts/control-center/control-center.sh images-build
bash scripts/control-center/control-center.sh docker-apps-up

# Start Prometheus + Grafana + Alertmanager
bash scripts/control-center/control-center.sh monitoring-up
```

Key local URLs:
- **MiniTech Storefront:** `http://127.0.0.1:18070`
- **API Gateway:** `http://127.0.0.1:18080`
- **Control Center:** `http://127.0.0.1:18100`
- **Mailpit Inbox:** `http://127.0.0.1:18025`
- **Grafana / Prometheus:** `http://127.0.0.1:13000` / `http://127.0.0.1:19090`

---

## Testing & Quality Gates

### Backend Unit & Integration Tests (Maven + Testcontainers)

```bash
# Full monorepo unit tests
./mvnw -B test

# Full integration suite (PostgreSQL & Redis via Testcontainers)
./mvnw -B -Pintegration verify

# Build a single service with shared dependencies
./mvnw -pl order-service -am package
```

### Playwright Browser Regression (Node.js 20+ / 22 LTS)

```bash
bash scripts/control-center/control-center.sh ui-test-install
bash scripts/control-center/control-center.sh ui-test-smoke
bash scripts/control-center/control-center.sh ui-test
bash scripts/control-center/control-center.sh ui-test-system
bash scripts/control-center/control-center.sh ui-test-browsers
bash scripts/control-center/control-center.sh ui-test-report
```

### Kubernetes Template Validation

```bash
python3 scripts/deploy/generate-k8s.py --check
bash scripts/control-center/control-center.sh k8s-validate
```

List all available Control Center commands (including OpenAPI contract checks, OWASP ZAP DAST, k6/JMeter load tests, Chaos tests, DLQ replay, and backup/restore drills):

```bash
bash scripts/control-center/control-center.sh --list
```

---

## Documentation & Security Rules

- **Operating Manuals:** [General_Instruction_EN.md](docs/General_Instruction_EN.md) (English) | [General_Instruction.md](docs/General_Instruction.md) (Polish)
- **Detailed Architecture, Module & Rollout Notes:** [docs/compliance/IMPLEMENTATION_AND_AUDIT_NOTES.md](docs/compliance/IMPLEMENTATION_AND_AUDIT_NOTES.md)
- **Access Control & Security Model:** [docs/compliance/A01_A02_KONTROLA_DOSTEPU.md](docs/compliance/A01_A02_KONTROLA_DOSTEPU.md)
- **Service Endpoints & Startup Reference:** [order-service/README.md](order-service/README.md) | [infra/vault/README.md](infra/vault/README.md)

**Repository hygiene:** Never commit `gitIgnoreOwn/`, local `.env` files, real `*.env.sops` vaults, age/JWT keys, private certificates, kubeconfig files, database backups, logs, or runtime reports. Run `bash scripts/control-center/control-center.sh github-check` before pushing.

---

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).
