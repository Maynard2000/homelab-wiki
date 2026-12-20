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

**Real-Time Live Preview** (`🖥️ Live Preview`):
A docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This provides immediate visual feedback during atomic development tasks without leaving the Kanban interface.

**Sandbox Deployment** (`🚀 Sandbox`):
`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging of hardware prototypes for stakeholder review or integration testing.

### Persistence & Diskless Boot Strategy

Because `infra-pi-01` operates as a diskless Alpine PXE client, all mutable state is externalized:

- **Overlays**: `infra-pi-01.apkovl.tar.gz` on `pihole.home` carries the OpenRC service definition and any runtime patches across reboots.
- **Persistent Storage**: The USB mSATA SSD mounted at `/mnt/telemetry-data/kanban` holds all project data, board state, and Git repositories. This survives PXE re-imaging and ensures zero data loss during infrastructure maintenance.

### LLM Agnosticism

The runner accepts any OpenAI-compatible API endpoint, enabling use of:
- Cloud providers (OpenAI, Anthropic via proxy)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Hybrid setups with fallback chains

This portability means the same Kanban workflow functions identically whether powered by GPT-4o on AWS or a local Llama 3.1 70B instance on homelab GPU hardware.

## Deployment & Wiring

### Ports & Network Mapping

| Service | Port | Protocol | Access |
|---|---|---|---|
| Kanban API/UI | `8088` | HTTP | Internal + DNS redirect |
| Sandbox Preview | `8095` | HTTP | SSH-tunneled or LAN |
| Pi-hole DNS | `53` | UDP/TCP | LAN-wide |
| Caddy TLS | `443` | HTTPS | Public via Cloudflare |

### Service Management

The `ee-kanban` service runs under **OpenRC** (Alpine's init system), not systemd. Start/stop/restart via:

```bash
rc-service ee-kanban {start|stop|restart}
```

Service definition is embedded in the `apkovl` overlay and auto-loaded on boot.

### Deploying Updates

Updates are managed via Ansible playbooks from the `homelab-iac` repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles:
- Syncing updated code to `/opt/ee-kanban-runner`
- Restarting the OpenRC service
- Validating API health post-deploy

### Sandbox SSH Wiring

Project deployment to `sandbox.home` uses SSH with tar piping:

```bash
tar --exclude=.git -czf - projects/<PROJECT_ID> | \
  ssh sandbox.home "mkdir -p /mnt/ssd/ee-sandbox/<PROJECT_ID> && tar -xzf - -C /mnt/ssd/ee-sandbox/"
```

The detached HTTP server on `:8095` is restarted automatically after sync, making the prototype immediately accessible at `http://sandbox.home:8095/<PROJECT_ID>/`.

### Monitoring Integration

GPU utilization and power metrics are collected via `metrics_ring.py`, which reads from:
- `/sys/devices/gpu.0/load` (Intel/AMD GPU load percentage)
- `/sys/class/drm/card*/gt_cur_freq_mhz` (Intel GPU frequency scaling)
- INA3221 I2C power monitors for board-level power draw

These metrics feed into the homelab observability stack, enabling correlation between AI task execution and hardware resource consumption.

## Learning Corner: Acronyms (TLAs) & Key Concepts

**EVT** — *Engineering Validation Test*: First hardware prototype phase to verify basic functionality and design intent.

**DVT** — *Design Validation Test*: Second phase confirming the design meets specifications under real-world conditions.

**PVT** — *Production Validation Test*: Final phase validating manufacturing process readiness at scale.

**LLM** — *Large Language Model*: AI model capable of generating, analyzing, and reasoning about text/code (e.g., GPT-4, Llama 3).

**API** — *Application Programming Interface*: Defined endpoints allowing software components to communicate.

**Git** — Distributed version control system for tracking changes in source code.

**PXE** — *Preboot Execution Environment*: Network boot protocol allowing diskless machines to load OS from network.

**OpenRC** — Dependency-based init system used by Alpine Linux (alternative to systemd).

**DNS** — *Domain Name System*: Translates human-readable domain names to IP addresses.

**TLS** — *Transport Layer Security*: Cryptographic protocol encrypting network communications (successor to SSL).

**SSH** — *Secure Shell*: Encrypted protocol for remote command execution and file transfer.

**I2C** — *Inter-Integrated

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:04 PM EST.*
