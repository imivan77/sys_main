# System Maintenance & Handover Guide — OrderCore Platform

> **Template Notice:** This sample page follows industrial operational documentation standards (ITIL v4, ISO/IEC 20000, NIST SP 800-34, and SRE Production Readiness). Replace the sample **OrderCore Platform** values with your target system details before handover sign-off. Related wiki pages: [[Start Here]], [[System Manual]], [[Servers]], [[Accounts]], [[Common Commands]], and [[Login Links]].

---

## 1. Document Control & Metadata

| Field | Value |
| :--- | :--- |
| **Document ID** | `DOC-OPS-ORDERCORE-001` |
| **Document Version** | `2.4` |
| **Status** | Approved for Production Handover |
| **Classification** | Internal — Operations Restricted |
| **System Name** | OrderCore — Order Management & Fulfillment Platform |
| **System ID / CMDB CI** | `CI-APP-0428` |
| **Business Criticality** | Tier 1 (Mission Critical — Revenue Impacting) |
| **Effective Date** | `2026-12-22` |
| **Review Cycle** | Quarterly (or after any Major Release / SEV-1 Incident) |
| **Next Scheduled Review** | `2027-03-22` |
| **Primary Owner** | Platform Operations Team (`ops-ordercore@company.internal`) |

### Revision & Approval History

| Version | Date | Author | Reviewer / Approver | Summary of Changes |
| :--- | :--- | :--- | :--- | :--- |
| `1.0` | `2025-06-15` | A. Tan (Tech Lead) | M. Patel (Eng Manager) | Initial production readiness documentation |
| `2.0` | `2026-01-10` | A. Tan (Tech Lead) | R. Gomez (SRE Lead) | Added Redis Sentinel failover and PITR restore steps |
| `2.3` | `2026-09-04` | L. Chen (Sr. SRE) | R. Gomez (SRE Lead) | Updated RabbitMQ runbook and quarterly DR drill results |
| `2.4` | `2026-12-22` | L. Chen (Sr. SRE) | S. Kumar (Service Owner) | Full handover package prepared for incoming support team |

---

## 2. Executive Summary & Service Level Objectives

### Business Purpose & Scope
**OrderCore** processes all B2C and B2B customer orders from checkout validation through payment authorization, inventory reservation, warehouse fulfillment dispatch, and invoice generation. It serves web storefronts, mobile apps, and ERP integration partners.

- **Average Load:** 450 requests/sec (120,000 orders/day)
- **Peak Load (Promotional Events):** 2,400 requests/sec (650,000 orders/day)
- **In Scope:** Order API, Fulfillment Worker, Notification Dispatcher, PostgreSQL Cluster, Redis Cache, RabbitMQ Broker, Reverse Proxy / Ingress
- **Out of Scope:** Payment Gateway (external SaaS — Stripe/Adyen), Corporate ERP (owned by Finance IT), Storefront Frontend (owned by Digital Experience)

### Service Level Targets (SLA / SLO / Recovery)

| Metric | Target | Measurement Method | Notes |
| :--- | :--- | :--- | :--- |
| **Availability (SLA)** | `99.95%` monthly | External synthetic probes (`/healthz`) | Max 21.6 min unplanned downtime/month |
| **API Latency (SLO)** | `p95 < 250 ms`, `p99 < 600 ms` | Prometheus histogram on `order-api` | Evaluated over 30-day rolling window |
| **Error Budget (SLO)** | `< 0.1%` HTTP 5xx rate | Ingress / Nginx 5xx ratio | Freeze feature releases if budget exhausted |
| **RPO (Data Loss)** | `<= 5 minutes` | Continuous PostgreSQL WAL archiving | S3 cross-region replicated WAL segments |
| **RTO (Recovery Time)** | `<= 30 minutes` (AZ) / `<= 2 hours` (Region) | Tested during semi-annual DR drills | Automated DB failover + IaC region warm standby |
| **Support Coverage** | `24x7` On-Call for SEV-1 / SEV-2 | Pager rotation + Escalation policy | SEV-3 / SEV-4 handled Mon–Fri 08:00–18:00 UTC |
| **Maintenance Window** | Sundays `02:00–04:00 UTC` | Announced 72 hours prior via status page | Zero-downtime preferred for standard deploys |

---

## 3. Ownership, Contacts & Escalation Matrix

### Key Contacts & RACI Summary

| Role | Name / Team | Primary Contact | Escalation Tier | Working Hours | RACI Scope |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Service Owner** | S. Kumar | `s.kumar@company.internal` / `#ordercore-ops` | Tier 3 (Exec/Business) | Mon–Fri 08:00–17:00 UTC | Accountable for SLA & budget |
| **Primary On-Call (L2 SRE)** | Platform SRE Rotation | Pager schedule `PD-ORDERCORE-L2` | Tier 1 (Immediate) | `24x7` | Responsible for triage & recovery |
| **Secondary On-Call (L3 Eng)** | OrderCore Engineering | Pager schedule `PD-ORDERCORE-L3` | Tier 2 (15 min auto-escalate) | `24x7` | Code fixes & deep debugging |
| **Database Administration** | Core Data Team | `dba-oncall@company.internal` / `#dba-help` | Tier 2 (On-demand) | `24x7` | DB failover, tuning, PITR |
| **Network & Cloud Infra** | Cloud Platform Team | `infra-oncall@company.internal` / `#cloud-infra` | Tier 2 (On-demand) | `24x7` | VPC, DNS, LB, firewalls, TLS |
| **Security Operations (SOC)** | InfoSec / SOC | `soc@company.internal` / Hotline `+1-555-0199` | Immediate (Security) | `24x7` | Breaches, credential leaks, DDoS |
| **Business Stakeholder** | E. Morales (Fulfillment Ops) | `e.morales@company.internal` | Notify on SEV-1 / SEV-2 | Mon–Fri 07:00–19:00 UTC | Informed during outages |
| **External Payment Vendor** | PayGate Enterprise Support | Portal Case + `+1-800-555-0142` (PIN in Vault) | Vendor Escalation | `24x7` (15 min P1 SLA) | Payment auth outages |

### Incident Severity & Escalation Policy

| Severity | Definition / Impact | Ack SLA | Status Update Cadence | Target Mitigation | Required Escalation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SEV-1 (Critical)** | Complete service outage, checkout down, data loss, or active security breach | `<= 5 min` | Every `15 min` | `<= 1 hour` | L2 + L3 + Incident Commander + Service Owner + SOC (if security) |
| **SEV-2 (High)** | Partial outage, severe latency degradation, or stuck fulfillment queue affecting >10% orders | `<= 15 min` | Every `30 min` | `<= 4 hours` | L2 + L3 + Business Stakeholder notification |
| **SEV-3 (Medium)** | Minor feature impaired, non-critical batch failure, workaround available | `<= 4 business hrs` | Daily | `<= 2 business days` | L2 Support + Engineering backlog ticket |
| **SEV-4 (Low)** | Cosmetic defect, documentation update, or informational alert | `<= 1 business day` | On state change | Next sprint | Standard ticket queue |

---

## 4. System Architecture & Technical Stack

### High-Level Architecture Diagram

```text
                       [ Web / Mobile / B2B Clients ]
                                     |
                              HTTPS (TLS 1.3)
                                     v
                     +-------------------------------+
                     |  Edge WAF & Load Balancer     |
                     |  (Nginx / Cloud ALB, :443)    |
                     +---------------+---------------+
                                     |
                         HTTP/2 (:8080 internal)
                                     v
          +-----------------------------------------------------+
          |        Order API Cluster (3x Stateless Nodes)       |
          |        order-api-01, order-api-02, order-api-03     |
          |        Runtime: Go 1.23 / systemd                   |
          +------+-------------------+-------------------+------+
                 |                   |                   |
        SQL (:5432)          RESP (:6379)         AMQP (:5671 TLS)
                 v                   v                   v
     +---------------------+  +-------------+   +------------------+
     | PostgreSQL 16 HA    |  | Redis 7.2   |   | RabbitMQ 3.13    |
     | Primary + Sync Stby |  | Sentinel HA |   | 3-Node Quorum    |
     | (Patroni + PgBouncer|  | (Idempotency|   | (order.created,  |
     |  WAL -> S3 Archive) |  |  & Sessions)|   |  order.fulfill)  |
     +---------------------+  +-------------+   +--------+---------+
                 ^                                       |
                 | SQL (:5432)                 AMQP Consume (:5671)
                 |                                       v
          +------+---------------------------------------+------+
          |      Fulfillment Worker Cluster (2x Nodes)          |
          |      order-worker-01, order-worker-02               |
          |      Runtime: Python 3.12 (Celery / asyncio)        |
          +------+-------------------+-------------------+------+
                 |                   |                   |
          HTTPS (:443)        HTTPS (:443)        SMTP/API (:443)
                 v                   v                   v
        [ Payment Gateway ]  [ Warehouse ERP ]   [ Email / SMS SaaS ]
```

### Component Inventory

| Component | Purpose | Tech Stack / Version | Host / Deployment | Port(s) | Scaling / Redundancy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Edge Proxy / LB** | TLS termination, rate limiting, routing | Nginx `1.26` / Keepalived | `lb-01`, `lb-02` | `443` (ext), `8080` (int) | Active-Passive VIP failover |
| **Order API** | Synchronous order CRUD, validation, checkout | Go `1.23`, systemd unit `order-api.service` | `app-01`, `app-02`, `app-03` | `8080` (HTTP), `9090` (metrics) | Active-Active, min 2 of 3 nodes |
| **Fulfillment Worker** | Async payment capture, ERP dispatch, retries | Python `3.12`, systemd unit `order-worker.service` | `wrk-01`, `wrk-02` | `9091` (metrics) | Active-Active competing consumers |
| **Primary Database** | System of record for orders, ledgers, audit | PostgreSQL `16.4`, Patroni, PgBouncer `1.23` | `db-01`, `db-02`, `db-03` | `6432` (pool), `5432` (PG) | 1 Primary + 1 Sync Standby + 1 Async RO |
| **Cache & Locks** | Idempotency keys, rate limits, distributed locks | Redis `7.2` + Redis Sentinel | `cache-01`, `cache-02`, `cache-03` | `6379` (data), `26379` (sentinel) | 1 Master + 2 Replicas, auto-failover |
| **Message Broker** | Durable event bus between API and workers | RabbitMQ `3.13` (Quorum Queues) | `mq-01`, `mq-02`, `mq-03` | `5671` (AMQPS), `15672` (UI) | 3-node cluster, quorum replication |
| **Observability Agent** | Metrics scraping, log shipping, host probes | Prometheus Node Exporter + Vector | All hosts | `9100` (node exporter) | Daemon on every host |

### Core Data Flow (Order Lifecycle)
1. Client submits `POST /v1/orders` with an `Idempotency-Key` header through the Load Balancer to `order-api`.
2. `order-api` checks Redis for duplicate `Idempotency-Key`, validates payload, and inserts the order with status `PENDING` into PostgreSQL via PgBouncer.
3. Within the same database transaction, `order-api` writes an outbox event (`order.created`), which is published to RabbitMQ exchange `orders.events` (confirm mode enabled).
4. `order-worker` consumes `order.created`, calls the external Payment Gateway to capture funds, updates PostgreSQL status to `CONFIRMED`, and publishes `order.fulfill`.
5. `order-worker` dispatches fulfillment payload to Warehouse ERP and triggers customer confirmation via Notification SaaS.
6. Failed messages retry with exponential backoff (`30s`, `2m`, `10m`, `30m`) before routing to dead-letter queue `orders.dlq` for operator review.

### External & Internal Dependencies

| Dependency | Direction | Protocol / Endpoint | Auth Mechanism | Impact if Unavailable | Fallback / Degradation Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Payment Gateway (PayGate)** | Outbound | HTTPS REST (`api.paygate.example`) | Mutual TLS + API Key | New checkouts cannot authorize | Circuit breaker opens after 50% failures in 30s; returns HTTP `503` with retry-after |
| **Warehouse ERP** | Outbound | HTTPS REST (`erp.corp.internal`) | OAuth2 Client Credentials | Shipping dispatch delayed | Orders remain `CONFIRMED`; messages queue safely in RabbitMQ up to 72h |
| **Inventory Service** | Outbound | gRPC (`inventory.svc.internal:8443`) | Internal mTLS | Stock reservation blocked | Falls back to soft-reservation mode (configurable via feature flag `SOFT_INVENTORY_HOLD`) |
| **Notification SaaS** | Outbound | HTTPS REST (`api.notify.example`) | Bearer API Token | Confirmation emails/SMS delayed | Non-blocking; retries in separate `notifications.retry` queue |
| **Corporate SSO / IdP** | Inbound | OIDC / SAML 2.0 | Signed JWT | Admin portal logins blocked | Break-glass local admin account stored in Vault (requires dual-custody approval) |

---

## 5. Environments, Infrastructure & Network Topology

### Environment Matrix

| Environment | Base URL | Region / DC | Deploy Trigger | Data Policy | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Production (`prod`)** | `https://api.ordercore.example` | `dc-east-1` (AZ-A, AZ-B) | Tagged release + CAB approval | Live customer PII (encrypted) | Live revenue traffic |
| **DR Standby (`dr`)** | `https://dr-api.ordercore.example` | `dc-west-2` | Synced with `prod` releases | Continuous async WAL stream | Regional disaster failover |
| **Staging (`stg`)** | `https://stg-api.ordercore.example` | `dc-east-1` | Auto-deploy on `release/*` | Anonymized nightly prod snapshot | UAT, load tests, release verification |
| **Development (`dev`)** | `https://dev-api.ordercore.example` | `dc-east-1` | Auto-deploy on `main` merge | Synthetic seed data only | Engineering integration testing |

### Infrastructure & Server Reference
Full host IP mappings, hardware specs, and OS patch baselines are maintained in [[Servers]]. Access all production hosts strictly via SSH Bastion (`bastion.dc-east-1.internal`) using hardware-backed SSH keys (`FIDO2` / short-lived SSH certificates).

```bash
# Connect to production application host via Bastion
ssh -J opsuser@bastion.dc-east-1.internal opsuser@app-01.prod.internal
```

### Network, Firewall & TLS Certificates

| Rule / Zone | Source | Destination | Port / Protocol | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Public Ingress** | `0.0.0.0/0` (via WAF) | `lb-01`, `lb-02` | `443/TCP` | Public HTTPS API traffic |
| **App Tier** | `lb-*` subnet (`10.20.1.0/24`) | `app-*` subnet (`10.20.2.0/24`) | `8080/TCP` | Internal HTTP/2 proxying |
| **Data Tier (DB)** | `app-*`, `wrk-*` (`10.20.2.0/23`) | `db-*` (`10.20.4.0/24`) | `6432/TCP` | PgBouncer pooled SQL access only |
| **Data Tier (Cache/MQ)** | `app-*`, `wrk-*` | `cache-*`, `mq-*` (`10.20.5.0/24`) | `6379/TCP`, `5671/TCP` | Redis & AMQPS traffic |
| **Admin / SSH** | Bastion (`10.20.0.10/32`) | All prod subnets | `22/TCP` | Audited administrative SSH |
| **Monitoring** | Prometheus (`10.20.9.0/24`) | All prod subnets | `9090–9100/TCP` | Metrics scraping |

- **DNS Management:** Managed via Terraform in `infra-dns` repository (`TTL = 60s` on API A/ALIAS records for fast DR failover).
- **TLS Certificates:** Public certificates issued via DigiCert ACME (auto-renewed 30 days before expiry via `certbot-renew.timer`). Internal mTLS certificates issued by HashiCorp Vault PKI (7-day TTL, auto-rotated by `vault-agent`).

---

## 6. Access Control, Accounts & Secrets Management

> **Security Policy:** Never store plaintext passwords, private keys, API tokens, or recovery codes in this wiki, Git repositories, or chat channels. All secrets are stored exclusively in **HashiCorp Vault** (`https://vault.corp.internal`) under mount `secret/ordercore/prod/`. See [[Accounts]] for role inventories and [[Login Links]] for management URLs.

### New Support Engineer Onboarding Access Checklist
- [ ] Request VPN and SSH Bastion certificate enrollment via IT Service Desk (`ROLE-ORDERCORE-OPS`).
- [ ] Verify SSO access to Grafana, Prometheus, Kibana/OpenSearch, RabbitMQ UI, and PagerDuty (links in [[Login Links]]).
- [ ] Request Vault read-only policy (`ordercore-prod-ro`) for diagnostics and emergency break-glass policy (`ordercore-prod-breakglass`) requiring peer approval.
- [ ] Verify PostgreSQL read-only role (`ro_support`) via Bastion; confirm write operations require Just-In-Time (JIT) elevation ticket.
- [ ] Verify Git repository read/deploy permissions in CI/CD (`gitlab.corp.internal/platform/ordercore`).
- [ ] Complete one test page acknowledgment in PagerDuty and confirm SMS/push/phone escalation works.

### Service Accounts & Secret Rotation Matrix

| Secret / Account Name | Vault Path | Usage | Rotation Cadence | Owner | Rotation Impact |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `pg_order_app` | `secret/ordercore/prod/db` | App DB read/write via PgBouncer | Every 90 days (dual-user zero-downtime) | DBA + SRE | Zero downtime (`pg_order_app_a` / `_b`) |
| `redis_auth_token` | `secret/ordercore/prod/redis` | Redis ACL authentication | Every 90 days | SRE | Rolling restart of `app-*` and `wrk-*` |
| `rmq_worker_cred` | `secret/ordercore/prod/rabbitmq` | AMQPS publish & consume | Every 90 days | SRE | Rolling reload via Vault Agent |
| `paygate_api_key` | `secret/ordercore/prod/paygate` | External payment gateway auth | Every 180 days | Tech Lead | Overlap window 24h in PayGate console |
| `erp_oauth_secret` | `secret/ordercore/prod/erp` | Warehouse ERP OAuth2 token | Every 180 days | Integration Team | Seamless token refresh |
| `breakglass_admin` | `secret/ordercore/prod/breakglass` | Emergency local admin if SSO fails | Rotated immediately after every use | Security + SRE | Audited alert sent to SOC on read |

---

## 7. Configuration, CI/CD & Release Management

### Repositories & Branching Strategy

| Repository | URL | Branching Model | Purpose |
| :--- | :--- | :--- | :--- |
| **OrderCore App** | `git@gitlab.corp.internal:platform/ordercore.git` | Trunk-based + `release/vX.Y` tags | Go API, Python workers, DB migrations |
| **OrderCore Infra** | `git@gitlab.corp.internal:platform/ordercore-infra.git` | `main` (PR + `terraform plan` required) | Terraform, Ansible playbooks, systemd units |
| **Runbooks & Alerts** | `git@gitlab.corp.internal:platform/ordercore-alerts.git` | `main` (auto-linted via `promtool`) | Prometheus alert rules & Grafana JSON dashboards |

### Key Configuration Parameters (`/etc/ordercore/env`)

| Parameter | Scope | Description | Sensitive? | Production Value / Example |
| :--- | :--- | :--- | :--- | :--- |
| `APP_ENV` | API + Worker | Runtime environment identifier | No | `production` |
| `HTTP_PORT` | API | Internal listening port | No | `8080` |
| `DB_POOL_MAX_CONNS` | API | Max connections per API node to PgBouncer | No | `40` |
| `DB_DSN` | API + Worker | PostgreSQL connection string (injected by Vault Agent) | **Yes** | `vault://secret/ordercore/prod/db#dsn` |
| `REDIS_SENTINEL_ADDRS` | API + Worker | Comma-separated Sentinel endpoints | No | `cache-01:26379,cache-02:26379,cache-03:26379` |
| `WORKER_CONCURRENCY` | Worker | Parallel worker threads per host | No | `16` |
| `SOFT_INVENTORY_HOLD` | API | Emergency degradation flag if Inventory svc is down | No | `false` |
| `LOG_LEVEL` | API + Worker | Structured JSON log verbosity (`debug`, `info`, `warn`, `error`) | No | `info` |

### Standard Deployment Procedure
All deployments are automated through GitLab CI/CD and Ansible (`deploy-prod.yml`). Manual binary copies to production hosts are prohibited.

1. **Pre-Deployment Gate:** Verify approved Change Request (CR), green staging soak test (minimum 2 hours), clean Prometheus alerts, and error budget availability.
2. **Database Migrations (Expand-and-Contract):** Run backward-compatible migrations first via CI job `db-migrate-prod` (uses `goose` / `alembic`). Never drop columns in the same release as code removal.
3. **Canary Rollout:** Trigger CI job `deploy-canary` targeting `app-01`. Monitor error rate, `p95` latency, and logs for **15 minutes**.
4. **Full Rolling Deployment:** Trigger `deploy-prod-all` (deploys one node at a time with health-check drain on Load Balancer).
5. **Post-Deployment Verification:** Run automated smoke test suite and confirm order throughput matches baseline on Grafana.

```bash
# Post-deployment smoke check from Bastion
curl -fsS https://api.ordercore.example/healthz | jq .
curl -fsS https://api.ordercore.example/version | jq .
```

### Rollback Procedure
**Trigger Criteria:** HTTP 5xx rate exceeds `0.5%` for 3 consecutive minutes, `p99` latency exceeds `1,500 ms`, or checkout conversion drops >10% post-release.

1. **Application Rollback (Target < 5 min):** Re-run the previous known-good Git tag in GitLab CI (`deploy-rollback` job) or execute Ansible directly from the deployment jump host:

```bash
# Roll back order-api and order-worker to previous verified release tag
cd /opt/deploy/ordercore-infra
ansible-playbook -i inventory/prod.ini playbooks/deploy.yml \
  -e "release_tag=v2.18.3" --tags "app,worker"
```

2. **Database Migration Handling:** Because migrations follow expand-and-contract, rolling back the application rarely requires rolling back schema changes. Only run a down-migration if data corruption is confirmed AND DBA approves:

```bash
# Check migration status before any down-migration (run on db-admin jump host)
goose -dir /opt/ordercore/migrations postgres "$DB_ADMIN_DSN" status
```

3. **Post-Rollback Action:** Post update in `#ordercore-ops`, update the Change Request status to `Rolled Back`, and open a follow-up RCA ticket.

---

## 8. Routine Operations & Maintenance Schedule

### Preventive Maintenance Calendar

| Frequency | Task | Owner | Verification / Output |
| :--- | :--- | :--- | :--- |
| **Daily** | Review Grafana Executive Dashboard, check `orders.dlq` depth (`target = 0`), verify nightly DB backup success alert | Primary On-Call | Daily handoff note in `#ordercore-ops` |
| **Weekly** | Inspect PostgreSQL slow queries (`pg_stat_statements`), review disk growth trend, clear resolved DLQ messages, triage dependency CVE alerts | L2 SRE | Weekly Ops Review ticket |
| **Monthly** | Apply OS security patches (Staging first, then rolling Prod during Sunday window), verify TLS cert expiry >30 days, audit RBAC user list | SRE + Infra | Patch compliance report |
| **Quarterly** | Execute PostgreSQL PITR restore test into isolated sandbox, rotate 90-day service credentials, review & update this Handover Guide | SRE + DBA | Restore test log + Doc version bump |
| **Semi-Annual** | Execute full regional DR failover drill (`dc-east-1` to `dc-west-2`), capacity forecast for peak season, vendor SLA review | SRE + Service Owner | DR Drill Report (RPO/RTO sign-off) |

### Scheduled Jobs & Batch Processes

| Job Name | Schedule (UTC) | Host / Runner | Purpose | Max Duration | Failure Impact & Safe Re-run |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ordercore-outbox-sweeper` | `*/2 * * * *` | `wrk-01` (systemd timer, DB lock) | Re-publishes stuck outbox rows older than 60s | `30 sec` | Idempotent; safe to run manually anytime |
| `ordercore-reconcile-pay` | `0 1 * * *` | `wrk-01` (systemd timer) | Reconciles daily settled payments vs PayGate CSV | `15 min` | Finance discrepancy; re-run with `--date=YYYY-MM-DD` |
| `pg-basebackup-s3` | `0 3 * * *` | `db-02` (Standby via `pgBackRest`) | Full/Diff PostgreSQL backup to S3 | `45 min` | Missed backup alert; run `pgbackrest backup` |
| `ordercore-archive-purge` | `0 4 * * 0` | `wrk-02` (systemd timer) | Archives completed orders >18 months to cold storage | `60 min` | Gradual DB bloat; safe to resume next window |
| `certbot-renew` | `0 5 * * *` | `lb-01`, `lb-02` (systemd timer) | Renews TLS certificates <30 days from expiry | `1 min` | Alert fires at 21 days; run `certbot renew --dry-run` |

### Common Operational Commands
Additional host diagnostics are cataloged in [[Common Commands]].

```bash
# 1. Check service health across API and worker services
systemctl status order-api.service order-worker.service --no-pager

# 2. Tail structured JSON application logs with error filtering
journalctl -u order-api.service -f -o cat | jq 'select(.level=="error" or .level=="warn")'

# 3. Inspect PostgreSQL HA cluster state (Patroni)
patronictl -c /etc/patroni/patroni.yml list

# 4. Inspect PgBouncer active pools and waiting clients
psql -h 127.0.0.1 -p 6432 -U pgbouncer_mon pgbouncer -c "SHOW POOLS;"

# 5. Inspect RabbitMQ queue depth and consumer counts
rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers

# 6. Check Redis replication and Sentinel master status
redis-cli -p 26379 SENTINEL get-master-addr-by-name ordercore-master
```

---

## 9. Monitoring, Logging & Alerting

### Observability Stack & Dashboards
Direct URLs are stored in [[Login Links]].
- **Metrics (Prometheus + Grafana):** Dashboard `OrderCore — Golden Signals` tracks RPS, HTTP 5xx %, latency percentiles, DB connection saturation, Redis hit ratio, and RabbitMQ queue depth.
- **Business Telemetry:** Dashboard `OrderCore — Business Health` tracks orders/min, payment authorization rate, and fulfillment dispatch lag.
- **Centralized Logs (OpenSearch / Kibana):** Index pattern `ordercore-prod-*` (30 days hot, 365 days cold S3 archive). Every request carries an `X-Correlation-ID` header propagated across API, RabbitMQ headers, and worker logs.
- **Distributed Tracing (Tempo / Jaeger):** 10% baseline sampling, 100% sampling on errors and requests >500 ms.

### Alert Catalog & Triage Mapping

| Alert Name | Severity | Trigger Condition | Probable Cause | Immediate Action |
| :--- | :--- | :--- | :--- | :--- |
| `OrderAPIHigh5xxRate` | **SEV-1** | 5xx > `1%` for `3 min` | Bad deploy, DB down, or upstream timeout | Execute **Runbook 1** below |
| `OrderAPISyntheticDown` | **SEV-1** | 2+ probe regions fail `/healthz` for `2 min` | LB/Nginx outage, DNS, or full app crash | Check `lb-01`/`lb-02` VIP & **Runbook 1** |
| `PostgresPrimaryDown` | **SEV-1** | Patroni reports no leader for `1 min` | DB host failure or split-brain | Verify Patroni failover; page DBA if no leader |
| `PgBouncerPoolExhausted` | **SEV-2** | Waiting clients > `20` for `2 min` | Slow queries or connection leak | Execute **Runbook 2** below |
| `RabbitMQQueueBacklog` | **SEV-2** | `order.fulfill` > `5,000` msgs for `10 min` | Worker crash or Warehouse ERP slowness | Execute **Runbook 3** below |
| `OrderDLQNonEmpty` | **SEV-3** | `orders.dlq` > `0` msgs for `15 min` | Poison payload or permanent upstream error | Inspect message headers & replay after fix |
| `HostDiskSpaceCritical` | **SEV-2** | Root or `/var/lib/postgresql` > `85%` | Unrotated logs or stalled WAL archive | Execute **Runbook 4** below |
| `TLSCertExpiringSoon` | **SEV-2** | Cert expiry < `14 days` | ACME renewal timer failed or DNS challenge blocked | Execute **Runbook 5** below |

---

## 10. Incident Response & Troubleshooting Runbooks

### Standard Incident Triage Protocol
1. **Acknowledge** the alert in PagerDuty within SLA and open an incident channel (`#inc-YYYYMMDD-brief`).
2. **Assess Blast Radius:** Check Grafana Golden Signals — is it 1 node, 1 AZ, 1 dependency, or total outage?
3. **Stabilize First, Debug Second:** Prefer rollback, traffic drain, or restarting a wedged node to restore customer traffic before deep root-cause forensics (capture quick heap/log snapshots first if safe).
4. **Communicate:** Post status updates at the severity cadence (every 15 min for SEV-1).
5. **Close & Postmortem:** Every SEV-1 and SEV-2 requires a blameless Postmortem within 48 business hours with tracked preventive action items.

---

### Runbook 1: High HTTP 5xx Error Rate / Service Unresponsive
**Symptoms:** `OrderAPIHigh5xxRate` or `OrderAPISyntheticDown` firing; elevated `502` / `503` / `504` responses at Nginx.

**Step 1 — Diagnose**
```bash
# Check Nginx upstream errors on lb-01 / lb-02
tail -n 100 /var/log/nginx/ordercore_error.log

# Check if a deployment occurred in the last 60 minutes and inspect API error logs
journalctl -u order-api.service --since "15 minutes ago" -p err --no-pager | tail -n 50

# Test local API health endpoint directly on each app node
curl -v http://127.0.0.1:8080/healthz
```

**Step 2 — Mitigate**
- If a recent release correlates with the spike: execute the **Rollback Procedure** (Section 7) immediately.
- If a single app node is unhealthy (`OOMKilled` in `dmesg -T` or hung): remove it from Nginx upstream or restart cleanly:

```bash
# Restart single unhealthy API node and verify recovery
sudo systemctl restart order-api.service
sleep 3 && curl -fsS http://127.0.0.1:8080/healthz
```

- If errors show `context deadline exceeded` calling Inventory Service: enable graceful degradation by setting `SOFT_INVENTORY_HOLD=true` via Ansible config override and reloading `order-api`.

**Step 3 — Verify**
- Confirm 5xx rate drops below `0.1%` for 5 consecutive minutes on Grafana and synthetic probes return green.

---

### Runbook 2: Database Connection Pool Exhaustion / Slow Queries
**Symptoms:** `PgBouncerPoolExhausted` alert; API latency spikes >2s; `timeout waiting for connection` errors in logs.

**Step 1 — Diagnose**
```sql
-- Run on PostgreSQL Primary to find long-running queries and lock blockers
SELECT pid, now() - query_start AS duration, state, wait_event_type, wait_event, left(query, 120) AS query
FROM pg_stat_activity
WHERE state <> 'idle' AND now() - query_start > interval '5 seconds'
ORDER BY duration DESC;

-- Identify blocking and blocked PIDs
SELECT blocked.pid AS blocked_pid, blocking.pid AS blocking_pid, left(blocking.query, 100) AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking ON blocking.pid = ANY(pg_blocking_pids(blocked.pid));
```

**Step 2 — Mitigate**
- Cancel non-critical analytical or runaway queries cleanly first (`pg_cancel_backend`); use `pg_terminate_backend` only if cancel does not clear within 10 seconds:

```sql
-- Graceful query cancel (preferred)
SELECT pg_cancel_backend(<pid>);

-- Force terminate stuck session (only if cancel fails)
SELECT pg_terminate_backend(<pid>);
```

- If `idle in transaction` connections are piling up from a misbehaving worker node, restart that specific `order-worker` node.

**Step 3 — Verify**
- Confirm `cl_waiting` in `SHOW POOLS;` returns to `0` and API `p95` latency normalizes below `250 ms`.

---

### Runbook 3: Message Queue Backlog / Worker Stall
**Symptoms:** `RabbitMQQueueBacklog` alert; orders stuck in `CONFIRMED` status without shipping updates.

**Step 1 — Diagnose**
```bash
# Check queue depth and active consumers on mq-01
rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers

# Check worker service logs on wrk-01 and wrk-02
journalctl -u order-worker.service --since "20 minutes ago" --no-pager | tail -n 80
```

**Step 2 — Mitigate**
- If `consumers = 0`: restart `order-worker.service` on `wrk-01` and `wrk-02` and verify RabbitMQ connectivity (`nc -zv mq-01.prod.internal 5671`).
- If Warehouse ERP is throttling (`HTTP 429` or `503`): temporarily lower `WORKER_CONCURRENCY` from `16` to `4` to avoid aggravating ERP overload; coordinate with Finance IT.
- For messages in `orders.dlq`: inspect root cause via RabbitMQ Management UI, fix the upstream issue, then shovel messages back to the main queue.

**Step 3 — Verify**
- Confirm `messages_ready` is steadily decreasing and no new messages enter `orders.dlq`.

---

### Runbook 4: Disk Space Exhaustion (>85% / 95%)
**Symptoms:** `HostDiskSpaceCritical` alert; risk of PostgreSQL entering panic shutdown or RabbitMQ triggering disk alarm (blocking all publishers).

**Step 1 — Diagnose**
```bash
# Identify full mount points and largest directories
df -h
du -xh --max-depth=2 /var | sort -rh | head -n 20

# Check if PostgreSQL WAL archive is failing (causing pg_wal growth)
psql -U postgres -c "SELECT archived_count, failed_count, last_failed_wal, last_failed_time FROM pg_stat_archiver;"
```

**Step 2 — Mitigate**
- **Application / Worker Hosts:** Vacuum systemd journal safely and clear old compressed logs:

```bash
sudo journalctl --vacuum-size=500M
find /var/log/ordercore -name "*.gz" -mtime +7 -delete
```

- **Database Hosts:** **NEVER manually delete files inside `pg_wal`!** Fix the `pgBackRest` S3 connectivity/credential issue so PostgreSQL archives and recycles WAL safely. If emergency space is needed immediately, expand the underlying cloud volume (`growpart` + `resize2fs`/`xfs_growfs`) and alert DBA.

**Step 3 — Verify**
- Confirm disk utilization drops below `70%` and `pg_stat_archiver` resumes advancing `last_archived_wal`.

---

### Runbook 5: TLS Certificate Expiry or Upstream API Outage
**Symptoms:** `TLSCertExpiringSoon` alert or sudden client TLS handshake failures.

```bash
# Inspect live certificate expiration date
echo | openssl s_client -servername api.ordercore.example -connect api.ordercore.example:443 2>/dev/null | openssl x509 -noout -dates -issuer

# Force renewal and reload Nginx gracefully on lb-01 and lb-02
sudo certbot renew --force-renewal --deploy-hook "systemctl reload nginx"
```

- Verify renewal succeeded across **both** `lb-01` and `lb-02` and confirm updated expiry date via `openssl`.

---

## 11. Backup, Restore & Disaster Recovery (DR / BCP)

### Backup Policy Matrix

| Asset | Tool / Method | Frequency | Retention | Storage & Encryption | Verification Cadence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL Full** | `pgBackRest` | Weekly (Sunday 03:00 UTC) | 90 days | S3 `s3://corp-backups-ordercore` (AES-256 KMS, cross-region replicated) | Quarterly automated restore drill |
| **PostgreSQL Diff** | `pgBackRest` | Daily (Mon–Sat 03:00 UTC) | 30 days | Same S3 bucket + object lock (immutable 14 days) | Daily checksum verification |
| **PostgreSQL WAL** | Continuous `archive_command` | Continuous (< 60s lag) | 30 days | Same S3 bucket (enables PITR to any second) | Monitored via `pg_stat_archiver` alert |
| **RabbitMQ Definitions** | `rabbitmqadmin export` | Daily (02:30 UTC) | 30 days | GitOps + S3 encrypted bucket | Verified on staging rebuild |
| **Infra & Config** | Git + Terraform State | Every commit | Indefinite | GitLab + S3 versioned Terraform backend | Verified via CI plan |

### PostgreSQL Point-in-Time Recovery (PITR) Procedure
Use this procedure in case of accidental destructive DDL/DML or data corruption.

1. **Declare SEV-1** and halt writes by scaling down `order-api` and `order-worker` (or placing Nginx into maintenance mode).
2. **Identify Exact Recovery Target Timestamp** (UTC) from audit logs or deployment history prior to corruption.
3. **Provision Clean Restore Target** (never overwrite the corrupted primary before taking a forensic snapshot):

```bash
# On fresh/clean target DB node: stop PostgreSQL and restore to target UTC timestamp
sudo systemctl stop patroni
sudo -u postgres pgbackrest --stanza=ordercore-prod \
  --delta --type=time "--target=2026-12-22 06:45:00+00" \
  --target-action=promote restore

# Start PostgreSQL and verify data integrity before re-enabling traffic
sudo systemctl start postgresql
sudo -u postgres psql -d ordercore -c "SELECT count(*), max(created_at) FROM orders;"
```

4. **Validate & Re-establish HA:** Confirm row counts and latest order timestamp with Business Stakeholder, re-initialize Patroni cluster members from the restored leader, and resume application traffic.

### Regional Disaster Recovery Failover (`dc-east-1` to `dc-west-2`)
**Trigger Criteria:** Regional cloud outage or unrecoverable primary datacenter failure expected to exceed 30 minutes (requires **Service Owner + Incident Commander** approval).

1. **Freeze Primary:** Ensure `dc-east-1` Ingress is blocked/disabled to prevent split-brain writes if the region partially recovers.
2. **Promote DR Database:** On `dr-db-01.dc-west-2`, confirm latest replicated WAL timestamp and promote standby to Primary via `patronictl`.
3. **Scale Up DR Compute:** Run Terraform workspace `dr-active` to bring `order-api` (3 nodes) and `order-worker` (2 nodes) to full production capacity.
4. **Verify DR Health:** Run smoke tests against `https://dr-api.ordercore.example/healthz` and confirm payment/ERP outbound allowlists work from `dc-west-2`.
5. **Switch DNS:** Update Route53 / DNS weight for `api.ordercore.example` to `dc-west-2` (`TTL = 60s`). Monitor traffic shift and error rates for 30 minutes.
6. **Last DR Drill Result:** Executed `2026-10-18` — Achieved **RPO = 1m 40s**, **RTO = 48 minutes** (Passed; report stored in `DOC-DR-2026-Q4`).

---

## 12. Known Issues, Technical Debt & Tribal Knowledge

### Active Known Issues

| Issue ID | Description | Operational Impact | Approved Workaround | Tracking Ticket | Target Fix |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `KI-014` | Warehouse ERP rejects Unicode emojis in customer shipping notes | Order retries 4x then lands in `orders.dlq` | Strip non-BMP characters via `scripts/sanitize-dlq.py` and replay | `ORD-4821` | `v2.20.0` (Q1 2027) |
| `KI-019` | `order-worker` memory slowly grows over ~14 days due to PDF invoice library leak | Worker hits 80% RAM warning if unpatched >2 weeks | Monthly rolling restart during Sunday patch window clears memory | `ORD-4902` | `v2.19.2` (Jan 2027) |
| `KI-023` | Promotional flash sales >2,000 RPS saturate `db-01` CPU if report cron overlaps | Temporary `p95` latency spike (~500 ms) | Pause `ordercore-reconcile-pay` timer during announced flash sales | `ORD-5011` | Read-replica routing Q2 2027 |

### Critical Tribal Knowledge ("Gotchas")
- **PgBouncer Transaction Pooling:** `order-api` uses PgBouncer in `transaction` pool mode — never enable PostgreSQL prepared statements (`PREPARE`) or session-level `SET` variables in app code without disabling pooling compatibility checks.
- **RabbitMQ Quorum Queues:** Never run `rabbitmqctl force_boot` without checking quorum state across all 3 nodes (`mq-01`, `mq-02`, `mq-03`), or unconfirmed messages may be lost.
- **PayGate Webhook IP Allowlist:** PayGate sends asynchronous refund webhooks from static IPs; any WAF rule change must preserve the `PAYGATE_WEBHOOK_ALLOWLIST` group in Terraform.

---

## 13. Third-Party Licenses, Vendors & Compliance

### Vendor & License Register

| Vendor / Product | License / Plan | Renewal Date | Support SLA | Account / Support Reference |
| :--- | :--- | :--- | :--- | :--- |
| **PayGate Enterprise** | Transaction-based SaaS | `2027-06-30` | `24x7` (15 min P1) | Contract `CNT-PG-8812` / Portal in [[Login Links]] |
| **NotifyCloud SMS/Email** | Enterprise Volume Tier | `2027-03-31` | `24x7` (1 hr P1) | Contract `CNT-NC-2041` |
| **DigiCert ACME TLS** | Annual Multi-Domain EV | `2027-08-15` | Business Hours | Managed by Cloud Platform Team |
| **PostgreSQL / Redis / RabbitMQ** | Open Source (PostgreSQL / BSD / MPL) | N/A | Internal DBA / SRE | Security advisories tracked via CVE feed |

### Compliance & Data Governance
- **PCI-DSS Scope:** OrderCore **never** stores raw credit card PANs or CVVs — tokenization occurs directly between client and PayGate. Only tokenized payment references (`tok_...`) are stored in PostgreSQL.
- **GDPR / PII Handling:** Customer name, email, and shipping address are encrypted at rest (disk + S3 KMS) and masked automatically in application logs (`log_pii_masking=true`). Right-to-Erasure requests are processed via `scripts/gdpr-anonymize.py --customer-id <id>` (audited ticket required).
- **Audit Logs:** Administrative SSH sessions, Vault secret reads, and privileged DB queries are streamed immutably to the SOC SIEM and retained for **7 years** (SOC 2 Type II / ISO 27001 control).

---

## 14. Handover & Knowledge Transfer (KT) Sign-Off Checklist

### Operational Readiness Verification
- [ ] **Architecture & Codebase Walkthrough:** Incoming team reviewed architecture, data flow, dependencies, and repositories.
- [ ] **Access & Security Verified:** All incoming support engineers verified VPN, Bastion SSH, Vault, Grafana, Logs, PagerDuty, and CI/CD access.
- [ ] **Runbook Walkthrough:** All 5 core runbooks reviewed; incoming team executed diagnostic commands in Staging.
- [ ] **Shadowing & Reverse-Shadowing:** Incoming team shadowed 1 production deployment and independently executed 1 staging deployment + rollback while outgoing team observed.
- [ ] **Backup & Restore Verified:** Incoming team reviewed `pgBackRest` alerts and observed a PITR restore drill in sandbox.
- [ ] **Monitoring & On-Call Cutover:** PagerDuty rotation updated; test alerts acknowledged end-to-end by incoming L2/L3 engineers.
- [ ] **Open Risks & Backlog Handed Over:** All open incidents, `KI-*` known issues, upcoming license renewals, and pending maintenance tasks transferred in Jira/ServiceNow.

### Formal Handover Sign-Off

| Role | Name | Sign-Off Status | Date |
| :--- | :--- | :--- | :--- |
| **Outgoing Tech Lead / SME** | A. Tan | Pending Sign-Off | `YYYY-MM-DD` |
| **Outgoing SRE Lead** | L. Chen | Pending Sign-Off | `YYYY-MM-DD` |
| **Incoming Support Lead** | `[Name]` | Pending Sign-Off | `YYYY-MM-DD` |
| **Incoming Engineering Owner** | `[Name]` | Pending Sign-Off | `YYYY-MM-DD` |
| **Service Owner (Approver)** | S. Kumar | Pending Sign-Off | `YYYY-MM-DD` |
