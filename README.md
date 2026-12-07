<div align="center">

# ERP for SMEs

**A ready-to-run ERP platform for small and medium businesses, built on ERPNext v16 and the Frappe Framework.**

Sales · Inventory · Purchasing · Accounting · CRM — in one connected system.

![ERPNext](https://img.shields.io/badge/ERPNext-v16-0089FF)
![Frappe](https://img.shields.io/badge/Frappe_Framework-v16-1C1C1C)
![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-11.8-003545?logo=mariadb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-6.2-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-amd64_|_arm64-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-reverse_proxy-009639?logo=nginx&logoColor=white)

</div>

> **Note:** This is a showcase repository. The source code for this ERP and for my overseas
> client projects is kept in **private repositories**.
> **Please [contact me](#contact)** to discuss my skills and past project experience, including this ERP
> and other overseas projects, or to arrange access to the code or a live walkthrough.

---

## Overview

Many SMEs still run their business on spreadsheets, chat apps and several disconnected tools. Data is copied by hand, numbers don't match, and nobody has the full picture.

This project packages ERPNext into a **customised, easy-to-deploy ERP** for SMEs:

- One system for sales, stock, purchasing, accounting and customers
- A modern, rebranded interface with light and dark themes
- A one-command Docker setup that runs on laptops, servers and ARM cloud machines
- An end-user manual so non-technical staff can start quickly

---

## Features

| Module                       | What it covers                                                                                                    |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Accounts**                 | Sales and purchase invoices, payments, journal entries, bank reconciliation, taxes, P&L, balance sheet, cash flow |
| **Selling**                  | Quotations, sales orders, price lists, pricing rules, sales analytics                                             |
| **Buying**                   | Material requests, supplier quotations, purchase orders, supplier scorecards                                      |
| **Stock**                    | Items, warehouses, stock entries, delivery notes, batch and serial numbers, reorder levels, stock valuation       |
| **CRM**                      | Leads, opportunities, customer communication history, campaigns                                                   |
| **Manufacturing** _(add-on)_ | Bills of materials, work orders, job cards, production planning                                                   |
| **Projects** _(add-on)_      | Projects, tasks, timesheets, project costing and billing                                                          |
| **Assets** _(add-on)_        | Asset register, depreciation, maintenance                                                                         |

Plus the Frappe platform features: role-based permissions, approval workflows, custom print formats, report builder, dashboards, data import/export and a REST API.

---

## Architecture

```mermaid
flowchart LR
    U[Browser] -->|:8080| F[frontend<br/>Nginx]
    F --> B[backend<br/>Gunicorn · Frappe/ERPNext]
    F --> W[websocket<br/>Socket.IO :9000]
    B --> DB[(MariaDB 11.8)]
    B --> RC[(Redis cache)]
    B --> RQ[(Redis queue)]
    QS[queue-short worker] --> RQ
    QL[queue-long worker] --> RQ
    S[scheduler] --> RQ
    W --> RQ
    C[configurator<br/>one-off setup] -.writes config.-> B
```

| Service                       | Role                                                      |
| ----------------------------- | --------------------------------------------------------- |
| `frontend`                    | Nginx reverse proxy serving the app and static assets     |
| `backend`                     | Frappe/ERPNext application server (Gunicorn)              |
| `websocket`                   | Real-time updates and notifications (Socket.IO)           |
| `queue-short` / `queue-long`  | Background job workers (emails, reports, imports)         |
| `scheduler`                   | Scheduled jobs (recurring documents, reminders)           |
| `configurator`                | One-off container that writes database and Redis settings |
| `db`                          | MariaDB 11.8                                              |
| `redis-cache` / `redis-queue` | Caching and job queue                                     |

All services run on a shared Docker network and use named volumes for persistent data.

---

## What I built

- **Containerised deployment:** Docker Compose setup split into application and data layers, with environment-based configuration and named volumes for persistence.
- **Upgrade to ERPNext v16:** Migrated the stack from v15 to v16, aligning the container image with the Python 3.14 codebase and moving the database from MariaDB 10.6 to 11.8.
- **Multi-architecture support:** Removed the amd64-only constraint so the stack runs natively on Apple Silicon and ARM64 cloud servers (e.g. Oracle Cloud Ampere).
- **Custom UI theme and branding:** A drop-in stylesheet that re-tints the entire neutral colour palette, adds a gradient sidebar, softer cards and a redesigned login page, with full dark-mode support. Visible framework branding was replaced across the login page, About dialog, onboarding, email footer and favicon.
- **Real-time fix:** Found and fixed a socket authentication header that had been broken by an earlier bulk rename, restoring live notifications.
- **Documentation:** Full setup, deployment and troubleshooting guide, plus an end-user manual for day-to-day use.
- **Demo sharing:** Secure temporary public access to a local instance via Cloudflare Tunnel for stakeholder reviews.

---

## Challenges solved

| Problem                                                         | Cause                                                              | Fix                                                      |
| --------------------------------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------- |
| Configurator stuck in a restart loop (`SyntaxError` on startup) | v15 image (older Python) running v16 source code                   | Aligned the image tag with the source version            |
| Database container failing on start                             | Data volume created by a newer MariaDB version                     | Upgraded MariaDB to 11.8 and removed a deprecated option |
| `Unknown server host 'db'` / internal server error              | Database container had crashed                                     | Traced via container logs, fixed the root cause above    |
| Asset build failing on Apple Silicon                            | Native `esbuild` binaries installed for the wrong CPU architecture | Reinstalled dependencies inside the ARM64 container      |
| Live updates not working                                        | Socket secret header renamed during rebranding                     | Restored the correct header name                         |

---

## Tech stack

**Application:** ERPNext v16, Frappe Framework v16, Python, JavaScript, Jinja
**Data:** MariaDB 11.8, Redis
**Infrastructure:** Docker, Docker Compose, Nginx, Gunicorn, Socket.IO
**Platforms:** macOS (Apple Silicon), Linux amd64 and arm64
**Tools:** Git, GitHub, Cloudflare Tunnel

---

## Getting started (overview)

```bash
docker network create erp_frappe_network
docker compose -f compose.yaml -f compose.db.yaml up -d
docker compose -f compose.yaml -f compose.db.yaml exec backend \
  bench new-site <site> --install-app erpnext
```

Then open `http://localhost:8080`.

---

## Private repositories — available for review on request

The following repositories are private. Recruiters and hiring teams are welcome to review them.
Please [get in touch](#contact) and I will share read-only access or run a live code walkthrough.

| Repository                   | Description                                                                                                                                    | Stack                                               |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| **ERP for SMEs**             | The full source of this project: Docker deployment, custom theme, branding and documentation                                                   | ERPNext v16, Frappe, Python, MariaDB, Redis, Docker |
| **Overseas client projects** | Enterprise systems built for international clients, including a FOIA (Freedom of Information Act) document platform for a US government agency | Python, Go, Node.js, React, Docker, OpenSearch      |

<sub>Some client projects are covered by confidentiality agreements. Where code cannot be shared, I can walk through the architecture, my role and the technical decisions instead.</sub>

---

## Contact

**Si Thu Thet Naing (Adam)**
Senior Full-Stack Developer · Bangkok, Thailand

- Email: mohd.adamsw@gmail.com
- Website: [adamsithuthetnaing.online](https://adamsithuthetnaing.online)
- GitHub: [@MohdAdamSiThuThetNaing](https://github.com/MohdAdamSiThuThetNaing)

📩 **Feel free to contact me** to discuss my skills and past project experience, including this ERP and my overseas client projects, or to request access to my private repositories (please include your GitHub username).

---

<sub>Built on [ERPNext](https://github.com/frappe/erpnext) (GPL-3.0) and the [Frappe Framework](https://github.com/frappe/frappe) (MIT). ERPNext and Frappe are trademarks of Frappe Technologies Pvt. Ltd. This project is an independent customisation and is not affiliated with Frappe Technologies.</sub>
