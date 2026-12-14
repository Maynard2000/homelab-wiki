# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning EVT, DVT, and PVT phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

```
┌───────────────────────────────────────────────────┐
│  Browser (Kanban UI via kanban.home)              │
│  Board view, task cards, sandbox QA, preview      │
└────────────────────┬──────────────────────────────┘
                     │ HTTPS (Cloudflare TLS)
                     ▼
┌───────────────────────────────────────────────────┐
│  Control Plane & Repo Host                        │
│  `infra-pi-01.home` (`:8088`)                    │
│  Kanban board, API, per-project Git repos        │
│  OpenRC service from /opt/ee-kanban-runner       │
│  State on USB mSATA SSD                          │
└────────────────────┬──────────────────────────────┘
                     │ SSH (tar sync)
                     ▼
┌───────────────────────────────────────────────────┐
│  Staging & Runtime Plane                         │
│  `sandbox.home` (`:8095`)                       │
│  Live prototype server, sandbox QA               │
│  Artifacts in /mnt/ssd/ee-sandbox/               │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, which terminates TLS via a Cloudflare DNS-01 wildcard certificate managed by Caddy.

---

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

| Component | Path / Detail |
|---|---|
| Service | OpenRC `ee-kanban` from `/opt/ee-kanban-runner` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` |
| Board state | `.board_state.json` on USB mSATA SSD |
| Config | `config.json` on USB mSATA SSD |
| Archives | `archive/` directory on SSD |
| Git repos | `projects/<PROJECT_ID>` on SSD |

All persistent state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. Because `infra-pi-01` boots diskless via Alpine PXE, the OpenRC service definition and runner code survive reboots through the `apkovl` overlay archive hosted on `pihole.home`.

### Staging Plane (`sandbox.home`)

Project artifacts are synced over SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server on port `8095` serves live prototypes for sandbox QA review.

### Key API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove an archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home`, restart `:8095` |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`): Browse, snapshot, restore, and delete project archives with timestamped directories (`archive/<ID>_<TS>/`).
- **Real-Time Live Preview** (`🖥️ Live Preview`): Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches.
- **Sandbox Deployment** (`🚀 Sandbox`): One-click sync to `sandbox.home` with automatic preview server restart.

---

## Deployment & Wiring

### Ports & Services

| Host | Port | Role |
|---|---|---|
| `infra-pi-01.home` | `8088` | Kanban board & API server |
| `sandbox.home` | `8095` | Live prototype HTTP server |
| `pihole.home` | `80/443` | DNS, redirect, TLS ingress |

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. To manage it:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Sync Flow

When triggered via the `🚀 Sandbox` button or `POST /api/project/deploy-sandbox`:

1. The control plane tars the project directory (excluding `.git`).
2. The archive is transferred over SSH to `sandbox.home`.
3. It is extracted into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. The detached HTTP server on `:8095` is restarted to serve the updated prototype.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to validate design intent. |
| **DVT** | Design Validation Test — mid-phase confirming the design meets spec under real conditions. |
| **PVT** | Production Validation Test — final phase verifying manufacturing readiness at scale. |
| **LLM** | Large Language Model — the AI backend powering task decomposition and code generation. |
| **API** | Application Programming Interface — the REST endpoints the Kanban board exposes. |
| **DNS** | Domain Name System — resolves hostnames like `kanban.home` to IP addresses. |
| **TLS** | Transport Layer Security — encrypts HTTPS traffic; here via Cloudflare DNS-01 wildcard certs. |
| **PXE** | Preboot Execution Environment — network boot protocol used by `infra-pi-01` for diskless Alpine Linux. |
| **OpenRC** | A dependency-based init system used by Alpine Linux to manage services. |
| **apkovl** | Alpine Package Overlay — a tarball preserving packages and config across PXE reboots. |
| **SSD** | Solid-State Drive — USB-attached mSATA storage for persistent board and project state. |
| **SSH** | Secure Shell — encrypted protocol used for tar-based artifact sync to the sandbox. |
| **IaC** | Infrastructure as Code — the `homelab-iac` repo managing all lab configuration via Ansible. |
| **Kanban** | A visual workflow board organizing tasks into columns (e.g., To Do, In Progress, Done). |
| **QA** | Quality Assurance — the behavioral sandbox testing layer validating generated code. |
| **srcdoc**

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:14 AM EST.*
