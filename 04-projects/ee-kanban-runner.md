# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

## Configuration & Components

### Key Features & API Endpoints

**Multi-Project & Archive Manager** (`📁 Projects & Archives`):

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |

Archives are timestamped and stored under `archive/<ID>_<TS>/`, capturing tasks, artifacts, and the full Git repo for each project.

**Real-Time Live Preview** (`🖥️ Live Preview`):
A docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase without leaving the Kanban interface.

**Sandbox Deployment** (`🚀 Sandbox`):
`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging of prototypes for stakeholder review or hardware-in-the-loop testing.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner & LLM config |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### LLM Agnosticism

The runner accepts any OpenAI-compatible API endpoint, making it portable across cloud providers (OpenAI, Azure) and local inference backends (Ollama, vLLM). This avoids vendor lock-in and allows the homelab to run fully offline inference when needed.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban board & API | `8088` | `infra-pi-01.home` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS & TLS ingress | `443` | `pihole.home` |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all application code are persisted inside the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the service survives every reboot without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the `apkovl` overlay is updated for persistence across PXE boots.

### Sandbox Sync Flow

When deploying to the sandbox plane, the runner:

1. Archives project files via `tar --exclude=.git` to strip version control history.
2. Transfers the archive over SSH to `sandbox.home`.
3. Extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Restarts the detached HTTP server on port `8095` serving the prototype.

This flow keeps the sandbox plane lightweight and stateless from a Git perspective, while the control plane retains full version history.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Acronym/Term | Plain-English Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual task board with columns representing workflow stages |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **Git** | Distributed version control system for tracking code changes |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **Ansible** | Automation tool that executes playbooks to configure and deploy services |
| **Overlay (apkovl)** | Alpine Linux archive that persists packages and configs across reboots |
| **Split-DNS** | DNS configuration that resolves internal hostnames differently than public |
| **srcdoc** | HTML attribute allowing inline iframe content rendering |
| **QA** | Quality Assurance — automated testing and validation of code behavior |
| **Caddy** | Web server that automates TLS certificate management |
| **mSATA** | Compact SSD form factor used for persistent storage in small devices |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:51 PM EST.*
