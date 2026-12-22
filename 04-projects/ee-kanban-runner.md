# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle management — listing active projects, creating timestamped archive snapshots of tasks/artifacts/Git repos, restoring them, and permanently deleting old snapshots.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

### Persistent Storage Layout

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/opt/ee-kanban-runner` | Service code (OpenRC) |
| `/mnt/ssd/ee-sandbox/` | Staged prototypes on sandbox |

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on `infra-pi-01`. Because the node boots diskless via Alpine PXE, all persistent state is captured in the overlay archive `infra-pi-01.apkovl.tar.gz` hosted on `pihole.home`. This ensures the Kanban runner and its data survive every reboot without a local root filesystem.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles code sync, service restart, and any configuration changes needed to bring the runner up to date.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban API/UI | `8088` | HTTP |
| Sandbox Preview | `8095` | HTTP |
| Caddy TLS | `443` | HTTPS |

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox`.
2. Runner tars project files (excluding `.git`) and ships them over SSH to `sandbox.home`.
3. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. A detached HTTP server restarts on `:8095`, serving the live prototype.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the design at manufacturing scale |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **LLM** | Large Language Model — AI model capable of reasoning and code generation |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **APKOVl** | Alpine Package Keeper Overlay — tarball persisting packages/config across PXE reboots |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (e.g., Ansible) |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **DNS-01** | DNS-based challenge method for issuing wildcard TLS certificates |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **QA** | Quality Assurance — automated checks ensuring code behaves correctly |
| **API** | Application Programming Interface — HTTP endpoints for programmatic interaction |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:14 AM EST.*
