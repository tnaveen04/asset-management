# Centralized Windows Monitoring & Asset Management System

Architecture:
Windows computers → Agent → API Server → Database → Dashboard

## Overview
Each Windows 10/11 machine runs a small agent (PowerShell or EXE) that collects:
- Hardware inventory
- CPU, RAM, Disk usage
- Windows Event Logs (Security, System, Defender, Updates, etc.)
- Uptime, boot time
- Network information (IP/MAC)
- Agent health

Agent sends JSON to PHP API server; server enqueues via Redis and inserts into MySQL. A web Dashboard visualizes data, alerts, and inventory.

## Key Features
- Hardware inventory and full device details
- Metrics collected every 5 minutes
- Selected Windows Event Log collection
- Store-and-forward buffering for up to 48h of server downtime
- Redis-backed queue and workers for reliable ingestion
- Dashboard with charts, inventory, event viewer, and alerts

## Requirements

### A. Clients
- 20 clients/offices
- ~100 computers each → ≈ 2,000 devices

### B. Windows Agent
Must run on Windows 10/11 and collect:
- Inventory: hostname, serial, manufacturer, model, asset tag, OS, RAM, disks, NICs, CPU
- Metrics (every 5 min): CPU%, memory%, available RAM, disk usage per drive
- Windows Event Logs: Security, System, Application, Defender, Windows Update, Group Policy
- Store & forward locally if server offline; resend when available; handle 2 days downtime

### C. API Server (PHP)
- Accept JSON from agent
- API key validation
- Push to Redis queue
- Efficient MySQL insertion via worker
- Health-check endpoints and dashboard API

### D. Database (MySQL / MariaDB)
Tables:
- clients, api_keys, devices, metrics_cpu, metrics_memory, metrics_disk, windows_events, rollups, retention_config, alerts
Retention:
- Metrics: 30 days
- Windows logs: 180 days

### E. Redis Queue
- Hold incoming jobs (metrics/events)
- Prevent DB overload and support backlog
- Persist (AOF/RDB)

### F. Dashboard
- Performance charts (CPU, Memory, Disk)
- Full inventory with search (hostname, client, serial)
- Event log viewer with filters (Event ID, hostname, log type, time range)
- Client summary and alerts panel

### G. Alerting
Store alerts in DB for:
- CPU > 90% for 10 minutes
- Disk < 10%
- High RAM usage
- Offline device
- Critical Windows events (e.g., Event IDs 41, 55)

### H. Server Spec
- Single server: 8 vCPU, 32 GB RAM, 500 GB NVMe
- Ubuntu 22.04, Nginx reverse proxy, PHP 8.1+FPM, MySQL 8, Redis (~2GB)
- TLS, firewall (443), backups (MySQL dump → S3)

### I. Reliability
- Agent must buffer on outage
- Redis persistence enabled
- MySQL backups
- Worker auto-restart

## Summary
Build a Windows-only centralized monitoring & asset management system (agent, PHP API, Redis queue, MySQL DB, Dashboard) for ~2,000 devices with robust store-and-forward and alerting.

## Project Roadmap — step-by-step plan (tracked)

Progress legend:
- [x] Completed
- [>] In progress
- [ ] Pending

Phase 0 — Prep & repo
- [x] Create README.md and project directory scaffold
- [x] Define requirements and high-level architecture

Phase 1 — API bootstrap (completed)
- [x] Initialize PHP project (composer), add basic structure and .env.example
- [x] /health and /ingest endpoints implemented (api/public/index.php, ApiController)

Phase 2 — Worker & Queue (scaffolded)
- [x] Implement worker scaffold (workers/queue_consumer.php) — improved batch-ready worker with prepared statements
- [x] Supervisor and systemd service files scaffolded (infra/supervisor, infra/systemd)
- [x] Docker compose + nginx dev configs scaffolded (infra/docker-compose.yml, infra/nginx/default.conf)

Phase 3 — Windows agent (PoC)
- [x] PowerShell prototype agent that collects inventory, metrics, events, and uses a local JSON queue (agent/powershell/agent.ps1)

Phase 4 — Dashboard & UI
- [ ] Scaffold React app (pending)
- [ ] Implement charts and event viewer (pending)

Phase 5 — Ops, retention, and rollups
- [x] DB migration 001_init.sql scaffolded (api/migrations/001_init.sql)
- [x] Backup script scaffolded (scripts/backup_mysql_to_s3.sh)
- [x] Redis persistence recommended in infra/docker-compose.yml
- [ ] Implement rollup cron jobs and retention enforcement (pending)

Phase 6 — Security & hardening
- [ ] TLS, secrets management, rate limits (pending)

Phase 7 — Testing & deployment
- [x] Basic CI workflow scaffolded (.github/workflows/ci.yml)
- [ ] End-to-end tests & deployment automation (pending)

Notes:
- I scaffolded the core server components and a PowerShell agent PoC. Next steps that I can continue to scaffold on request:
  - React dashboard skeleton
  - More complete API controllers, authentication, and DB migrations refinements
  - Packaging the agent as a native executable and an installer
  - Rollup and retention cron scripts

Next immediate actions (I will perform if you confirm)
1. Scaffold PHP API project files (composer.json, public/index.php, src/bootstrap.php) and add /health and /ingest endpoints.
2. Commit scaffold and update README with status.

Commands to run locally (Windows PowerShell)
- git add README.md
- git commit -m "docs: add roadmap and progress"
- To scaffold API (on dev machine or WSL/Ubuntu): 
  - php -v (ensure PHP 8.1+)
  - composer init
  - composer require vlucas/phpdotenv predis/predis

Would you like me to start Phase 1 and scaffold the PHP API now?