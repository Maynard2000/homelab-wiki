# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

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
│  Staging & Runtime Plane                          │
│  `sandbox.home` (`:8095`)                        │
│  Live prototype server, sandbox QA               │
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>   │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

The Kanban runner operates as an **OpenRC service** (`ee-kanban`) from `/opt/ee-kanban-runner`. Because `infra-pi-01` is a diskless Alpine PXE client, the service definition and all persistent state survive reboots via `infra-pi-01.apkovl.tar.gz` hosted on `pihole.home`.

All mutable state lives on the **USB mSATA SSD** mounted at `/mnt/telemetry-data/kanban`:

| Path | Purpose |
|------|---------|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Staging Plane (`sandbox.home`)

Receives project artifacts over SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port **8095**.

### Key Features & API Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to `sandbox.home` |

The UI includes a **Multi-Project & Archive Manager** (`📁 Projects & Archives`), a **Real-Time Live Preview** (`🖥️ Live Preview`) with docked split-pane drawer, live `srcdoc` rendering, `</> Code` toggle, and auto-refresh on AI-Dev file writes/patches, and a **Sandbox Deployment** button (`🚀 Sandbox`) that syncs project files and restarts the detached preview HTTP server on `:8095`.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01.home` | 8088 | Kanban board & API |
| `sandbox.home` | 8095 | Live prototype server |
| `pihole.home` | 80/443 | DNS, redirect, TLS |

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. To manage it:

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

This playbook syncs the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the OpenRC service.

### Sandbox Sync Flow

When triggered via `POST /api/project/deploy-sandbox`, the control plane:

1. Archives the project directory with `tar --exclude=.git`.
2. Transfers the archive to `sandbox.home` over SSH.
3. Extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Restarts the detached preview HTTP server on port `8095`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **LLM** | Large Language Model — AI model capable of reasoning and code generation |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **APK/OVL** | Alpine Package Keeper overlay — tarball persisting config across PXE reboots |
| **mSATA** | Mini-SATA SSD form factor, commonly used in embedded/compact storage |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLS** | Transport Layer Security — cryptographic protocol for HTTPS encryption |
| **DNS-01** | DNS-based certificate validation challenge used by Let's Encrypt/Cloudflare |
| **Caddy** | Web server that automates TLS certificate management and reverse proxying |
| **Ansible** | Automation tool for configuring and deploying software across hosts |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative config files |
| **API** | Application Programming Interface — HTTP endpoints for programmatic interaction |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |
| **Split-DNS** | DNS configuration returning different answers based on network origin |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:43 PM EST.*
