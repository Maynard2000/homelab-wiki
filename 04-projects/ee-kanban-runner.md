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
A docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic development tasks without leaving the Kanban interface.

**Sandbox Deployment** (`🚀 Sandbox`):
`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging and live prototype access from any device on the network.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner & LLM config |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### LLM Agnosticism

The runner accepts any OpenAI-compatible endpoint, making it portable across cloud providers (OpenAI, Anthropic via proxy) and local inference backends (Ollama, vLLM). This avoids vendor lock-in and allows the homelab owner to swap inference backends without code changes.

## Deployment & Wiring

### OpenRC Service

On `infra-pi-01`, the Kanban runner runs as an OpenRC service named `ee-kanban` from `/opt/ee-kanban-runner`. Because `infra-pi-01` is a diskless Alpine PXE client, the service definition and all persistent state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the service survives every reboot and PXE re-provision.

### Port Map

| Service | Port | Host |
|---|---|---|
| Kanban board & API | `8088` | `infra-pi-01` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS & TLS ingress | `80/443` | `pihole.home` |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service. The `deploy-ee-kanban.yml` playbook lives in the `homelab-iac` repo alongside all other infrastructure automation.

### Sandbox SSH Sync

Project deployment to the staging plane uses SSH with `tar --exclude=.git` to transfer artifacts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`. The `.git` directory is excluded to keep sandbox payloads lean — only runtime artifacts are needed for live preview.

### TLS & DNS

`pihole.home` runs Caddy with a Cloudflare DNS-01 wildcard certificate for `maynard-homelab.dev`. The `kanban.home` hostname resolves via split-DNS and issues a `302` redirect to the TLS-secured external URL, ensuring encrypted access from both LAN and remote contexts.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and task decomposition |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **Git** | Distributed version control system for tracking code changes |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts network traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **QA** | Quality Assurance — automated testing and validation layer |
| **SSD** | Solid State Drive — persistent storage medium (USB mSATA form factor) |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |
| **Iframe** | HTML element embedding one page inside another for sandboxed preview |
| **srcdoc** | HTML attribute for inline iframe content rendering |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:25 AM EST.*
