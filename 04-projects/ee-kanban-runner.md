# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/glossary#llm) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01.home` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

---

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST API for project lifecycle management, live preview, and sandbox deployment:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove an archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) — Archives capture tasks, artifacts, and the full Git repo into timestamped directories under `archive/<ID>_<TS>/`. Restores bring any snapshot back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) — A docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic dev decomposition without leaving the Kanban board.

**Sandbox Deployment** (`🚀 Sandbox`) — The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`, enabling remote hardware-in-the-loop testing or stakeholder review.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

The `infra-pi-01.apkovl.tar.gz` overlay file (stored on `pihole.home`) ensures the OpenRC service definition and runner binary survive Alpine PXE re-imaging.

---

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

### Service Management

The runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. It is not managed by systemd. The service binary lives at `/opt/ee-kanban-runner` and is included in the `apkovl` overlay for persistence across PXE boots.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service. Sandbox artifacts are deployed over SSH using `tar --exclude=.git` piped to `sandbox.home`, landing in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.

### DNS & TLS Flow

1. User navigates to `http://kanban.home`.
2. `pihole.home` (Pi-hole with split-DNS) issues a `302` redirect.
3. Browser lands on `https://maynard-homelab.dev`.
4. Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.
5. Reverse proxy routes to `infra-pi-01.home:8088`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the design at manufacturing scale |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for reasoning and code generation |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **REST** | Representational State Transfer — architectural style for web APIs using HTTP methods |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network without a local OS |
| **APK OVL** | Alpine Linux Package Overlay — a tarball preserving packages/config across PXE reboots |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **Git** | Distributed version control system for tracking code changes |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative config files |
| **Ansible** | Automation tool that executes playbooks (YAML) to configure remote hosts |
| **Caddy** | Web server with automatic HTTPS/TLS certificate management |
| **Pi-hole** | Network-level ad blocker that also serves as a DNS server |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **QA** | Quality Assurance — testing layer

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:55 AM EST.*
